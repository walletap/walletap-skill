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

## Stamp config — BOTH images are required
```json
{
  "useStampCollection": true,
  "stampCount": 10,
  "stamp": { "fileId": "<file id of stamp icon>" },
  "hero": { "fileId": "<file id of banner image>" }
}
```

Stamp cards REQUIRE **two** image uploads for the stamps to render at all:

- **`stamp`** — small icon for each stamp position. Single-color silhouette of a coffee bean, cup, or the brand's mark simplified. Upload with `purpose: "template_stamp"`.
- **`hero`** — wide banner image that sits behind the stamps as a dimmed background. The Walletap server composites the stamps on top of this banner to generate one PNG per possible collected-count. Without `hero` the banner generation is skipped and the pass shows no stamps. Upload with `purpose: "template_hero"`.

Default to 10 stamps. Use 5 for bakeries / sandwich shops where customers visit less frequently.

## Redemption
- `enableBarcode: true` — barista scans the pass at checkout to add a stamp
- `enableNFC: false` — unless the café actually has NFC terminals (rare)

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
    "hero": { "fileId": "file_<banner_image>" },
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

Stamp count is the top-level `collectedStamps` field — NOT `templateFields.balance`. The server reads it to pick the right pre-generated banner.

```json
{
  "templateId": "<template_id>",
  "passes": [{
    "templateId": "<template_id>",
    "email": "customer@example.com",
    "collectedStamps": 0,
    "templateFields": {
      "program": "Stamp Card",
      "accountName": "Jane Doe",
      "details": "Collect 10 stamps, get a free drink on us."
    }
  }]
}
```

To issue a pass that already has stamps collected (e.g., a migration from a paper card), set `collectedStamps` to the right number:

```json
{
  "templateId": "<template_id>",
  "passes": [{
    "templateId": "<template_id>",
    "email": "customer@example.com",
    "collectedStamps": 4,
    "templateFields": { "accountName": "Jane Doe" }
  }]
}
```
