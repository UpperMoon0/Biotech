# Biotech 2.2

## Changed

- Migrate all six machine screens and all five hatch screens to OpenUI across Forge 1.20.1, NeoForge 1.21.1, and NeoForge 26.1.2.
- Require OpenUI MC 0.0.10 or newer within the 0.0.x compatibility line on clients.
- Replace the old screen textures with shared layered green glass surfaces while preserving vanilla inventory-slot interaction and tooltips.
- Normalize machine recipe layouts onto shared input, progress, output, secondary-requirement, energy, and fluid baselines so equivalent content no longer drifts between machines or states.
- Tighten item-count, output-chance, recipe-fluid, tank-value, and muted-text placement for consistent spacing and readability.
- Add an isolated OpenUI preview client that renders 56 deterministic machine/hatch PNGs across plain and textured backgrounds.
- Exercise the largest Slaughterhouse recipe in the active preview with all four rabbit outputs, including the second output row and 13% Rabbit Foot chance label.
- Render hatch inventory slots from production-created `Slot` objects rather than duplicated preview coordinates.
- Keep cross-target unit tests, generated-recipe parity, guide validation, and packaging checks green.
