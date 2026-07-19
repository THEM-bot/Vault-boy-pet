# Vault Boy Web Pet Assets

This package contains framework-neutral assets for the Vault Boy website pet.

## Files to deploy

Upload these three files together in the same public/static directory:

- `spritesheet.webp` - transparent 8x9 animation atlas
- `pet.json` - character metadata and relative asset paths
- `animations.json` - grid geometry, state rows, frame counts, durations, and suggested triggers

`NOTICE.txt` is documentation only and does not need to be loaded by the website.

## Atlas geometry

- Image: 1536x1872 WebP with alpha
- Grid: 8 columns x 9 rows
- Cell: 192x208 pixels
- Frame coordinates: `x = column * 192`, `y = row * 208`
- Unused cells are transparent

Read `animations.json` instead of hard-coding row numbers. The `pointerEnter` trigger intentionally resolves to `waiting`; jumping has been removed. Repeated frames are intentional and create the slower approved motion.

## Suggested public path

```text
/assets/pets/vault-boy/
  spritesheet.webp
  pet.json
  animations.json
  NOTICE.txt
```

Serve the WebP with the MIME type `image/webp` and preserve the file without image optimization, resizing, recompression, or atlas cropping.
