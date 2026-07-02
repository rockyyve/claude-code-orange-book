# Generation Record

## Request

- Image set: Claude Code guide article placeholders
- Count: 49
- Ratio: 4:3 horizontal
- Dimensions: 1280 x 960
- Selected style: clean-lifestyle-guide

## Final Images

- Final images were generated locally from a controlled SVG visual system and exported to PNG with `sharp`.
- Renderer source: outputs/image-set-2026-07-02-claude-code-guide/clean-lifestyle-guide/render-clean-lifestyle-guide.mjs
- Final image set: 49 PNG files in this folder
- Final dimensions: 1280 x 960

## Provider Note

Provider-native generation was not used in this local rebuild. ZenMux was not used for final images. No API keys were stored or logged.

## Layout Repair

- 2026-07-02: Repaired the lower example strip on all 49 images with `scripts/fix-claude-guide-example-strip.py`.
- The repair moves the three colored pill labels to the right side of the example strip so they no longer overlap the example title or subtitle text.
