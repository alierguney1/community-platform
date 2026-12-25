# ImageInput / MultipleImageInput (#5201) screenshots and video

Captured with Playwright (Chrome headless) from:
- New: Platform UI Storybook (`bun run storybook:ui`, port 6008), stories under `Forms/ImageInput`, `Forms/ImageInputDeleteOverlay` and `Forms/MultipleImageInput`.
- Old: legacy Storybook (`packages/components`, port 6006) with a temporary story wrapping the old `ImageInputV2` / `MultipleImageInput` in the same frames and local SVG fixtures (`src/components/ui/fixtures/image-input-*.svg`). The temporary story was deleted before commit.

Files are prefixed `old-`, `new-`, or `compare-` (left = old, right = new). The old Storybook page background is the legacy `#f4f6f7`; the new Storybook page is white. That is a Storybook harness difference, not a component style change.

| State | Old | New | Side-by-side |
| --- | --- | --- | --- |
| ImageInput, empty | `old-image-input-empty.png` | `new-image-input-empty.png` | `compare-image-input-empty.png` |
| ImageInput, with image | `old-image-input-with-image.png` | `new-image-input-with-image.png` | `compare-image-input-with-image.png` |
| ImageInput, hover delete overlay | `old-image-input-overlay-hover.png` | `new-image-input-overlay-hover.png` | `compare-image-input-overlay-hover.png` |
| ImageInput, `cornerIcon` at desktop width | `old-image-input-corner-icon-desktop.png` | `new-image-input-corner-icon-desktop.png` | `compare-image-input-corner-icon-desktop.png` |
| ImageInput, `cornerIcon` at mobile 375px | `old-image-input-corner-icon-mobile.png` | `new-image-input-corner-icon-mobile.png` | `compare-image-input-corner-icon-mobile.png` |
| ImageInput, empty at mobile 375px | `old-image-input-mobile.png` | `new-image-input-mobile.png` | `compare-image-input-mobile.png` |
| ImageInput, error (label, help, message, border) | `old-image-input-error.png` | `new-image-input-error.png` | `compare-image-input-error.png` |
| MultipleImageInput, empty | `old-multiple-image-input-empty.png` | `new-multiple-image-input-empty.png` | `compare-multiple-image-input-empty.png` |
| MultipleImageInput, with images | `old-multiple-image-input-with-images.png` | `new-multiple-image-input-with-images.png` | `compare-multiple-image-input-with-images.png` |
| MultipleImageInput, hover delete overlay | `old-multiple-image-input-hover.png` | `new-multiple-image-input-hover.png` | `compare-multiple-image-input-hover.png` |
| MultipleImageInput, at limit (4 of 4) | `old-multiple-image-input-at-limit.png` | `new-multiple-image-input-at-limit.png` | `compare-multiple-image-input-at-limit.png` |
| MultipleImageInput, uploading | `old-multiple-image-input-uploading.png` | `new-multiple-image-input-uploading.png` | `compare-multiple-image-input-uploading.png` |
| MultipleImageInput, error | `old-multiple-image-input-error.png` | `new-multiple-image-input-error.png` | `compare-multiple-image-input-error.png` |
| MultipleImageInput, mobile 375px | `old-multiple-image-input-mobile.png` | `new-multiple-image-input-mobile.png` | `compare-multiple-image-input-mobile.png` |

Additional new Storybook captures: `new-image-input-all-variants.png`, `new-image-input-with-image-field.png`, `new-image-input-keyboard-focus.png` (Tab to Delete reveals the overlay on focus).

Interaction recording: `image-input-interaction.mp4` — side-by-side old vs new, 3.4s at 8fps: choose an image (preview appears), hover to reveal the delete overlay, click Delete (returns to the Upload prompt). Built from screenshots of both Storybooks using the same local fixture image.
