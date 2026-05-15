# Coffee Shop Loyalty — Archetype

Stamp-card loyalty pass for cafés, bakeries, brunch spots. Counts repeat visits and rewards a free item after N stamps.

## When to use
- Brand is a café, coffee shop, bakery, juice bar, brunch restaurant
- Customer earns one stamp per purchase / visit
- Reward is a free item (drink, pastry) after collecting all stamps

## Pass type
`loyalty`

## Suggested palettes (pick one based on the brand's vibe)
- **Espresso & cream** (warm, traditional): `background #3A2A1F`, `foreground #F7F2EA`, `label #C9A876`
- **Forest & sage** (third-wave / sustainable): `background #1F3A2D`, `foreground #F2F7F0`, `label #A7D5BB`
- **Terracotta & sand** (Mediterranean / Italian): `background #8C3A28`, `foreground #FBF1E6`, `label #E0B58C`
- **Matte black & gold** (high-end speciality): `background #1A1A1A`, `foreground #F5E9D6`, `label #C9A876`

## Recommended fields

**Header (1 field):**
```json
[
  { "id": "program", "label": "PROGRAM", "fieldValue": "custom" }
]
```
Set `program` per-pass to the loyalty program name (e.g., "Stamp Card").

**Front rows (1 row, 2 fields side-by-side):**
```json
[
  [
    { "id": "accountName", "label": "MEMBER", "fieldValue": "accountName" },
    { "id": "balance", "label": "STAMPS", "fieldValue": "balance" }
  ]
]
```

**Back (`linkRows`):**
```json
[
  { "id": "details", "label": "How it works", "fieldValue": "custom" },
  { "id": "terms", "label": "Terms", "fieldValue": "custom" }
]
```

## Stamp config
```json
{
  "useStampCollection": true,
  "stampCount": 10,
  "stamp": { "fileId": "<upload coffee bean / cup icon>" }
}
```

Default to 10 stamps. Use 5 for bakeries / sandwich shops where customers visit less frequently. Stamp icon should be a single-color silhouette — a coffee bean, a cup, or the brand's mark simplified. Upload via `upload_file_from_url` with `purpose: "template_stamp"`.

## Redemption
- `enableBarcode: true` — barista scans the pass at checkout to add a stamp
- `enableNFC: false` — unless the café actually has NFC terminals (rare)

## Hero / strip image
Skip both unless the brand has strong photography. A clean color background with a centered logo looks more polished than a stock-photo-of-coffee strip.

## Full template payload (example: Aurora Coffee, forest palette)
```json
{
  "name": "Aurora Coffee Loyalty",
  "type": "loyalty",
  "enableBarcode": true,
  "pass": {
    "backgroundColor": "#1F3A2D",
    "foregroundColor": "#F2F7F0",
    "labelColor": "#A7D5BB",
    "logo": { "fileId": "file_<logo>" },
    "useStampCollection": true,
    "stampCount": 10,
    "stamp": { "fileId": "file_<bean_icon>" },
    "header": [
      { "id": "program", "label": "PROGRAM", "fieldValue": "custom" }
    ],
    "rows": [
      [
        { "id": "accountName", "label": "MEMBER", "fieldValue": "accountName" },
        { "id": "balance", "label": "STAMPS", "fieldValue": "balance" }
      ]
    ],
    "linkRows": [
      { "id": "details", "label": "How it works", "fieldValue": "custom" }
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
      "program": "Stamp Card",
      "accountName": "Jane Doe",
      "balance": 0,
      "details": "Collect 10 stamps, get a free drink on us."
    }
  }]
}
```
