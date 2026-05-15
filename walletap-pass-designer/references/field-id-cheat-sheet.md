# Field ID Cheat Sheet — Reference

Standard, structured field IDs that Apple Wallet and Google Wallet recognize and render with platform-specific affordances (localized dates, native event-ticket layouts, balance updates). Always prefer these over custom IDs when the conceptual field matches.

When `fieldValue` is set to one of these IDs, the platform binds the value automatically. When `fieldValue: "custom"`, you fill the value through `templateFields[id]` at pass-issuance time.

## Event ticket (`type: "eventTicket"`)

| Field ID | Renders as | Notes |
|---|---|---|
| `eventName` | Event title | Used in header. Pair with `dateFormat: null`. |
| `eventStart` | Start date/time | Use `dateFormat: "dateYear"` for date, `"time"` for time. Two fields can share the same ID with different `dateFormat`s. |
| `eventEnd` | End date/time | Same dateFormat options as `eventStart`. |
| `doorsOpen` | Door / gate open time | Usually `dateFormat: "time"`. Put on back. |
| `venueName` | Venue name | Usually back. |
| `venueAddress` | Venue address | Usually back. Multi-line OK. |
| `gate` | Entry gate | Front, on the seating row. |
| `section` | Section | Front, on the seating row. |
| `row` | Row | Front, on the seating row. |
| `seat` | Seat | Front, on the seating row. |
| `ticketHolderName` | Name on ticket | Back. |
| `ticketType` | Admission level (GA, VIP) | Front or back. |
| `ticketNumber` | Ticket number / serial | Back. |
| `finePrint` | Terms / fine print | Back, smaller text. |

## Loyalty (`type: "loyalty"`)

| Field ID | Renders as | Notes |
|---|---|---|
| `accountName` | Member name | Front, prominent. |
| `accountId` | Member ID | Front or back. |
| `balance` | Points or stamps | Front. For stamp cards this is the stamp count (integer). For points programs this is the points total. |
| `rewardsTier` | Tier label (Silver, Gold, Platinum) | Header. |
| `program` | Program / brand name | Header or front. |
| `memberSince` | Join date | Back, with `dateFormat: "longDate"`. |
| `nextRewardAt` | Threshold for next reward | Back. |

## Gift card (`type: "giftCard"`)

| Field ID | Renders as | Notes |
|---|---|---|
| `balance` | Current balance | Front, prominent. Include currency symbol in the value (`"€25.00"`, `"$10.00"`). |
| `balanceUpdateTime` | Last balance change | Front or back, with `dateFormat: "shortDate"` or `"longDate"`. Unix timestamp in ms. |
| `pin` | Optional PIN to unlock spend | Back. |
| `brand` | Issuing brand | Header. |
| `code` | Redemption code | Back. |

## Offer (`type: "offer"`)

| Field ID | Renders as | Notes |
|---|---|---|
| `validUntil` | Expiry date | Front. `dateFormat: "longDate"`. |
| `provider` | Brand / issuer | Header. |
| `details` | Offer copy | Front. |
| `finePrint` | Terms | Back. |

## Generic (`type: "generic"`)

The `generic` type doesn't have structured IDs — most fields will be `fieldValue: "custom"` with whatever IDs you invent. The conventions below are not Apple/Google-native, but they're consistent across Walletap.

| Convention | Used for |
|---|---|
| `memberName` | Cardholder name |
| `memberId` | Cardholder ID |
| `validUntil` | Expiry or renewal date |
| `tier` | Membership tier |

## `dateFormat` modifiers (any date field)

| Value | Apple Wallet renders | Google Wallet renders | Use for |
|---|---|---|---|
| `dateYear` | `Jan 12, 2026` | `Jan 12, 2026` | Event dates, expiry dates |
| `time` | `7:30 PM` | `19:30` (localized) | Show time |
| `shortDate` | `1/12/26` | `1/12/2026` | Compact updates |
| `longDate` | `Monday, January 12, 2026` | same | Member-since, milestone dates |
| `dateTime` | `Jan 12, 2026, 7:30 PM` | same | Combined |
| `relative` | `Today`, `Tomorrow`, `Jan 12` | similar | Boarding-pass style |

Date values must be Unix timestamps in **milliseconds**.

## Custom IDs

For fields that don't match any standard ID, set `fieldValue: "custom"` and use a descriptive ID (`reservationNumber`, `homeLocation`, `wifi`, `roomNumber`). The data is rendered as plain text — no platform-specific formatting, but no constraints either.

When fewer than 3 standard fields apply for the front of the pass, mix custom + structured. The structured ones unlock native rendering; the custom ones fill in the rest.
