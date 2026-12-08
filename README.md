# 144 Taiwanese Mahjong League: teaser site

Static one-page teaser. Open `index.html`, no build step.

Before launch:
- Trade number: in `index.html`, replace the `Call [contact number]` line with the `tel:` link noted in the comment above it.
- Sponsor logos: replace the four `.slot` placeholders in the Sponsors section with `<img>` tags.
- WhatsApp signup: the form validates and shows the success state but does not send numbers anywhere yet. Hook it up at the `TODO` in the script.

Light edition: `light/index.html`, served at `/light/`. Same signup behaviour and placeholders; it reuses the organiser logos from `assets/`.
