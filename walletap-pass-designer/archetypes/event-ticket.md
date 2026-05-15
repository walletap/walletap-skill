# Event Ticket — Archetype

Time-bound entry pass for concerts, sports games, conferences, festivals. Renders a structured event layout in Google Wallet and an Apple-Wallet event style on iOS.

## When to use
- Single-use or limited-use entry at a venue
- Date, time, gate/section/seat are key
- QR or barcode at the gate

## Pass type
`eventTicket`

## Suggested palettes
- **Deep violet & lilac** (concert / club / nightlife): `background #2B1A4A`, `foreground #FFFFFF`, `label #E6A0FF`
- **Stadium navy & gold** (sports / arena): `background #0F1B2E`, `foreground #FFFFFF`, `label #E6BC4D`
- **Conference slate & cyan** (tech / business event): `background #1A2433`, `foreground #FFFFFF`, `label #6EC1E4`
- **Festival sunset** (outdoor / music festival): `background #3A1A2B`, `foreground #FBE8D5`, `label #E6965A`

For one-time events, match the event branding (if any). For a series / recurring venue, lean on venue identity.

## Recommended fields

**Header (1 field):**
```json
[
  { "id": "eventName", "label": "EVENT", "fieldValue": "eventName" }
]
```

**Front rows (2 rows — date/time on row 1, gate/row/seat on row 2):**
```json
[
  [
    { "id": "eventStart", "label": "DATE", "fieldValue": "eventStart", "dateFormat": "dateYear" },
    {},
    { "id": "eventStart", "label": "TIME", "fieldValue": "eventStart", "dateFormat": "time" }
  ],
  [
    { "id": "gate", "label": "GATE", "fieldValue": "gate" },
    { "id": "row", "label": "ROW", "fieldValue": "row" },
    { "id": "seat", "label": "SEAT", "fieldValue": "seat" }
  ]
]
```

The empty spacer `{}` between DATE and TIME visually centers them with breathing room.

For general admission events (no assigned seating), drop the second row and use a single `ticketType` field instead:
```json
[
  [
    { "id": "eventStart", "label": "DATE", "fieldValue": "eventStart", "dateFormat": "dateYear" },
    { "id": "eventStart", "label": "TIME", "fieldValue": "eventStart", "dateFormat": "time" }
  ],
  [
    { "id": "ticketType", "label": "ADMISSION", "fieldValue": "ticketType" }
  ]
]
```

**Back (`linkRows`):**
```json
[
  { "id": "venueName", "label": "VENUE", "fieldValue": "venueName" },
  { "id": "venueAddress", "label": "ADDRESS", "fieldValue": "venueAddress" },
  { "id": "doorsOpen", "label": "Doors open", "fieldValue": "doorsOpen", "dateFormat": "time" },
  { "id": "ticketNumber", "label": "Ticket #", "fieldValue": "ticketNumber" },
  { "id": "ticketHolderName", "label": "Ticket holder", "fieldValue": "ticketHolderName" },
  { "id": "finePrint", "label": "Terms", "fieldValue": "finePrint" }
]
```

## Redemption
- `enableBarcode: true` — required. The QR at the gate is the whole point.
- `enableNFC: true` if the venue has NFC turnstiles (some larger stadiums, fewer indoor venues).

## Hero image
For Google Wallet, a `template_hero` image (1032×336) lifts the pass enormously. Use the event poster, cropped wide. Skip if the event doesn't have artwork.

## Authentication
For high-value tickets that shouldn't be screenshotted: `requireAuthentication: true` — Face/Touch ID required to reveal the QR. Common for premium / VIP / very-secondary-market tickets.

## Full template payload (example: tech conference)
```json
{
  "name": "BuildConf 2026",
  "type": "eventTicket",
  "enableBarcode": true,
  "pass": {
    "backgroundColor": "#1A2433",
    "foregroundColor": "#FFFFFF",
    "labelColor": "#6EC1E4",
    "logo": { "fileId": "file_<logo>" },
    "hero": { "fileId": "file_<event_poster>" },
    "header": [
      { "id": "eventName", "label": "EVENT", "fieldValue": "eventName" }
    ],
    "rows": [
      [
        { "id": "eventStart", "label": "DATE", "fieldValue": "eventStart", "dateFormat": "dateYear" },
        {},
        { "id": "eventStart", "label": "TIME", "fieldValue": "eventStart", "dateFormat": "time" }
      ],
      [
        { "id": "gate", "label": "GATE", "fieldValue": "gate" },
        { "id": "row", "label": "ROW", "fieldValue": "row" },
        { "id": "seat", "label": "SEAT", "fieldValue": "seat" }
      ]
    ],
    "linkRows": [
      { "id": "venueName", "label": "VENUE", "fieldValue": "venueName" },
      { "id": "venueAddress", "label": "ADDRESS", "fieldValue": "venueAddress" },
      { "id": "doorsOpen", "label": "Doors open", "fieldValue": "doorsOpen", "dateFormat": "time" },
      { "id": "ticketNumber", "label": "Ticket #", "fieldValue": "ticketNumber" }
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
    "email": "attendee@example.com",
    "templateFields": {
      "eventName": "BuildConf 2026",
      "eventStart": 1779120000000,
      "doorsOpen": 1779118200000,
      "gate": "A",
      "row": "12",
      "seat": "34",
      "venueName": "Moscone Center",
      "venueAddress": "747 Howard St, San Francisco, CA",
      "ticketNumber": "BC26-00482",
      "ticketHolderName": "Jane Doe"
    }
  }]
}
```

Date fields are Unix timestamps in milliseconds. Apple and Google Wallet render them in the user's locale.
