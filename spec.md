# spec.md — BankAccount

## Goal
Implement a single class named BankAccount with exactly these 8 public functions:

1. Constructor
2. getBalance
3. getEmail
4. withdraw
5. deposit
6. transfer
7. isEmailValid
8. isAmountValid

The class models a bank account with an email id and a money balance.

---

## Data model
A `BankAccount` instance has:

- `email` (string) — stored in normalized form (see below)
- `balance` (money) — stored with exactly 2 decimal places (rec: int cents)

### Email normalization
When constructing an account:
- Trim leading/trailing whitespace.
- Convert to lowercase.
- Store the normalized email.

---

## Money rules (applies everywhere)
All monetary inputs are called “amounts”.

### `isAmountValid(amount)` rules
Returns `true` iff all are true:
- `amount` is a number (not a string)
- finite (not NaN, not ±Infinity)
- `amount >= 0`
- has no more than 2 decimal places

Otherwise returns `false`.

### Transaction rules
For `deposit`, `withdraw`, `transfer`:
- `amount` must be valid AND **strictly greater than 0.00**
- If invalid: raise `INVALID_AMOUNT`
- Never partially apply a failed operation (no state changes on error)

---

## Email validity rules
### `isEmailValid(email)` rules
Treat `email` as a string input (if not a string → invalid). Validation trims surrounding whitespace before checking.

Returns `true` iff:
- after trimming, length is > 0
- contains **exactly one** `@`
- local part (before `@`) has length ≥ 1
- domain part (after `@`) has:
  - no spaces
  - contains at least one `.`
  - the `.` is not the first or last character of the domain (so `a@.com` and `a@com.` are invalid)
- overall email contains **no spaces** anywhere

Otherwise returns `false`.

---

## Error model (language-agnostic)
When an operation must fail, it fails by raising/throwing an error that includes an error `code` from:

- `INVALID_EMAIL`
- `INVALID_AMOUNT`
- `INSUFFICIENT_FUNDS`
- `INVALID_TARGET`
- `SAME_ACCOUNT`

(Implementation can map these to exceptions, error objects, or result types, but the observable code must match.)

---

## API behavior

### 1) Constructor
Signature (conceptual):
`new BankAccount(email, initialBalance = 0.00)`

Rules:
- Normalize `email` (trim + lowercase).
- If `isEmailValid(normalizedEmail)` is false → error `INVALID_EMAIL`.
- If `initialBalance` is not valid via `isAmountValid` → error `INVALID_AMOUNT`.
- `initialBalance` must be ≥ 0 (already covered by `isAmountValid`).
- Sets balance to `initialBalance`.

### 2) getBalance
Returns current balance as a number with cent precision.

### 3) getEmail
Returns the stored normalized email (trimmed + lowercase).

### 4) deposit(amount)
- Validate transaction amount (> 0.00 and <= 2 decimals, finite)
- On success: `balance += amount`
- Return the new balance

### 5) withdraw(amount)
- Validate transaction amount
- If `amount > balance`: error `INSUFFICIENT_FUNDS` and do not change balance
- On success: `balance -= amount`
- Return the new balance

### 6) transfer(toAccount, amount)
- `toAccount` must be a non-null BankAccount instance, else `INVALID_TARGET`
- Cannot transfer to itself (same object reference), else `SAME_ACCOUNT`
- Validate transaction amount
- If insufficient funds: `INSUFFICIENT_FUNDS` and do not change either account
- On success:
  - decrement sender balance
  - increment receiver balance
- Return the sender’s new balance

### 7) isEmailValid(email)
As defined above (pure function; does not read or modify instance state).

### 8) isAmountValid(amount)
As defined above (pure function; does not read or modify instance state).

---

## Determinism / side effects
- No printing/logging required.
- All methods must be deterministic based on inputs and current state.
- All errors must leave state unchanged.
