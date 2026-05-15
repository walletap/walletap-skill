# Gift Card — Archetype

Pre-paid balance pass that customers can spend at the issuing brand. The balance decrements with each transaction; the pass auto-updates to reflect the new amount.

## When to use
- Customer pre-loads a monetary balance and spends it down
- Pass needs to show a current balance that updates after transactions
- Gift-giving use case (purchaser ≠ recipient)

## Pass type
`giftCard`

## Suggested palettes
- **Champagne & black** (premium / department store): `background #1A1A1A`, `foreground #F5E9D6`, `label #C9A876`
- **Brand-themed dark** (matches sister loyalty card): use the loyalty palette but bump label saturation +10%
- **Festive deep red** (holiday seasonal): `background #4A1A1A`, `foreground #F7E6DE`, `label #E0A893`

For gift cards specifically, **lean premium**. Even a $10 gift card should feel valuable.

## Recommended fields

**Header (1 field):**
```json
[
  { "id": "brand", "label": "BRAND", "fieldValue": "custom" }
]
```

**Front rows (1 row, balance + last-updated time):**
```json
[
  [
    { "id": "balance", "label": "BALANCE", "fieldValue": "balance" },
    { "id": "balanceUpdateTime", "label": "UPDATED", "fieldValue": "balanceUpdateTime", "dateFormat": "shortDate" }
  ]
]
```

**Back (`linkRows`):**
```json
[
  { "id": "code", "label": "Gift code", "fieldValue": "custom" },
  { "id": "terms", "label": "Terms", "fieldValue": "custom" },
  { "id": "support", "label": "Support", "fieldValue": "custom" }
]
```

The `code` field on the back is the actual redemption code — readable but not flashy.

## Redemption
- `enableBarcode: true` — the most reliable redemption path, scanned at POS
- `enableNFC: true` only if the brand has NFC terminals
- For online-only spend (e-commerce code), set `enableBarcode: false` and put the code prominently in `linkRows`

## Hero / strip image
A subtle pattern or gradient strip works well — avoid stock photos of gift boxes. The brand's wordmark on a textured background is a strong choice.

## Full template payload (example: Aurora Coffee Gift Card)
```json
{
  "name": "Aurora Coffee Gift Card",
  "type": "giftCard",
  "enableBarcode": true,
  "pass": {
    "backgroundColor": "#1A1A1A",
    "foregroundColor": "#F5E9D6",
    "labelColor": "#C9A876",
    "logo": { "fileId": "file_<logo>" },
    "header": [
      { "id": "brand", "label": "BRAND", "fieldValue": "custom" }
    ],
    "rows": [
      [
        { "id": "balance", "label": "BALANCE", "fieldValue": "balance" },
        { "id": "balanceUpdateTime", "label": "UPDATED", "fieldValue": "balanceUpdateTime", "dateFormat": "shortDate" }
      ]
    ],
    "linkRows": [
      { "id": "code", "label": "Gift code", "fieldValue": "custom" },
      { "id": "terms", "label": "Terms", "fieldValue": "custom" }
    ]
  }
}
```

## Issuing a first pass
```json
{
  "templateId": "<template_id>",
  "passes": [{
    "templateId": "<template_id>",
    "email": "recipient@example.com",
    "templateFields": {
      "brand": "Aurora Coffee",
      "balance": "€25.00",
      "code": "AURORA-X9K2-2026",
      "terms": "Valid at all Aurora Coffee locations. Non-refundable."
    }
  }]
}
```

## Updating balance after a transaction
```json
{
  "templateFields": {
    "balance": "€18.50",
    "balanceUpdateTime": 1715000000000
  }
}
```
`balanceUpdateTime` is a Unix timestamp (milliseconds) — Apple/Google Wallet renders it as a localized date.
