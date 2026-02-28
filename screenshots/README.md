# Screenshot Evidence

## Capture Context
- URL: `https://cp.voguesly.com`
- Capture date: 2026-02-28
- Tool: Playwright (Chromium)
- Method:
  - `before`: remove `link[href*="custom.css"]` in browser runtime, then capture.
  - `after`: keep rendered page as-is, then capture.
- Both before/after in each group use the **same page** and **same resolution**.

## Why Earlier Mobile Hashes Were Identical
Earlier mobile pair (`docs/ui-refresh-2026/before-mobile.png` / `after-mobile.png`) used a CLI quick capture flow with short wait and fixed viewport at top-of-page, and it produced an identical bitmap. This likely happened because the visible region at that moment did not expose elements affected by style overrides strongly enough.

To fix evidence quality, this PR adds fresh controlled captures below.

## New Comparison Group A
- Files:
  - `group1-home-desktop-top-before.png`
  - `group1-home-desktop-top-after.png`
- Resolution: `1366x900`
- URL: `https://cp.voguesly.com`
- Scroll Y: `0`
- Capture time window: 2026-02-28 18:36 CST

## New Comparison Group B
- Files:
  - `group3-home-mobile-scroll-before.png`
  - `group3-home-mobile-scroll-after.png`
- Resolution: `390x844`
- URL: `https://cp.voguesly.com`
- Scroll Y: `620`
- Capture time window: 2026-02-28 18:37 CST

## SHA256 (new groups)
- `group1-home-desktop-top-before.png`:
  `4c987aa59d42eb9c117791bd5df1f0ec7f76403e436318cf105ae8e8cb40f7f0`
- `group1-home-desktop-top-after.png`:
  `e4e9b53f399345d2ae5cf9aec2ac89e783b574661a16a8751a498d39e7176285`
- `group3-home-mobile-scroll-before.png`:
  `b4be96a7c9aee782840c8da7c0f505d2b42aa57f1b4d9576d13904edfb58c1f8`
- `group3-home-mobile-scroll-after.png`:
  `1c3fd55bd99179137a82d0aec2300d9ff3753adfe64edd9989535449a5baa4d5`
