# Repository Guidelines

This repository hosts a GitHub profile `README.md` and its standardized technology icons in `icons/`.

## Structure & Naming

- `README.md`: Profile README displaying technology icons.
- `icons/`: Processed SVG files using lowercase `snake_case` filenames (e.g., `android.svg`, `c_plus_plus.svg`, `github_actions.svg`).
- Leave existing `old-*.svg` files and unrelated files untouched.

## README Icon Format

Use this exact HTML format for each technology icon:

```html
<a href="[technology-official-link]"><img src="../main/icons/[technology-logo].svg" alt="Android" width="20" height="16"></a>
```

## Icon Sourcing

1. Always search [The SVG Repository](https://thesvg.org/) first for each technology logo.
2. If unavailable there, briefly search alternative sources.
3. When downloading from The SVG Repository, prefer the **Dark** version whenever available.
4. If a logo has more than two available versions on The SVG Repository, report the total version count and list all version names in your final summary.

## Icon Processing

1. Use an `80×64` SVG canvas (`width="80" height="64"`): fit the logo inside the left `64×64` area with `16px` transparent right padding (`4px` at `16px` display height).
2. Preserve the original aspect ratio; do not stretch or distort.
3. Center the logo horizontally and vertically within the left `64×64` area.
4. Scale proportionally so its longest edge touches the `64×64` boundary.
5. Preserve the original logo's visual appearance, colors, and design.
6. Save processed SVGs in `icons/`.
7. Use clean, valid SVG markup with no unnecessary metadata or embedded raster images.

## Documentation Guidelines

When modifying or creating specification documents:

- Be concise: Use simple, direct wording. Avoid unnecessary explanations, redundant statements, and overly technical language.
- Avoid over-documentation: Explain what needs to be known, not every detail of how a standard or technology works.
- Preserve critical requirements: Never omit important implementation rules or expected behaviors just to shorten the documentation.

## Boundaries & Verification

- Do not modify unrelated files or alter existing `README.md` formatting.
- Confirm every icon path referenced in `README.md` resolves to a file in `icons/`.
- Verify every generated SVG is valid XML/SVG and renders cleanly (centered, unclipped, proper aspect ratio).
