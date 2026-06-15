# ELEGOO Saturn 4 Ultra 16K Material Profiles for DragonFruit

This DragonFruit simple plugin adds two ELEGOO resin material entries for the ELEGOO Saturn 4 Ultra 16K CTB printer profile:

- Standard Plant-Based White
- ABS-Like Resin 3.0 Pro Black

The manifest includes `materialTemplates` for the current DragonFruit GitHub installer and `materialPresets` for DragonFruit builds that preserve targeted material presets. The targeted presets apply only to DragonFruit printer preset `elegoo-saturn-4-ultra-16k-ctb`.

## Install

1. Make this repository public on GitHub.
2. Open DragonFruit.
3. Go to Settings -> Plugins.
4. Import or install the plugin using the normal GitHub repository URL: `https://github.com/konoamu/dragonfruit-elegoo-s4u16k-materials`.
5. Do not use a `raw.githubusercontent.com` URL.
6. Do not upload a ZIP file.
7. If DragonFruit warns that the repository is unverified, review the manifest and acknowledge the warning only if you trust the repository contents.
8. Confirm the install preview shows `0 printer preset(s), 2 material template(s)`.
9. Select the ELEGOO Saturn 4 Ultra 16K CTB printer profile.
10. Add or select the two ELEGOO material templates for that printer.

## DragonFruit Compatibility Note

DragonFruit's current packaged GitHub installer preserves `materialTemplates`, but some builds do not preserve `materialPresets` through the Settings -> Plugins install flow. For that reason, this plugin publishes both:

- `materialTemplates`: installable through the current packaged plugin UI.
- `materialPresets`: full targeted preset data for DragonFruit builds that support material presets correctly.

No loose import-only JSON file is required.

## Contents

- `dragonfruit-plugin.json` is the DragonFruit plugin manifest.
- The manifest is data-only and contains the two material entries inline.
- No raw GitHub URL, ZIP file, or separate material import file is required.

## Materials

| Material | Brand | Family | Layer height | Normal exposure | Bottom exposure |
| --- | --- | --- | --- | --- | --- |
| Standard Plant-Based White | ELEGOO | standard | 0.05 mm | 2.6 s | 32 s |
| ABS-Like Resin 3.0 Pro Black | ELEGOO | abs-like | 0.05 mm | 2.8 s | 32 s |

## CTB Motion Defaults

The targeted `materialPresets` include these `.ctb` local settings:

- Lift distance: 1 mm + 5 mm
- Lift speed: 60 mm/min + 240 mm/min
- Retract speed: 240 mm/min + 60 mm/min
- Bottom lift distance: 3 mm + 4 mm
- Bottom lift speed: 60 mm/min + 180 mm/min
- Bottom retract speed: 180 mm/min + 60 mm/min
- Light-off delays and wait times: 0 s
- Projector PWM: 100%
- Minimum AA alpha: 35%
