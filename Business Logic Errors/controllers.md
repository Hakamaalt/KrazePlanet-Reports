## Title

Coupon Stacking via Request Replay Allows Applying the Same Discount Multiple Times

## Description

**Affected URL:** [https://controllers.pwnedbox.site/](https://controllers.pwnedbox.site/)

The coupon endpoint accepts repeated requests using the same coupon code, allowing the `WELCOME20` discount to be applied 36 times. This bypasses the intended one-coupon-per-order restriction and significantly reduces the order total.

## Steps to Reproduce

1. Log in to [https://controllers.pwnedbox.site/](https://controllers.pwnedbox.site/) and add a product to the cart.
2. Apply the `WELCOME20` coupon and intercept the request using Burp Suite.
3. Replay the same request multiple times using Burp Suite Repeater.
4. Open the cart and proceed to checkout.
5. Observe the excessive discount and successful lab exploitation.

## POC (Proof of Concept)

**Lab Address:** [https://controllers.pwnedbox.site/](https://controllers.pwnedbox.site/)

**HTTP Method:** POST

**Affected Endpoint:** `/subdomains/controllers/cart/apply-coupon`

**Request Body:**

```http
_csrf=3f42109048e6ac7617646f7e9b6d22f7&coupon_code=WELCOME20
```

**Testing Method:** Replayed the same coupon request 36 times using Burp Suite Repeater.

**Observed Result:**

- The application accepted repeated coupon requests.
- The cart showed a coupon discount of ₹44,984 on a product priced at ₹44,999.
- The final order total was reduced to ₹9,915, including ₹9,900 shipping.
- Order #1009 was successfully placed and marked as Paid.
- The lab confirmed successful exploitation and displayed the flag: `KP{coupon_business_logic_bypass}`.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/4d778697-2d9d-4848-95f7-de38caa913fe" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a5edc491-4e88-4497-a63e-fce101cc1052" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/fd6332d8-8df4-4a97-b519-4216b24a8855" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/139025df-4331-44a8-884a-4bf7a49e0f33" />

## Impact

- Allows repeated use of a coupon beyond the intended limit.
- Enables unauthorized discounts and manipulation of order totals.
- Can cause financial losses if the same logic is used in a real payment workflow.

## Remediation

1. Enforce coupon usage limits server-side.
2. Prevent the same coupon from being applied multiple times to one order.
3. Make coupon application operations idempotent.
4. Recalculate and validate discounts and order totals on the server.
5. Verify coupon eligibility before processing each request.

