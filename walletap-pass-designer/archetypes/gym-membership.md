# Gym Membership — Archetype

Recurring-billing membership pass that doubles as a door-unlock credential. NFC-tap at the door, barcode at the front desk, tier visible at a glance.

## When to use
- Gym, climbing gym, yoga studio, fitness club
- Members enter the building by tapping their phone (NFC)
- Tier matters (e.g., "All Access", "Off-Peak", "Premium")

## Pass type
`generic` — gyms are recurring memberships, not stamp-based loyalty.

## Suggested palettes
- **Charcoal & sunrise orange** (commercial gym energy): `background #0B1116`, `foreground #FFFFFF`, `label #E6965A`
- **Forest & sage** (yoga / wellness studio): `background #1F3A2D`, `foreground #F2F7F0`, `label #A7D5BB`
- **Slate & electric** (boutique HIIT): `background #1A1F2E`, `foreground #FFFFFF`, `label #5EE6C9`

## Recommended fields

**Header (1 field):**
```json
[
  { "id": "tier", "label": "TIER", "fieldValue": "custom" }
]
```

**Front rows (1 row, member name + member id):**
```json
[
  [
    { "id": "memberName", "label": "MEMBER", "fieldValue": "memberName" },
    { "id": "memberId", "label": "ID", "fieldValue": "memberId" }
  ]
]
```

**Back (`linkRows`):**
```json
[
  { "id": "validUntil", "label": "Valid through", "fieldValue": "validUntil", "dateFormat": "longDate" },
  { "id": "homeLocation", "label": "Home club", "fieldValue": "custom" },
  { "id": "support", "label": "Support", "fieldValue": "custom" }
]
```

## Redemption
- `enableNFC: true` — the primary use case. Member taps phone on door reader.
- `enableBarcode: true` — fallback at the front desk if NFC fails or for a guest.

## Authentication
For premium tiers / corporate gyms: `requireAuthentication: true` so a lost phone can't be used to enter the gym. For mass-market gyms, default to `false` — friction reduces usage.

## Full template payload (example: charcoal palette)
```json
{
  "name": "Iron & Oak Membership",
  "type": "generic",
  "enableNFC": true,
  "enableBarcode": true,
  "pass": {
    "backgroundColor": "#0B1116",
    "foregroundColor": "#FFFFFF",
    "labelColor": "#E6965A",
    "logo": { "fileId": "file_<logo>" },
    "header": [
      { "id": "tier", "label": "TIER", "fieldValue": "custom" }
    ],
    "rows": [
      [
        { "id": "memberName", "label": "MEMBER", "fieldValue": "memberName" },
        { "id": "memberId", "label": "ID", "fieldValue": "memberId" }
      ]
    ],
    "linkRows": [
      { "id": "validUntil", "label": "Valid through", "fieldValue": "validUntil", "dateFormat": "longDate" },
      { "id": "homeLocation", "label": "Home club", "fieldValue": "custom" },
      { "id": "support", "label": "Support", "fieldValue": "custom" }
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
    "email": "member@example.com",
    "templateFields": {
      "tier": "All Access",
      "memberName": "Jane Doe",
      "memberId": "M-2026-0482",
      "validUntil": 1810857600000,
      "homeLocation": "Brooklyn — Williamsburg",
      "support": "support@ironandoak.com"
    }
  }]
}
```
