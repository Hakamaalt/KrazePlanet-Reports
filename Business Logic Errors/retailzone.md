## Title
Client-Side Price Tampering in Add-to-Cart Lets You Buy Items at Any Price

## Description
**Affected URL:** https://retailzone.pwnedbox.site/subdomains/retailzone/

The Add-to-Cart functionality is vulnerable to client-side price tampering. The `/subdomains/retailzone/cart/add` endpoint accepts a client-supplied `price` value without properly enforcing the product's actual server-side price.

The original price of the Sunscreen SPF 50+ PA++++ product is ₹699. By intercepting the request and changing the `price` parameter to `1`, an attacker can attempt to add the product to the cart at the manipulated price.

## Steps to Reproduce
1. Log in to https://retailzone.pwnedbox.site/subdomains/retailzone/ using a test account.
2. Open the Sunscreen SPF 50+ PA++++ product (Product ID: `19`), listed at ₹699.
3. Click **Add to Bag** and intercept the resulting POST request using Burp Suite.
4. Locate the `price` parameter in the request body.
5. Change its value from `699` to `1`.
6. Forward the modified request.
7. Check the shopping cart to determine whether the product is added at the tampered price.
8. If accepted, proceed through checkout and verify whether the manipulated price is retained in the resulting order.

## POC (Proof of Concept)

**Lab Address:** https://retailzone.pwnedbox.site/subdomains/retailzone/

**HTTP Method:** POST

**Affected Endpoint:** `/subdomains/retailzone/cart/add`

**Original Request Parameters:**
```http
_csrf=<valid_csrf_token>
&product_id=19
&price=699
&size=One+Size
```

**Modified Request Parameters:**
```http
_csrf=<valid_csrf_token>
&product_id=19
&price=1
&size=One+Size
```

**Relevant HTTP Request:**
```http
POST /subdomains/retailzone/cart/add HTTP/2
Host: retailzone.pwnedbox.site
Cookie: RETAILZONESID=<session_cookie>
Content-Type: application/x-www-form-urlencoded

_csrf=<valid_csrf_token>&product_id=19&price=1&size=One+Size
```

**Observed Result:**
- The product's original listed price is ₹699.
- The intercepted request was modified to submit `price=1`.
- The application is being tested for whether it accepts the client-supplied price instead of retrieving the trusted product price from the server.
- Earlier testing with `price=6` showed the manipulated price in the cart and resulting order. The supplied order evidence showed a product price of ₹6, delivery charge of ₹99, and total paid of ₹105.
- The ₹1 checkout result and corresponding order total have not yet been established by the evidence provided here.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/efd295a2-b930-4b92-b5a6-0f91aa383359" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/531d5841-316b-4586-8a56-50ecca39b253" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/63a29397-cefd-41ab-881a-9127991c1726" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1b7f117d-3746-4706-b925-cbb10eb82e7a" />

## Impact
If the server accepts the manipulated price during cart and checkout processing, an attacker may be able to purchase products below their intended prices.

- Unauthorized reduction of product prices.
- Potential financial losses and revenue impact.
- Abuse of cart and checkout functionality.
- Potential exploitation across multiple products or orders.

## Remediation
1. Never trust price values submitted by the client.
2. Retrieve the product's current price from the server-side database using the product ID.
3. Calculate cart subtotals, discounts, delivery charges, and order totals exclusively on the server.
4. Revalidate product prices during checkout and order creation.
5. Reject or ignore client-supplied price modifications.
