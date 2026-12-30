# image-diet-auditor

![logo](logo.png)

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Sample output (real run, excerpt)

From `agensi-creator-report.md`:

```markdown
# Image Diet Audit — https://www.agensi.io/creators/masboyalexandria

**Score: 73/100 (C)** · 19 <img> element(s) · 163 inline SVG(s) · total audited image weight 132.0 KB (135173 bytes) · estimated savings 12.3 KB (12607 bytes, estimate — see formula)

| # | Image | Format | Natural | Display | Bytes | Flags |
|---|---|---|---|---|---|---|
| 1 | /agensi-logo-256.webp | WebP | 256×256 | 112px | 6952 | oversized 2.29× (256px natural vs 112px display, 23.4% pixels wasted) |
| 2 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796141780922.png | PNG | 96×96 | 48px | 4942 | clean |
| 3 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134906698.png | PNG | 96×96 | 48px | 6181 | clean |
| 4 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134984092.png | PNG | 96×96 | 48px | 3967 | clean |
| 5 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796135332887.png | PNG | 96×96 | 48px | 4521 | clean |
| 6 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796135017215.png | PNG | 96×96 | 48px | 8929 | clean |
| 7 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796135144413.png | PNG | 96×96 | 48px | 6311 | clean |
| 8 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134887473.png | PNG | 96×96 | 48px | 4536 | clean |
| 9 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134964423.png | PNG | 96×96 | 48px | 5572 | clean |
| 10 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134605391.png | PNG | 96×96 | 48px | 5359 | clean |
| 11 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134455339.png | PNG | 96×96 | 48px | 6315 | clean |
| 12 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796133854682.png | PNG | 96×96 | 48px | 9916 | clean |
| 13 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796124506977.png | PNG | 96×96 | 48px | 9265 | clean |
| 14 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796123854857.png | PNG | 96×96 | 48px | 8267 | clean |
| 15 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796123007364.png | PNG | 96×96 | 48px | 11638 | legacy PNG (WebP/AVIF est. −30%) |
| 16 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796122179958.png | PNG | 96×96 | 48px | 13592 | legacy PNG (WebP/AVIF est. −30%) |
| 17 | …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796112841418.png | PNG | 96×96 | 48px | 11364 | legacy PNG (WebP/AVIF est. −30%) |
| 18 | data: URI | PNG | 320×320 | unknown | 3773 | missing width/height (CLS risk) |
| 19 | data: URI | PNG | 320×320 | unknown | 3773 | missing width/height (CLS risk) |

## Findings

- **#1 /agensi-logo-256.webp** (WebP, 6952 bytes, est. savings 1629 bytes):
  - oversized 2.29× (256px natural vs 112px display, 23.4% pixels wasted) — est. save 1629 bytes
- **#2 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796141780922.png** — clean (PNG, 96×96, 4942 bytes).
- **#3 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134906698.png** — clean (PNG, 96×96, 6181 bytes).
- **#4 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134984092.png** — clean (PNG, 96×96, 3967 bytes).
- **#5 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796135332887.png** — clean (PNG, 96×96, 4521 bytes).
- **#6 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796135017215.png** — clean (PNG, 96×96, 8929 bytes).
- **#7 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796135144413.png** — clean (PNG, 96×96, 6311 bytes).
- **#8 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134887473.png** — clean (PNG, 96×96, 4536 bytes).
- **#9 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134964423.png** — clean (PNG, 96×96, 5572 bytes).
- **#10 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134605391.png** — clean (PNG, 96×96, 5359 bytes).
- **#11 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796134455339.png** — clean (PNG, 96×96, 6315 bytes).
- **#12 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796133854682.png** — clean (PNG, 96×96, 9916 bytes).
- **#13 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796124506977.png** — clean (PNG, 96×96, 9265 bytes).
- **#14 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796123854857.png** — clean (PNG, 96×96, 8267 bytes).
- **#15 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796123007364.png** (PNG, 11638 bytes, est. savings 3491 bytes):
  - legacy PNG (WebP/AVIF est. −30%) — est. save 3491 bytes
- **#16 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796122179958.png** (PNG, 13592 bytes, est. savings 4078 bytes):
  - legacy PNG (WebP/AVIF est. −30%) — est. save 4078 bytes
- **#17 …ct-media/74d08081-c912-4e0b-bbad-f1bf26312f6d/1796112841418.png** (PNG, 11364 bytes, est. savings 3409 bytes):
  - legacy PNG (WebP/AVIF est. −30%) — est. save 3409 bytes
- **#18 data: URI** (PNG, 3773 bytes):
  - missing width/height (CLS risk)
  - oversized check skipped: display width unknown
- **#19 data: URI** (PNG, 3773 bytes):
  - missing width/height (CLS risk)
  - oversized check skipped: display width unknown

## Score formula (published)

Start 100. Oversized: −(5 + round(15 × wasted-pixel fraction)) per image, max −20 each. Legacy format (PNG/JPEG/GIF ≥10 KB): −4 each, cap −16. Missing lazy loading (every image after the first): −3 each, cap −12. Missing width/height: −3 each, cap −12. srcset w-descriptors without sizes: −2 each, cap −6. Missing alt: −1 each, cap −5. Lazy on first image: −2. Unreachable image: −3 each, cap −9. Floor 0. Grades: A ≥90, B ≥75, C ≥60, D ≥40, else F.

Deductions applied: oversized images (1) −9; legacy format ≥10 KB (3) −12; missing width/height — CLS risk (2) −6.

Estimates: oversized savings assume bytes scale with pixel area at the same format/quality (resize to 2× display width for retina). Legacy-format savings use a 30% factor (typical WebP/AVIF saving vs PNG/JPEG is ~25–35%). Both are estimates, not measurements. Candidate selection: srcset+sizes → smallest candidate ≥2× display width; srcset without sizes → largest (browser assumes 100vw); otherwise src.
```

## Proof (real subjects, 2 Dec 2026)

| Subject | Images | Image bytes | Est. savings | Score |
|---|---|---|---|---|
| Agensi creator page (live) | 19 | 135,173 | 12,607 | 73/100 (C) |
| Hashnode blog homepage (live) | 0 | 0 | 0 | 100/100 (A) |
| Forge-built landing page | 0 | 0 | 0 | 100/100 (A) |
| Planted fixture (labeled defects) | 4 | 1,937,028 | 1,289,953 | 64/100 (C) |

Sample reports: [live creator-page audit](sample-output/agensi-creator-report.md) · [planted-fixture audit](sample-output/fixture-report.md). Honest limits: audits served HTML only (JS-injected images, CSS backgrounds and video posters are out of scope); savings are estimates with stated factors, not measurements.

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99, listing in review; the direct listing link replaces this line the moment it goes live.

Disclosure: the Agensi link above is an affiliate link — joining through it may earn the creator a commission on purchases for 6 months at no extra cost to you.

## Pair it with

Build the page, rank the page, lighten the page. Forge, our Landing Page Builder, generates the landing page; SEO Fixer makes it rank; Image Diet Auditor makes sure the images on it aren't quietly costing you visitors. All three read real artifacts — built HTML, live pages, real image bytes — instead of guessing. See the creator profile for the full launch stack.

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
