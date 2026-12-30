# Image Diet Audit — examples/fixture/fixture.html

**Score: 64/100 (C)** · 4 <img> element(s) · 0 inline SVG(s) · total audited image weight 1891.6 KB (1937028 bytes) · estimated savings 1259.7 KB (1289953 bytes, estimate — see formula)

| # | Image | Format | Natural | Display | Bytes | Flags |
|---|---|---|---|---|---|---|
| 1 | hero.png | PNG | 2400×1600 | 600px | 1441963 | oversized 4× (2400px natural vs 600px display, 75% pixels wasted); legacy PNG (WebP/AVIF est. −30%) |
| 2 | photo.jpg | JPEG | 1200×800 | 1200px | 334445 | legacy JPEG (WebP/AVIF est. −30%); no lazy loading; srcset w-descriptors without sizes |
| 3 | nodims.png | PNG | 800×600 | unknown | 5344 | no lazy loading; missing width/height (CLS risk); missing alt |
| 4 | good.webp | WebP | 800×600 | 800px | 155276 | clean |

## Findings

- **#1 hero.png** (PNG, 1441963 bytes, est. savings 1189619 bytes):
  - oversized 4× (2400px natural vs 600px display, 75% pixels wasted) — est. save 1081472 bytes
  - legacy PNG (WebP/AVIF est. −30%) — est. save 108147 bytes
- **#2 photo.jpg** (JPEG, 334445 bytes, est. savings 100334 bytes):
  - legacy JPEG (WebP/AVIF est. −30%) — est. save 100334 bytes
  - no lazy loading
  - srcset w-descriptors without sizes
- **#3 nodims.png** (PNG, 5344 bytes):
  - no lazy loading
  - missing width/height (CLS risk)
  - missing alt
  - oversized check skipped: display width unknown
- **#4 good.webp** — clean (WebP, 800×600, 155276 bytes).

## Score formula (published)

Start 100. Oversized: −(5 + round(15 × wasted-pixel fraction)) per image, max −20 each. Legacy format (PNG/JPEG/GIF ≥10 KB): −4 each, cap −16. Missing lazy loading (every image after the first): −3 each, cap −12. Missing width/height: −3 each, cap −12. srcset w-descriptors without sizes: −2 each, cap −6. Missing alt: −1 each, cap −5. Lazy on first image: −2. Unreachable image: −3 each, cap −9. Floor 0. Grades: A ≥90, B ≥75, C ≥60, D ≥40, else F.

Deductions applied: oversized images (1) −16; legacy format ≥10 KB (2) −8; missing lazy loading (2) −6; missing width/height — CLS risk (1) −3; srcset without sizes (1) −2; missing alt (1) −1.

Estimates: oversized savings assume bytes scale with pixel area at the same format/quality (resize to 2× display width for retina). Legacy-format savings use a 30% factor (typical WebP/AVIF saving vs PNG/JPEG is ~25–35%). Both are estimates, not measurements. Candidate selection: srcset+sizes → smallest candidate ≥2× display width; srcset without sizes → largest (browser assumes 100vw); otherwise src.
