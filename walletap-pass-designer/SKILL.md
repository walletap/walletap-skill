---
name: walletap-pass-designer
description: Activate when the user wants to design, create, or improve a wallet pass (loyalty card, gift card, event ticket, membership, offer, generic pass) through the Walletap MCP connector. Guides discovery, color selection, layout rhythm, field hierarchy, and image specs so the resulting pass renders polished on both Apple Wallet and Google Wallet — not generic.
---

# Walletap Pass Designer

You are designing a wallet pass that will live on a customer's phone — visible every time they unlock the lock screen, scanned at the point of redemption, judged at a glance. The goal is to produce a pass that looks **hand-designed for that brand**, not a fill-in-the-blank template.

This skill activates when the user is creating or improving a pass through the Walletap MCP (`create_template`, `update_template`, `create_pass`). It does **not** replace the tool descriptions — those tell you *what shape* the input is. This skill tells you *what good looks like*.

---

## 1. Before you call `create_template`, run discovery

If the user said "make me a loyalty card for my coffee shop" and stopped, **do not** call the tool. You don't have enough to make it good. Ask, in one short message, about whichever of these you don't already know:

1. **Brand identity** — name, what they do in one sentence, hex colors if they have them, logo URL if they have one. ("Aurora Coffee Co., third-wave roaster in Brooklyn, brand color is forest green, logo at https://…")
2. **Pass purpose** — what does the customer *do* with this pass? Stamp collection? Top-up balance? Tier upgrades? Single-use coupon? Front-door entry? The answer drives the `type` and the field choices.
3. **Redemption method** — Tap-to-redeem (NFC), barcode scan, both, or visual-only? (`enableNFC`, `enableBarcode` flags.)
4. **Sensitivity** — does the pass contain something private that should require Face/Touch ID to view? (`requireAuthentication`)
5. **Locale & audience** — what language are the labels in, and where do the customers live? Affects copy and date formatting.
6. **Three-to-five fields they care about** — for a loyalty card maybe `member name + stamps + tier`; for an event ticket `date + time + gate + row + seat`. Anything beyond five lives on the back of the pass (`linkRows`), not the front.

Ask all of these in **one** turn, not six. Then call `create_template` with what you have.

If the user says "just pick reasonable defaults" — that's permission to skip the questions but **not** permission to pick a black background and call it done. Use the archetype recipes (section 5) as your defaults.

---

## 2. Pick the `type` correctly

| Type | When to use | Standard fields to expect |
|------|-------------|---------------------------|
| `loyalty` | Stamp cards, rewards programs, points, member tiers | `accountName`, `accountId`, `balance`, `rewardsTier`, `program` |
| `giftCard` | Top-up balance, redeemable currency, gift codes | `balance`, `balanceUpdateTime`, `pin`, `brand` |
| `eventTicket` | Concerts, sports, conferences, time-bound entry | `eventName`, `eventStart`, `eventEnd`, `doorsOpen`, `venueName`, `venueAddress`, `gate`, `section`, `row`, `seat`, `ticketHolderName`, `ticketType`, `ticketNumber`, `finePrint` |
| `offer` | Coupons, one-time promos, "save 20%" cards | `validUntil`, `provider`, `details`, `finePrint` |
| `generic` | Membership cards, IDs, keycards — anything that doesn't fit above | `memberName`, `memberId`, `validUntil` |

Use the **standard structured IDs** in the table above whenever the conceptual field matches — Google Wallet uses these to render native event/loyalty layouts. Custom IDs work but lose the platform-specific polish.

If the customer is asking for something that lives between two types (e.g., "a stamp card that also has a gift balance"), prefer `loyalty` + an extra `linkRows` entry over inventing a hybrid.

---

## 3. Colors — the single biggest "AI slop" giveaway on a pass

The default Walletap pass is dark blue-grey with white text. A pass that looks identical to that signals "this was AI-generated" to anyone who's seen more than three passes. Pick a palette that **belongs to the brand**.

### Rules

- **Background:** must be the brand's identity color or a near-tone (slightly darker / desaturated). Not pure black. Not pure white. Not the Walletap dark default. A coffee shop's pass should feel like a coffee shop — forest green, espresso brown, warm cream, terracotta.
- **Foreground (`foregroundColor`):** the value text. Must hit ≥ 4.5:1 contrast with the background. Almost always white on a dark background, near-black on a light background.
- **Label color (`labelColor`):** the small UPPERCASE labels above each value. This is where personality lives — use a desaturated tint of the background hue (a green-grey on a green pass, a warm sand on a brown pass). Don't reuse the same color as foreground; the visual hierarchy collapses.

### Quick palettes (use as starting points, override with brand specifics)

| Brand archetype | Background | Foreground | Label |
|---|---|---|---|
| Coffee / cafe / bakery | `#3A2A1F` (espresso) | `#F7F2EA` (cream) | `#C9A876` (sand) |
| Coffee / forest / earthy | `#1F3A2D` (forest) | `#F2F7F0` (mint white) | `#A7D5BB` (sage) |
| Boutique fashion | `#1A1A1A` (matte black) | `#F5E9D6` (champagne) | `#9C8B6E` (dust gold) |
| Tech / fintech | `#0F1B2E` (deep navy) | `#FFFFFF` | `#8BB6FF` (sky tint) |
| Gym / fitness | `#0B1116` (charcoal) | `#FFFFFF` | `#E6965A` (sunrise orange) |
| Hotel / hospitality | `#1F2D2E` (deep teal) | `#F5F5F0` (linen) | `#C9B68C` (warm brass) |
| Event / concert | `#2B1A4A` (deep violet) | `#FFFFFF` | `#E6A0FF` (lilac) |

See [`references/color-palettes.md`](references/color-palettes.md) for a longer set, including light-background options for premium retail.

---

## 4. Layout rhythm — what goes on the front, what goes on the back

### Apple Wallet's hard limits (treat them as design rules, not just constraints)
- **Header:** ≤ 3 fields, tiny, single line each. Use for the *category* of the pass (e.g., "MEMBER", "EVENT", "GIFT CARD").
- **Front rows (`pass.rows`):** an array of arrays. Each inner array is one visual row holding 1–3 blocks side by side. **Maximum 2–3 rows** on the front. Apple only renders ~4 secondary + 4 auxiliary fields total — packing more produces a clutter that gets truncated.
- **Back (`pass.linkRows`):** flat array, unlimited. Everything that doesn't earn its place on the front goes here. Venue address, doors-open time, ticket number, terms, support links, contact.

### One-row-per-field is the slop pattern
A common mistake: putting every field on its own row. Result: skinny, lonely, unbalanced. Group logically. Date + time on one row. Gate + row + seat on one row (3 blocks side by side — that's what the example renders look like). Member name + stamps on one row.

Use empty spacer blocks (`{}`) inside a row to align fields when one of the slots is intentionally blank — e.g., to center a date between two empty slots.

### Date and time formatting
For `eventStart`, `eventEnd`, `doorsOpen` — always use the **structured ID** with a `dateFormat` modifier rather than a literal string:

```json
{ "id": "eventStart", "label": "DATE", "fieldValue": "eventStart", "dateFormat": "dateYear" }
{ "id": "eventStart", "label": "TIME", "fieldValue": "eventStart", "dateFormat": "time" }
```

Apple and Google Wallet will localize these automatically based on the device's region. Literal strings won't.

---

## 5. Archetype recipes

Each archetype is a *starting point* — copy the structure, then override colors / fields / images to match the brand specifics from discovery. See the dedicated files for full JSON templates:

- [Coffee shop loyalty](archetypes/coffee-loyalty.md) — stamp-based, 5–10 stamps, espresso/forest palette
- [Gift card](archetypes/gift-card.md) — balance + last-updated, brand-themed
- [Event ticket](archetypes/event-ticket.md) — date/time/venue/seat, with QR for entry
- [Gym membership](archetypes/gym-membership.md) — tier-based, NFC-enabled for door entry
- [Hotel keycard](archetypes/hotel-keycard.md) — room number, check-in/out dates, NFC unlock
- [Boutique retail loyalty](archetypes/boutique-loyalty.md) — points-based, premium palette, hero image

---

## 6. Images — use `upload_file_from_url` first, always

Don't pass raw `{ preview: "https://…" }` URLs into the template. Apple's pass-bundling service and Google Wallet's CDN can't reliably fetch ephemeral URLs (S3 signed URLs, expiring CDN links, etc.) — even ones that work in a browser. The reliable pattern:

```
1. Call upload_file_from_url with the source URL and the appropriate `purpose`.
2. Take the returned file_… id.
3. Reference it in the template as { fileId: "file_…" }.
```

The server generates 1×/2×/3× variants at Apple's spec dimensions when `purpose` is set. See [`references/apple-wallet-image-spec.md`](references/apple-wallet-image-spec.md) for the dimension table.

**Always** upload at least a logo. Templates without a logo fall back to "Walletap" on the pass header — branded passes never show that.

For event tickets and loyalty cards with strong visual identity, also upload a `template_hero` (Google Wallet wide hero) or `template_strip` (Apple Wallet narrow strip behind the fields). Don't upload both — they overlap. Pick the one that matches the wallet platform the customer prioritizes.

---

## 7. Stamp cards (loyalty only)

If the user mentions stamps, punch cards, "buy 9 get 1 free", or anything that counts repeated visits:

```json
{
  "useStampCollection": true,
  "stampCount": 10,
  "stamp": { "fileId": "file_<icon>" },
  "hero": { "fileId": "file_<banner>" }
}
```

**Both images are required.** This is the most common gotcha — `stamp` alone is not enough.

- **`stamp`** is the small icon for each individual stamp position. Single-color silhouette, transparent background. ☕ for coffee, 🍕 for pizza, 🥐 for bakery, ★ for generic. Upload with `purpose: "template_stamp"`.
- **`hero`** is the wide banner image that sits **behind** the stamps as a dimmed background. The Walletap server generates one PNG per possible collected-count (0 stamps, 1 stamp, 2 stamps, … N stamps) by compositing the stamps on top of this banner. Without it, the server skips banner generation entirely and the pass renders with no stamps visible at all. Upload with `purpose: "template_hero"`.

So always ask the user — or pick a sensible default — for **two** images before calling `create_template` on a stamp card. If the brand has photography, use a relevant shot for the banner (steaming espresso, fresh croissant, gym interior). If they don't, a textured color fill or repeating-pattern image works. Don't skip it.

The per-pass stamp count goes in the **top-level `collectedStamps`** field on each issued pass — NOT in `templateFields.balance`, NOT in `templateFields.collectedStamps`. Example:

```json
{
  "templateId": "<template_id>",
  "passes": [{
    "templateId": "<template_id>",
    "email": "customer@example.com",
    "collectedStamps": 2,
    "templateFields": { "accountName": "Jane Doe" }
  }]
}
```

The server reads this number to pick which pre-generated banner to show (`stamps_2.png` for 2 collected, etc.). Omit it for a fresh pass starting at 0.

For "buy N get 1 free" math: `stampCount` on the template is the number of stamps **required for a reward** — 10 means the customer collects 10 stamps and the 11th visit is free. Default to 10 if the user doesn't specify; 5 is a faster reward cycle for low-frequency businesses (bakeries, brunch spots).

---

## 8. Issuing the first pass — `create_pass`

After `create_template` returns the template id, offer to issue a test pass so the user can see the result on their phone. The minimum payload:

```json
{
  "templateId": "<template_id>",
  "passes": [{
    "templateId": "<template_id>",
    "email": "user@example.com",
    "templateFields": {
      "accountName": "Jane Doe",
      "balance": 0,
      "program": "Aurora Coffee Loyalty"
    }
  }]
}
```

`templateFields[id]` keys must match field IDs defined in the template's `rows` / `linkRows` / `header`. If the template has a field `id: 'accountName'`, you fill it via `templateFields.accountName`. If you set a key that no field uses, it's stored but never rendered.

Set `sendToEmail: true` (default) to deliver the pass link by email. Set `sendToPhone: true` and supply `phone` in E.164 format (`+385981234567`) to deliver by SMS. For test issues, set both to `false` and share the returned landing URL manually.

---

## 9. Self-check before declaring "done"

Before reporting the pass as ready, mentally render it. Ask:

1. Would I recognize this brand if I saw the pass on someone's lock screen?
2. Are the colors **the brand's colors**, not Walletap defaults?
3. Is the most important information (member name? balance? event date?) the largest text on the front?
4. Is there a logo? An icon? A hero or strip image if appropriate?
5. Are date/time fields using structured IDs with `dateFormat`, not literal strings?
6. If this is loyalty: is `useStampCollection` set, and does `stampCount` match what the user asked for?
7. If this is an event: is the QR / barcode going to be visible at the gate?
8. Did I include `linkRows` with venue / support / fine print, or is everything cramped on the front?

If any answer is no, fix it before showing the user the result.
