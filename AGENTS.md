# Repository Guidelines

This repository hosts a GitHub profile `README.md` and its standardized technology icons in `icons/`.

## Structure & Naming

- `README.md`: Profile README displaying technology icons.
- `icons/`: Processed SVG files using lowercase `snake_case` filenames (e.g., `android.svg`, `c_plus_plus.svg`, `github_actions.svg`).
- Leave existing `old-*.svg` files and unrelated files untouched.

## README Icon Format

Use this exact HTML format for each technology icon:

```html
<a href="[technology-official-link]"><img src="../main/icons/[technology-logo].svg" alt="Android" width="16" height="16"></a>&nbsp;
```

## Icon Sourcing

1. Always search [The SVG Repository](https://thesvg.org/) first for each technology logo.
2. If unavailable there, briefly search alternative sources.
3. When downloading from The SVG Repository, prefer the **Dark** version whenever available.
4. If a logo has more than two available versions on The SVG Repository, report the total version count and list all version names in your final summary.

## Icon Processing

1. Convert every downloaded logo to a standardized `64×64` SVG canvas (`width="64" height="64"`).
2. Preserve the original aspect ratio; do not stretch or distort.
3. Center the logo horizontally and vertically.
4. Scale proportionally so its longest edge touches the `64px` canvas boundary.
5. Preserve the original logo's visual appearance, colors, and design.
6. Save processed SVGs in `icons/`.
7. Use clean, valid SVG markup with no unnecessary metadata or embedded raster images.

## Boundaries & Verification

- Do not modify unrelated files or alter existing `README.md` formatting.
- Confirm every icon path referenced in `README.md` resolves to a file in `icons/`.
- Verify every generated SVG is valid XML/SVG and renders cleanly (centered, unclipped, proper aspect ratio).
