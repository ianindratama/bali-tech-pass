# PRD: DevFest Bali Student & Community Group Promo

- **Product:** Bali Tech Pass — Ticket & Promo Pricing Engine (`src/pricing.ts`)
- **Target Release:** v2.0 (DevFest Bali 2026)
- **Status:** Approved for Engineering

## 1. Objective

Expand `calculateQuote(input)` in `src/pricing.ts` beyond the existing `EARLYBIRD` discount so university students in Indonesia and local developer communities can claim verified ticket discounts automatically at checkout.

## 2. Functional Requirements

### 2.1 `STUDENT_BALI` Promo
- **Discount:** **25% off** the order subtotal (`Math.round(subtotal * 0.25)`).
- **Eligibility:** Buyer `email` (trimmed, case-insensitive) must end with **`.ac.id`**.
- **Valid Result:** `appliedPromo = "STUDENT_BALI"`, `status = "VALID"`.
- **Rejection Rule:** If `email` does not end with `.ac.id`, apply **0 discount** (`finalPrice = subtotal`, `appliedPromo = null`) and return `status = "REJECTED_EMAIL"`.

### 2.2 `COMMUNITY_GROUP` Promo
- **Discount:** **15% off** per eligible ticket for group orders.
- **Minimum Quantity:** Requires `quantity >= 3`.
  - If `quantity < 3`, apply **0 discount** (`finalPrice = subtotal`, `appliedPromo = null`) and return `status = "REJECTED_MIN_QTY"`.
- **Maximum Cap (5 discounted tickets per order):**
  - If `3 <= quantity <= 5`: apply 15% off all tickets (`discountAmount = Math.round(subtotal * 0.15)`), `appliedPromo = "COMMUNITY_GROUP"`, `status = "VALID"`.
  - If `quantity > 5`: apply 15% off the **first 5 tickets only** and charge full `basePrice` for every additional ticket (`discountAmount = Math.round(5 * basePrice * 0.15)`, `finalPrice = subtotal - discountAmount`), `appliedPromo = "COMMUNITY_GROUP"`, and return `status = "CAPPED_AT_5"`.

### 2.3 Promo Code Stacking Policy
- Promo codes are **not combinable** unless explicitly marked combinable in a future release.
- If more than one non-empty promo code is passed (`promoCodes` has length > 1), apply **0 discount** (`finalPrice = subtotal`, `appliedPromo = null`) and return `status = "REJECTED_STACKING"`.

### 2.4 Preserve Existing Baseline Behavior
- No promo code → `0` discount, `appliedPromo = null`, `status = "NO_PROMO"`.
- `EARLYBIRD` → 10% off all tickets, `appliedPromo = "EARLYBIRD"`, `status = "VALID"`.
- Any unrecognized promo code → `0` discount, `appliedPromo = null`, `status = "INVALID_PROMO"`.

## 3. Acceptance & QA Verification
- All existing baseline tests (`EARLYBIRD`, no promo, unknown promo) must remain green.
- Add unit tests covering every `PENDING` test case in **QA Matrix: Promo Engine v2** (Google Sheets) plus a unit test verifying `REJECTED_STACKING` when multiple promo codes are supplied.
- Update the **Test Result** (`PASS` / `FAIL`) and **Verified Timestamp** (ISO-8601 UTC) columns in Google Sheets only after `npm test` passes locally.
