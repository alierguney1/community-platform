# ImageGallery (#5175) screenshots and video

Captured with Playwright (Chrome headless) from:
- New: Platform UI Storybook (`bunx storybook dev -p 6008`), stories under `Platform/ImageGallery`.
- Old: legacy Storybook at `main` (`packages/components`, port 6006) using the same local SVG fixtures for like-for-like comparison.

Files are prefixed `old-`, `new-`, or `compare-` (left = old, right = new).

| State | Old | New | Side-by-side |
| --- | --- | --- | --- |
| Default (several images, cover crop) | `old-default.png` | `new-default.png` | `compare-default.png` |
| Single image (no thumbnails) | `old-single.png` | `new-single.png` | `compare-single.png` |
| Many images (thumbnail wrapping) | `old-many.png` | `new-many.png` | `compare-many.png` |
| Portrait, `allowPortrait` (contained in 16:9) | `old-portrait.png` | `new-portrait.png` | `compare-portrait.png` |
| Wide, `allowPortrait` (natural ratio) | `old-wide.png` | `new-wide.png` | `compare-wide.png` |
| Mobile 375px, `allowPortrait` | `old-mobile.png` | `new-mobile-portrait.png` | `compare-mobile.png` |
| Mobile 375px, default crop | `old-mobile-default.png` | `new-mobile-default.png` | `compare-mobile-default.png` |
| PhotoSwipe lightbox | `old-lightbox.png` | `new-lightbox.png` | `compare-lightbox.png` |

Additional new Storybook states: `new-many.png` (many images), `new-all-variants.png` (both `allowPortrait` modes), `new-mobile.png` (Platform UI `Mobile` story).

Interaction recording: `image-gallery-interaction.mp4` — switching thumbnails, opening the PhotoSwipe lightbox, keyboard next/prev and closing, built from 8fps frames.
