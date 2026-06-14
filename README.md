# ELEGOO Saturn 4 Ultra 16K Material Profiles for DragonFruit

This DragonFruit simple plugin adds two ELEGOO resin material presets for the ELEGOO Saturn 4 Ultra 16K CTB printer profile:

- Standard Plant-Based White
- ABS-Like Resin 3.0 Pro Black

The presets target only DragonFruit printer preset `elegoo-saturn-4-ultra-16k-ctb`.

## Install

1. Publish this repository as a public GitHub repository.
2. Open DragonFruit.
3. Go to Settings -> Plugins.
4. Import or install the plugin using the normal GitHub repository URL: `https://github.com/konoamu/dragonfruit-elegoo-s4u16k-materials`.
5. Do not use a `raw.githubusercontent.com` URL.
6. Do not upload a ZIP file.
7. Select the ELEGOO Saturn 4 Ultra 16K CTB printer profile.
8. Look for the two ELEGOO material presets in the material preset list.

DragonFruit may show an unverified plugin warning for third-party repositories. Review the manifest and acknowledge the warning only if you trust the repository contents.

## Contents

- `dragonfruit-plugin.json` is the DragonFruit plugin manifest.
- `dragonfruit-plugin.json` uses `materialPresetPaths`, matching the official `Open-Resin-Alliance/df-plugin-sirayatech` material profile layout.
- `materials/elegoo/saturn-4-ultra-16k.json` contains the two ELEGOO material presets.
- No ZIP file or raw GitHub URL is required.

## Presets

| Material | Brand | Family | Layer height | Normal exposure | Bottom exposure |
| --- | --- | --- | --- | --- | --- |
| Standard Plant-Based White | ELEGOO | standard | 0.05 mm | 2.6 s | 32 s |
| ABS-Like Resin 3.0 Pro Black | ELEGOO | abs-like | 0.05 mm | 2.8 s | 32 s |
