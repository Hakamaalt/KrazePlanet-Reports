## An attacker can buy marketplace articles for lower prices as it allows for negative quantity values leading to business loss

## Description

**Affected URL:** https://marketplace.pwnedbox.site/

The bulk purchase functionality does not properly validate item quantities submitted by the client. By modifying the `article_1000` quantity from `1` to `-1` in the `POST /index.php?action=purchases-bulk` request, an attacker can manipulate the order total.

The application accepted the negative quantity and successfully processed the purchase, reducing the total from `$200.00` to `$60.00`.

## Steps to Reproduce

1. Log in to https://marketplace.pwnedbox.site/.
2. Add one `2000 Words` article and one `1000 Words` article to the order.
3. Proceed to the order review page.
4. Intercept the `POST /index.php?action=purchases-bulk` request using Burp Suite.
5. Change the `article_1000` quantity from `1` to `-1`.
6. Forward the modified request.
7. Verify that the order is placed and only `$60.00` is deducted from the wallet.

## POC (Proof of Concept)

**Lab Address:** https://marketplace.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/index.php?action=purchases-bulk`

**Vulnerable Parameter:** `items.article_1000`

**Original Request:**
```json
{
  "items": {
    "article_2000": 1,
    "article_1000": 1
  }
}
```

**Modified Request:**
```json
{
  "items": {
    "article_2000": 1,
    "article_1000": -1
  }
}
```

**Observed Result:**
- Original order total: `$200.00`.
- Original wallet balance: `$300.00`.
- Modified quantity for the `1000 Words` article: `-1`.
- The application successfully placed the order.
- The order receipt displayed `-1× 1000 Words @ $70.00`, resulting in `-$70.00`.
- Final amount deducted: `$60.00`.
- Wallet balance after the transaction: `$240.00`.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/4ed0c63b-c4ce-4032-a2fc-df08930918c7" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6cc86c18-0dd3-4646-8f8c-c2e69efb9478" />

## Impact

An attacker can manipulate marketplace purchase quantities to reduce the amount deducted from their wallet.

- Unauthorized reduction of purchase amounts.
- Financial losses to the marketplace.
- Manipulation of order and transaction records.
- Abuse of wallet-based purchasing functionality.

## Remediation

1. Implement strict server-side validation to reject zero and negative quantities.
2. Accept only positive integer quantities within defined limits.
3. Calculate item subtotals and final order amounts exclusively on the server.
4. Retrieve article prices from trusted server-side records.
5. Reject invalid purchase requests before creating orders or deducting wallet balances.
