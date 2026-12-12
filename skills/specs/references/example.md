# SPEC-007: Apply a discount code to a basket

**Status** — Planned

## 1. The Why (Problem & Goal)

- **Who is this for?** A signed-in shopper with a discount code.
- **Problem** — The shopper must wait until payment to see whether a code works.
- **Goal** — The shopper can check the discount and total in the basket.

## 2. The Flow (How It Works)

**Main Path**

1. **Trigger** — The shopper opens their basket, which contains £40.00 of goods. The total is £40.00 and the discount code field is empty. `UI-01`
2. **Action** — The shopper enters `SUMMER10` and selects **Apply**. `UI-01`
3. **System Response** — The server matches the code letter for letter, including capital letters, and saves the £4.00 discount to that basket. `UNIT-01`, `API-01`
4. **Completion** — The basket shows a £4.00 discount and a £36.00 total. Reloading the page shows the same values. `API-01`, `UI-01`

**When Things Go Off-Script (Edge & Error Cases)**

- **Empty code** — With nothing in the field, **Apply** is disabled. A direct API request with an empty code returns `422` and leaves the total at £40.00. `UNIT-02`, `API-02`, `UI-02`
- **Invalid code** — `summer10`, `SUMMER` and `SUMMER100` fail to match. The basket shows “Discount code not recognised” and stays at £40.00. `UNIT-02`, `API-02`, `UI-03`
- **Network failure** — If the request fails before reaching the server, the page shows “Could not apply the code. Try again.” The field retains `SUMMER10` and **Apply** becomes available again. `UI-04`
- **Permissions** — A request without a valid token returns `401`. A signed-in shopper requesting another shopper's basket receives `404` and the basket stays unchanged. `API-03`, `API-04`

### Where a discount request can fail

```mermaid
flowchart TD
    request["POST a discount code"] --> auth{"Valid token?"}
    auth -->|No| unauthorised["401 — Sign-in required"]
    auth -->|Yes| basket{"Shopper's own basket?"}
    basket -->|No| hidden["404 — Basket not found"]
    basket -->|Yes| empty{"Empty code?"}
    empty -->|Yes| required["422 — Code required"]
    empty -->|No| match{"Exact match?"}
    match -->|No| unknown["422 — Code not recognised"]
    match -->|Yes| applied["200 — Save the discount"]
```

## 3. Feature Tests (Red → Green → Refactor)

### 3.1 Unit Tests

| ID | Unit / Function | Scenario | Input | Expected return or behaviour |
| --- | --- | --- | --- | --- |
| `UNIT-01` | `matchesDiscountCode` | Exact match | `SUMMER10` against `SUMMER10` | `true` |
| `UNIT-02` | `matchesDiscountCode` | No exact match | `null`, `""`, `summer10`, `SUMMER` and `SUMMER100` against `SUMMER10` | `false` for each input |

### 3.2 API Integration Tests

| ID | Scenario | Input / Setup | Expected outcome |
| --- | --- | --- | --- |
| `API-01` | Apply valid code | Shopper’s token, £40.00 basket, `SUMMER10` | `200` with `discountMinor: 400` and `totalMinor: 3600`. Reloading the basket returns the same amounts. |
| `API-02` | Reject empty or invalid code | Shopper’s token, £40.00 basket, `""`, `summer10`, `SUMMER` and `SUMMER100` | `422` and `DISCOUNT_CODE_REQUIRED` for the empty value, `DISCOUNT_CODE_UNKNOWN` for the other values. Total remains 4000 minor units. |
| `API-03` | Require an authenticated shopper | No token or an expired token, `SUMMER10` | `401` and basket remains unchanged. |
| `API-04` | Protect another shopper's basket | Token for a different shopper, `SUMMER10` | `404` with no basket fields in the response. The other shopper’s basket stays unchanged. |

### 3.3 Interface Tests

| ID | Surface & Runner | Test case | User action / Input / Fixture | Expected result |
| --- | --- | --- | --- | --- |
| `UI-01` | Web / Playwright | Apply and reload | Open £40.00 basket, enter `SUMMER10`, select **Apply**, reload | Initial field is empty and total is £40.00. Discount is £4.00 and total is £36.00 after applying and after reload. |
| `UI-02` | Web / Playwright | Empty field | Open basket, enter a code, then clear the field | **Apply** is disabled when the field is empty. |
| `UI-03` | Web / Playwright | Invalid code | Submit `summer10` from the £40.00 basket | “Discount code not recognised” appears and the total is £40.00. |
| `UI-04` | Web / Playwright | Connection lost | Abort the apply request before it reaches the server | “Could not apply the code. Try again.” appears. The field still contains `SUMMER10`, **Apply** is enabled and the total is £40.00. |

**Verification** — Tests have yet to run.

## 4. Interface Wireframe

**Surface** — Web

<svg xmlns="http://www.w3.org/2000/svg" width="640" height="320" viewBox="0 0 640 320" role="img" aria-labelledby="basket-title basket-description" font-family="system-ui, sans-serif">
  <title id="basket-title">Basket after applying SUMMER10</title>
  <desc id="basket-description">The basket subtotal is £40.00. The discount line shows minus £4.00 and the total is £36.00.</desc>
  <rect x="1" y="1" width="638" height="318" rx="8" fill="#fff" stroke="#64748b"/>
  <rect x="2" y="2" width="636" height="48" rx="7" fill="#f1f5f9"/>
  <text x="24" y="32" fill="#0f172a" font-size="18" font-weight="600">Basket</text>
  <text x="24" y="82" fill="#0f172a" font-size="14">Discount code</text>
  <rect x="24" y="94" width="460" height="40" rx="5" fill="#fff" stroke="#64748b"/>
  <text x="36" y="119" fill="#0f172a" font-size="15">SUMMER10</text>
  <rect x="500" y="94" width="116" height="40" rx="5" fill="#0f172a"/>
  <text x="558" y="119" text-anchor="middle" fill="#fff" font-size="15">Apply</text>
  <path d="M24 153H616" stroke="#cbd5e1"/>
  <g fill="#0f172a" font-size="16">
    <text x="32" y="182">Subtotal</text>
    <text x="608" y="182" text-anchor="end">£40.00</text>
    <text x="32" y="219">Discount</text>
    <text x="608" y="219" text-anchor="end">−£4.00</text>
    <text x="32" y="254" font-weight="600">Total</text>
    <text x="608" y="254" text-anchor="end" font-weight="600">£36.00</text>
  </g>
  <rect x="24" y="196" width="592" height="69" rx="4" fill="none" stroke="#b91c1c" stroke-dasharray="6 4"/>
  <path d="M36 265v14" stroke="#b91c1c" stroke-dasharray="6 4"/>
  <text x="30" y="297" fill="#b91c1c" font-size="13">Applying the code saves the discount and updates the total.</text>
</svg>

## 5. API Contract

### `POST /api/v1/baskets/{basketId}/discount`

Apply a discount code to the authenticated shopper's basket. Shoppers can only change their own baskets.

**Request**

```http
POST /api/v1/baskets/bsk_demo/discount HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{"code": "SUMMER10"}
```

**Success response** — `200 OK`

```json
{"discountMinor": 400, "totalMinor": 3600, "currency": "GBP"}
```

**Validation error response** — `422 Unprocessable Content` for `{"code": "summer10"}`

```json
{"error": {"code": "DISCOUNT_CODE_UNKNOWN", "message": "Discount code not recognised"}}
```

An empty code returns `DISCOUNT_CODE_REQUIRED` with the same response shape. Amounts use minor currency units.

## 6. Boundaries (Scope)

- **In scope** — Applying one code, showing the result, and preserving an applied discount when the basket page reloads.
- **Out of scope** — Stacking codes, issuing codes and sending confirmation emails.
