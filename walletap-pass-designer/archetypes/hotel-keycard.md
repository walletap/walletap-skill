# Hotel Keycard — Archetype

Mobile keycard for hotel rooms. Active only between check-in and check-out, unlocks the room door via NFC, shows reservation details on the back.

## When to use
- Boutique hotel, resort, business hotel, vacation rental
- Guest unlocks the room with a phone tap (NFC)
- Pass expires at check-out and self-destructs

## Pass type
`generic`

## Suggested palettes
- **Deep teal & brass** (boutique / coastal): `background #1F2D2E`, `foreground #F5F5F0`, `label #C9B68C`
- **Warm taupe & cream** (resort / spa): `background #4A3F35`, `foreground #FAF4EC`, `label #D4B895`
- **Matte black & gold** (luxury / urban): `background #1A1A1A`, `foreground #F5E9D6`, `label #C9A876`

Hospitality skews warm and quiet. Don't use bright primary colors.

## Recommended fields

**Header (1 field):**
```json
[
  { "id": "hotel", "label": "HOTEL", "fieldValue": "custom" }
]
```

**Front rows (2 rows — room + guest, then dates):**
```json
[
  [
    { "id": "roomNumber", "label": "ROOM", "fieldValue": "custom" },
    { "id": "guestName", "label": "GUEST", "fieldValue": "custom" }
  ],
  [
    { "id": "checkIn", "label": "CHECK-IN", "fieldValue": "custom", "dateFormat": "dateYear" },
    { "id": "checkOut", "label": "CHECK-OUT", "fieldValue": "custom", "dateFormat": "dateYear" }
  ]
]
```

**Back (`linkRows`):**
```json
[
  { "id": "reservationNumber", "label": "Reservation", "fieldValue": "custom" },
  { "id": "address", "label": "Address", "fieldValue": "custom" },
  { "id": "phone", "label": "Front desk", "fieldValue": "custom" },
  { "id": "wifi", "label": "Wi-Fi password", "fieldValue": "custom" },
  { "id": "amenities", "label": "Amenities", "fieldValue": "custom" }
]
```

The Wi-Fi password on the back is a tiny detail that genuinely delights guests.

## Redemption
- `enableNFC: true` — required. The door lock reads the pass.
- `enableBarcode: false` — barcodes don't unlock doors.

## Authentication
`requireAuthentication: true` — strongly recommended. Anyone holding the phone shouldn't be able to enter the room without Face/Touch ID. Standard practice in hospitality mobile keys.

## Full template payload (example: boutique teal palette)
```json
{
  "name": "The Westwell — Room Key",
  "type": "generic",
  "enableNFC": true,
  "enableBarcode": false,
  "requireAuthentication": true,
  "pass": {
    "backgroundColor": "#1F2D2E",
    "foregroundColor": "#F5F5F0",
    "labelColor": "#C9B68C",
    "logo": { "fileId": "file_<logo>" },
    "header": [
      { "id": "hotel", "label": "HOTEL", "fieldValue": "custom" }
    ],
    "rows": [
      [
        { "id": "roomNumber", "label": "ROOM", "fieldValue": "custom" },
        { "id": "guestName", "label": "GUEST", "fieldValue": "custom" }
      ],
      [
        { "id": "checkIn", "label": "CHECK-IN", "fieldValue": "custom", "dateFormat": "dateYear" },
        { "id": "checkOut", "label": "CHECK-OUT", "fieldValue": "custom", "dateFormat": "dateYear" }
      ]
    ],
    "linkRows": [
      { "id": "reservationNumber", "label": "Reservation", "fieldValue": "custom" },
      { "id": "address", "label": "Address", "fieldValue": "custom" },
      { "id": "phone", "label": "Front desk", "fieldValue": "custom" },
      { "id": "wifi", "label": "Wi-Fi password", "fieldValue": "custom" }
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
    "email": "guest@example.com",
    "templateFields": {
      "hotel": "The Westwell",
      "roomNumber": "412",
      "guestName": "Jane Doe",
      "checkIn": 1715000000000,
      "checkOut": 1715260000000,
      "reservationNumber": "WW-0482-2026",
      "address": "120 Lighthouse Way, Camden ME",
      "phone": "+1-207-555-0142",
      "wifi": "WestwellGuest / Welcome2026"
    }
  }]
}
```
