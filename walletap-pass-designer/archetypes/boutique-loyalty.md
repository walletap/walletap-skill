# Boutique Retail Loyalty — Archetype

Points-based loyalty for premium fashion, beauty, home, specialty retail. Less playful than coffee-shop stamps; more emphasis on tier, total spend, and rewards balance.

## When to use
- Boutique fashion, premium beauty, specialty home goods, jewelry, niche retailers
- Customers earn points per dollar spent (not stamps per visit)
- Tier-based perks ("Silver / Gold / Platinum")

## Pass type
`loyalty`

## Suggested palettes
- **Champagne & black** (premium fashion / beauty): `background #1A1A1A`, `foreground #F5E9D6`, `label #C9A876`
- **Ivory & rose** (beauty / spa retail): `background #FAF1EB`, `foreground #2A1A1A`, `label #B8826E`  ← light background, dark text
- **Forest & brass** (artisanal home / craft): `background #2A3A2D`, `foreground #F7F2EA`, `label #C9A876`
- **Pure black & silver** (luxury jewelry): `background #0A0A0A`, `foreground #FFFFFF`, `label #C0C0C0`

For boutique retail specifically, **light-background passes** can read more premium than dark — but only if the brand identity supports it. Beauty and resort brands often go light; menswear and minimalist tech usually go dark.

## Recommended fields

**Header (1 field):**
```json
[
  { "id": "tier", "label": "TIER", "fieldValue": "rewardsTier" }
]
```

**Front rows (1 row, name + points balance):**
```json
[
  [
    { "id": "accountName", "label": "MEMBER", "fieldValue": "accountName" },
    { "id": "balance", "label": "POINTS", "fieldValue": "balance" }
  ]
]
```

**Back (`linkRows`):**
```json
[
  { "id": "memberSince", "label": "Member since", "fieldValue": "custom", "dateFormat": "longDate" },
  { "id": "nextRewardAt", "label": "Next reward at", "fieldValue": "custom" },
  { "id": "perks", "label": "Tier perks", "fieldValue": "custom" },
  { "id": "support", "label": "Support", "fieldValue": "custom" }
]
```

## Stamp config
Skip. Boutique retail doesn't use stamps — points-based. Leave `useStampCollection` unset.

## Hero / strip image
A `template_strip` with brand product photography lifts premium retail enormously. A close-up of fabric texture, a perfume bottle's facets, the glint of a watch case. Avoid anything that says "stock photo".

## Redemption
- `enableBarcode: true` — customer presents at checkout, cashier scans, points added.
- `enableNFC: false` — boutiques rarely run NFC POS.

## Full template payload (example: champagne/black premium fashion)
```json
{
  "name": "Maison Coral — Insider",
  "type": "loyalty",
  "enableBarcode": true,
  "pass": {
    "backgroundColor": "#1A1A1A",
    "foregroundColor": "#F5E9D6",
    "labelColor": "#C9A876",
    "logo": { "fileId": "file_<logo>" },
    "strip": { "fileId": "file_<fabric_close_up>" },
    "header": [
      { "id": "tier", "label": "TIER", "fieldValue": "rewardsTier" }
    ],
    "rows": [
      [
        { "id": "accountName", "label": "MEMBER", "fieldValue": "accountName" },
        { "id": "balance", "label": "POINTS", "fieldValue": "balance" }
      ]
    ],
    "linkRows": [
      { "id": "memberSince", "label": "Member since", "fieldValue": "custom", "dateFormat": "longDate" },
      { "id": "nextRewardAt", "label": "Next reward at", "fieldValue": "custom" },
      { "id": "perks", "label": "Tier perks", "fieldValue": "custom" }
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
    "email": "customer@example.com",
    "templateFields": {
      "rewardsTier": "Gold",
      "accountName": "Jane Doe",
      "balance": 1240,
      "memberSince": 1672531200000,
      "nextRewardAt": "1500 points",
      "perks": "Free alterations · Birthday gift · Early sale access"
    }
  }]
}
```
