# System Design: Payment System (like Stripe / PayPal)

## Problem Statement

Design a payment processing system that:
- Processes credit/debit card payments
- Handles transfers between accounts
- Prevents double charges
- Manages refunds
- Ensures financial data integrity

---

## Requirements

### Functional Requirements
- Charge a customer's payment method
- Transfer money between accounts
- Issue refunds
- View transaction history
- Handle webhooks for payment events

### Non-Functional Requirements
- Exactly-once payment processing (never charge twice)
- High consistency (financial data cannot be eventually consistent)
- High availability (99.99%)
- Low latency (< 3 seconds for payment confirmation)
- Audit trail for all transactions
- PCI DSS compliance

---

## Scale Estimation

```
Transactions per day: 10 million
Peak QPS: 10M / 86400 × 10× peak = ~1,200 TPS (transactions/sec)

Storage:
  Each transaction: ~500 bytes
  10M/day × 500 bytes = 5 GB/day
  10 years: ~18 TB

(Small by data system standards — financial data is precious but compact)
```

---

## API Design

```
# Create a payment
POST /api/v1/payments
Body: {
  "amount": 5000,               // in cents ($50.00)
  "currency": "USD",
  "customerId": "cust_123",
  "paymentMethodId": "pm_456",  // saved card
  "idempotencyKey": "order_789_attempt_1",   ← CRITICAL
  "description": "Order #789"
}
Response: {
  "paymentId": "pay_abc",
  "status": "succeeded" | "pending" | "failed",
  "amount": 5000,
  "createdAt": "..."
}

# Refund a payment
POST /api/v1/payments/{paymentId}/refund
Body: { "amount": 5000 }        // partial or full refund

# Get payment
GET /api/v1/payments/{paymentId}

# List transactions
GET /api/v1/transactions?customerId=cust_123&limit=20
```

---

## The Most Critical Concept: Idempotency

**Problem:** Network can fail after bank processes payment but before response reaches client. If client retries, they get charged twice!

**Solution: Idempotency Keys**

```
Client sends: { ..., "idempotencyKey": "order_789_attempt_1" }

Server logic:
  1. Check Redis/DB: "Has idempotencyKey 'order_789_attempt_1' been processed?"
  2. YES → Return the SAME response as the first attempt (no new charge)
  3. NO  → Process payment, store result with this key, return response

Result:
  Client can safely retry any number of times.
  Payment happens exactly once. ✅

Idempotency key storage:
  Redis: "idempotency:order_789_attempt_1" → { paymentId, status, response }
  TTL: 24 hours
```

---

## Data Model

```sql
-- Customers
CREATE TABLE customers (
  customer_id VARCHAR(20) PRIMARY KEY,
  email       VARCHAR(255) UNIQUE,
  name        VARCHAR(100),
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Payment methods (card details stored in Vault, not here!)
CREATE TABLE payment_methods (
  pm_id       VARCHAR(20) PRIMARY KEY,
  customer_id VARCHAR(20),
  type        VARCHAR(20),            -- card | bank_account | wallet
  last_four   VARCHAR(4),             -- last 4 digits of card
  brand       VARCHAR(20),            -- visa | mastercard | amex
  exp_month   INT,
  exp_year    INT,
  vault_token TEXT NOT NULL,          -- token from card vault (never store raw card!)
  is_default  BOOLEAN DEFAULT false
);

-- Payments (append-only ledger)
CREATE TABLE payments (
  payment_id  VARCHAR(20) PRIMARY KEY,
  customer_id VARCHAR(20),
  pm_id       VARCHAR(20),
  amount      BIGINT NOT NULL,        -- in smallest currency unit (cents)
  currency    VARCHAR(3),             -- ISO 4217 (USD, EUR, GBP)
  status      VARCHAR(20),            -- created|processing|succeeded|failed|refunded
  description TEXT,
  idempotency_key VARCHAR(100) UNIQUE,
  processor_id TEXT,                  -- Visa/Mastercard transaction ID
  created_at  TIMESTAMP DEFAULT NOW(),
  updated_at  TIMESTAMP
);

-- Ledger entries (double-entry bookkeeping)
CREATE TABLE ledger_entries (
  entry_id    BIGINT PRIMARY KEY,
  payment_id  VARCHAR(20),
  account_id  VARCHAR(20),
  amount      BIGINT,                 -- positive = credit, negative = debit
  type        VARCHAR(30),            -- payment | refund | fee | transfer
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Refunds
CREATE TABLE refunds (
  refund_id   VARCHAR(20) PRIMARY KEY,
  payment_id  VARCHAR(20),
  amount      BIGINT,
  status      VARCHAR(20),
  reason      TEXT,
  created_at  TIMESTAMP DEFAULT NOW()
);
```

---

## Double-Entry Bookkeeping

Every financial transaction creates **two ledger entries** (debit + credit). Total always balances to zero.

```
Customer pays merchant $50:

Entry 1: Customer account    -$50.00  (debit)
Entry 2: Merchant account    +$50.00  (credit)
Entry 3: Stripe fee          -$1.45   (debit from merchant)
Entry 4: Stripe revenue      +$1.45   (credit to Stripe)

Sum of all entries = $0 ✅ (always)

Benefits:
  - Detect errors: if sum ≠ 0, something is wrong
  - Full audit trail
  - Reconciliation with bank statements
```

---

## Payment Processing Flow

```
POST /payments { amount: $50, card: pm_456, idempotencyKey: "ord_789" }

1. Idempotency Check:
   Redis: "Already processed 'ord_789'?" → NO → continue

2. Validation:
   - Customer exists? Payment method valid? Amount > 0?

3. Card Authorization (sync call to payment processor):
   API call → Visa/Mastercard/Card Vault
   Response: { authorized: true, authCode: "AUTH123" }
   
   Timeout: 30 seconds. If timeout → payment status "pending"

4. Update payment status → "processing"

5. Capture Payment:
   API call → processor.capture(authCode, amount)
   Response: { captured: true, processorId: "PROC456" }

6. Create ledger entries (atomic DB transaction):
   BEGIN TRANSACTION;
     INSERT INTO payments (status='succeeded', processor_id='PROC456')
     INSERT INTO ledger_entries (customer, -$50)
     INSERT INTO ledger_entries (merchant, +$48.55)
     INSERT INTO ledger_entries (fees, -$1.45)
     INSERT INTO ledger_entries (stripe_revenue, +$1.45)
   COMMIT;

7. Store idempotency result in Redis

8. Send webhook to merchant: "Payment succeeded"

9. Return response to client
```

---

## High-Level Architecture

```
                        ┌──────────────┐
Merchant App ──────────▶│ API Gateway  │
                        └──────┬───────┘
                               │
              ┌────────────────▼──────────────────┐
              │         Payment Service           │
              │  - Idempotency check (Redis)      │
              │  - Validation                     │
              │  - Orchestration                  │
              └────┬────────────────┬─────────────┘
                   │                │
        ┌──────────▼───┐    ┌───────▼──────────┐
        │ Card Vault   │    │   PostgreSQL     │
        │ (tokenize    │    │   (payments,     │
        │  card data,  │    │   ledger,        │
        │  PCI scope)  │    │   customers)     │
        └──────┬───────┘    └──────────────────┘
               │
   ┌───────────▼────────────────────┐
   │  Payment Processor Adapter    │
   │  (Stripe, Adyen, Braintree)   │
   └───────────┬────────────────────┘
               │
   ┌───────────▼────────────────────┐
   │  Card Networks                │
   │  (Visa, Mastercard, Amex)     │
   └───────────────────────────────┘
               │
       ┌───────▼──────┐
       │  Issuing     │
       │  Bank        │
       │  (approves   │
       │   the charge)│
       └──────────────┘
```

---

## Handling Failures

```
Scenario: Network fails after bank captures but before we save to DB

Problem: Money moved from customer's bank, but we have no record!

Solution — Saga Pattern:
  Each step has a compensating transaction:
  
  Step 1: Authorize card       → Compensate: Release authorization
  Step 2: Capture payment      → Compensate: Refund payment
  Step 3: Save to DB           → Compensate: N/A (in-DB operation)
  Step 4: Send webhook         → Compensate: N/A (retry)
  
  If Step 3 fails:
    → Trigger Step 2's compensation (refund the captured payment)
    → Update payment status to "failed"
    → Customer is not charged

Reconciliation job (runs nightly):
  Compare DB payment records vs processor records
  Alert on any discrepancies
```

---

## PCI Compliance

```
Never store raw card numbers, CVVs, or full magnetic stripe data.

PCI DSS (Payment Card Industry Data Security Standard):

Card Vault (separate, hardened system):
  - Receives raw card number
  - Stores encrypted
  - Returns a token: "tok_visa_xxxx4242"
  - Raw card never touches main application servers

Main application only ever sees the token.
If main DB is breached → tokens are useless without vault.

Scope reduction: only the Card Vault is "in scope" for PCI audits.
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Consistency | Strong (ACID) | Financial data must be exact |
| Idempotency | Redis + DB | Prevent double charges |
| Card storage | Tokenization Vault | PCI compliance, security |
| Bookkeeping | Double-entry ledger | Auditability, error detection |
| Payment flow | Authorize then Capture | Flexibility to cancel |

---

*Difficulty: ⭐⭐⭐⭐⭐ Advanced | Previous: [Uber](uber.md)*
