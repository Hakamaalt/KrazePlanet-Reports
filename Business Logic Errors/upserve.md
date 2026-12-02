## OLO Total price manipulation using negative quantities

## Description

**Affected URL:** https://upserve.pwnedbox.site/

The checkout endpoint does not properly validate item quantities submitted in the order request. By intercepting the `POST /index.php?action=place-order` request and changing the `BreadPudding` quantity from `1` to `-2`, an attacker can manipulate the checkout calculation.

The application accepted the negative quantity, successfully placed the order, and charged `$9.98` instead of the original checkout total of `$36.98`.

## Steps to Reproduce

1. Log in to https://upserve.pwnedbox.site/ and add products to the cart.
2. Proceed to checkout and intercept the `POST /index.php?action=place-order` request using Burp Suite.
3. Locate the `BreadPudding` object inside the `order.charges.items` array.
4. Change its `quantity` value from `1` to `-2`.
5. Forward the modified request.
6. Observe that the order is successfully placed and the charged amount is reduced to `$9.98`.

## POC (Proof of Concept)

**Lab Address:** https://upserve.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/index.php?action=place-order`

**Vulnerable Parameter:** `order.charges.items[].quantity`

**Original Request Value:**
```json
{
  "name": "BreadPudding",
  "price": 900,
  "quantity": 1,
  "total": 900
}
```

**Modified Request Value:**
```json
{
  "name": "BreadPudding",
  "price": 900,
  "quantity": -2,
  "total": 900
}
```

**Observed Result:**
- Original checkout total: `$36.98`.
- Original BreadPudding quantity: `1`.
- Modified BreadPudding quantity: `-2`.
- The application accepted the negative quantity and placed the order successfully.
- The order receipt displayed `-2× BreadPudding`.
- The payment confirmation stated that `$9.98` was charged, instead of the original `$36.98`.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/e3fabf8a-9e2b-4d15-a426-ffe275c469b8" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/dcf442b7-887e-4571-8e89-8d769a4b6bfc" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/fa000f9c-5722-4237-a470-238e0f9f5f66" />

## Impact

An attacker may manipulate negative item quantities during checkout to reduce the amount charged for an order.

- Unauthorized reduction of checkout payment amounts.
- Financial losses due to manipulated order totals.
- Incorrect order records and quantity information.
- Potential abuse of the payment and order-processing workflow.

## Remediation

1. Reject zero and negative item quantities through strict server-side validation.
2. Accept only positive integers within permitted quantity limits.
3. Retrieve product prices and validate item quantities using trusted server-side data.
4. Recalculate item subtotals, taxes, tips, and final payment amounts on the server.
5. Do not trust client-submitted item totals, order totals, or payment amounts.
6. Reject inconsistent or tampered order data before processing payment.
