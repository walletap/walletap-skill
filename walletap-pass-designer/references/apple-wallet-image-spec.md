# Apple Wallet Image Spec — Reference

Apple Wallet requires images at three pixel densities (1×, 2×, 3×) for non-Retina, Retina, and Retina-HD displays. The Walletap server auto-generates the variants when you call `upload_file_from_url` with a `purpose` set — you just need to source the largest practical version.

## Purposes and dimensions

| `purpose` | 1× (small) | 2× (Retina) | 3× (Retina HD) | Where it appears |
|---|---|---|---|---|
| `template_logo` | 160 × 50 | 320 × 100 | 480 × 150 | Top of every pass, beside the brand name |
| `template_icon` | 29 × 29 | 58 × 58 | 87 × 87 | Notification icon, smaller-than-pass surfaces |
| `template_strip` | 320 × 123 | 640 × 246 | 960 × 369 | Narrow band behind the front fields (Apple Wallet) |
| `template_thumbnail` | 90 × 90 | 180 × 180 | 270 × 270 | Square image on event ticket / boarding pass |
| `template_background` | 180 × 220 | 360 × 440 | 540 × 660 | Full-pass background (event ticket type only) |
| `template_hero` | 1032 × 336 | — | — | Wide hero on Google Wallet (no Apple equivalent) |
| `template_stamp` | 320 × 123 | 640 × 246 | 960 × 369 | Stamp icon for stamp-collection loyalty |

## Choosing what to upload

For **most pass types**, upload:
- `template_logo` — required. Brand wordmark or mark, transparent PNG.
- `template_icon` — recommended. Square, single color, used in notifications and at small sizes.

For **loyalty with stamps**:
- + `template_stamp` — silhouette of the brand mark or a representative item (☕ for coffee, ★ for generic).

For **event tickets**:
- + `template_hero` — wide event-poster crop. Lifts the pass dramatically on Google Wallet.
- Optionally `template_strip` for Apple Wallet — but pick one; they overlap.

For **gift cards and boutique loyalty**:
- + `template_strip` — subtle brand pattern or product close-up.

For **hotel keycards / generic memberships**:
- Logo only is usually enough. The pass should feel restrained, not busy.

## Sourcing images

- **Logos:** SVG → PNG render at 480 × 150 (3× logo size). Transparent background. The brand's existing logo file is almost always the right starting point.
- **Strips:** photography or texture, 960 × 369 minimum. Avoid stock images that look generic.
- **Heroes:** event poster cropped wide, or a hero photograph at 1032 × 336.
- **Stamps:** the simpler the better — flat, single-color silhouette, transparent background. 320 × 123 minimum (we'll upscale to 3× automatically).

## File format

PNG, JPEG, or WebP. PNG strongly preferred for logos / icons / stamps (transparency). JPEG fine for strips / heroes / backgrounds.

Max source size: 10 MiB. Source URLs that resolve to private / loopback IPs are refused (SSRF protection).
