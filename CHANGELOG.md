# Changelog

## v0.1.0-preview.14

- Restored a smooth left-to-right rainbow Advanced Status header matching the user's Basic Info reference, sampling the actual Basic Info header palette.
- Aligned the 276px control to the same 280px background gradient at x2; no independent gradient, inner frame, white edge, or borrowed motifs.
- Preserved the user-confirmed repaired separator at y102 and all stat fields and labels.
- Verified seam-free normal-state composites, original dimensions, and clean chevrons across six textures. Updated the privacy-safe preview and release package; final game appearance awaits reload.

## v0.1.0-preview.13

- Repaired the broken separator above Advanced Status in both collapsed/expanded backgrounds.
- Screenshot pixels matched the source defect at y102: missing pixels at x172 and x174–194. Filled only those 22 pixels per texture (44 pixels total).
- Verified a continuous 280px line and unchanged pixels everywhere else, including plain cream header and pastel stat fields.
- Refreshed the privacy-safe preview and release package; final in-game appearance awaits reload.

## v0.1.0-preview.12

- Applied the user-approved plain-background fallback to Advanced Status: replaced the entire colored footer region and expand/collapse surfaces with the window's cream RGB(251,248,234).
- Removed the red/pink top lip, rainbow band and control outline. Preserved stat fields, labels, control positions, and original image dimensions.
- Kept the clean chevrons, with slightly darker arrows for pressed feedback; no border or background tint is added on press.
- Updated six assets and the privacy-safe preview. File checks passed; final in-game result awaits reload.

## v0.1.0-preview.11

- Removed the Advanced Status strip's inner outline, which appeared recessed against its surrounding rainbow backdrop.
- Matched normal-state control scanlines to the underlying panel footer at its observed y104 placement instead of fitting a separate gradient into the control.
- Verified the combined y103–123 gradient remains pixel-identical at the seam; kept chevrons, dimensions and darker pressed feedback.
- Updated four strip assets and the character-free preview. Local checks passed; final in-game appearance awaits reload.

## v0.1.0-preview.10

- Rebuilt the four Advanced Status expand/collapse strips with a straight, symmetric 1px themed border and a full interior Rainbow gradient.
- Removed white highlight edges, corner holes and the mismatched arrow-area backdrop.
- Reused the normal state's clean chevron mask for both normal/pressed states, fixing the pressed state's oversized dark patch.
- Kept 276×18 dimensions and control positions. Pixel assertions confirm identical edge thickness, 38 arrow pixels and zero white/magenta pixels in every strip.
- Refreshed the character-free preview and release ZIP; final in-game rendering awaits reload confirmation.

## v0.1.0-preview.9

- Removed borrowed white flower/snowflake/dot ornaments from the Advanced Status expand/collapse strips.
- Kept a clean Rainbow gradient, left-hand chevrons, borders, and normal/pressed states; only four existing strip textures changed.
- Refreshed the privacy-safe Status preview and release package. File validation passed; final in-game appearance awaits reload confirmation.

## v0.1.0-preview.8

- Added dedicated Status/Advanced Status textures based on the reference panel geometry, recolored to Rainbowtastic's cream and six pastel colors.
- Kept baked labels and field geometry; replaced reference character illustrations with original faint pastel ribbons.
- Added rainbow expand/collapse strips for normal and pressed states, retaining original 276×18 dimensions and transparency.
- Added a character-free panel preview; no live names, stats, guild, or equipment information is published.
- Six new assets validated locally. Modern status texture loading still awaits in-game confirmation.

## v0.1.0-preview.7

- Replaced hard rainbow bands in six bottom status-bar pieces with continuous top-to-bottom pastel interpolation: pink, peach, amber, yellow, sage, blue.
- Updated both 21px and 29px bar variants; preserved dimensions, non-gradient pixels, borders and transparency masks.
- Verified every body scanline has a distinct interpolated color and left/middle/right joins match exactly.
- Added a character-free status-bar preview and refreshed the manifest/release ZIP. In-game appearance remains pending confirmation.

## v0.1.0-preview.6

- Aligned Thai button labels to one shared font origin/baseline instead of centering each word by its individual visible glyph bounds.
- Moved OK and Sell labels down 2 pixels (seven normal/hover/pressed/disabled textures). Cancel and all button surfaces, dimensions, colors, and click areas remain unchanged.
- Updated the action-button asset-only preview, manifest, and release ZIP. Native-size image checks passed; in-game alignment awaits confirmation.

## v0.1.0-preview.5

- Smoothed all 26 action/dialogue button variants with 8× supersampled rounded surfaces, thinner blended outlines, and softer shadows.
- Kept Thai labels at native resolution for readability, original 42×20 dimensions, and the cream-peach/orange-yellow state palette.
- Preserved opaque cream backing to avoid new transparency holes; refreshed both character-free button previews.
- Local image validation passed; client-side appearance still awaits confirmation.

## v0.1.0-preview.4

- Framed NEXT, BACK, and CLOSE dialogue buttons with the same rounded cream-peach design and orange-yellow hover as the action buttons.
- Added Thai labels ถัดไป / กลับ / ปิด; preserved all nine original 42×20 normal/hover/pressed textures and client click areas.
- Added a dialogue-button asset-only preview with no personal information or game dialogue. Updated manifest and release ZIP.
- Local file and preview checks passed; in-game rendering awaits confirmation.

## v0.1.0-preview.3

- Rounded action buttons further and added soft cream-to-peach fills, subtle highlights/shadows, and warm brown Thai labels.
- Replaced blue hover with a theme-matched orange-yellow gradient; pressed buttons remain distinctly deeper peach.
- Preserved all 17 existing 42×20 button variants, including subdued disabled states. No interaction or trade logic changed.
- Updated the character-free asset preview, manifest, and release package. File validation passed; in-game rendering still needs confirmation.

## v0.1.0-preview.2

- Added matching cream/peach framed buttons for OK, Buy, Sell, Cancel, and Trade (17 texture variants).
- Added clear Thai labels and distinct light-blue hover, peach pressed, and subdued existing disabled states.
- Kept all original 42×20 dimensions; no click areas, trade conditions, or client logic changed.
- Added a character-free button-state preview and regenerated the asset manifest and release ZIP.
- File validation and preview inspection passed; in-game rendering still needs user confirmation.

## v0.1.0-preview.1

First public snapshot of the modified Rainbowtastic skin.

- Cream and pastel UI styling across equipment, shadow equipment, and skill hotkeys.
- Default-shaped gray-blue floor ovals for inventory slots; pink new-item markers.
- Warm NPC selection colors and framed trade buttons.
- Mint normal gauge graphics and pastel-blue replacement for the red gauge graphic set.
- Experimental shared frame spacing and modern Basic Info background override.
- Character-select hover artwork retained as an explicitly unresolved experiment, not a proven fix.
- Character-free, asset-only preview; original artwork credits and permission notices preserved.
- Asset manifest includes SHA-256 checksums. Backups, private screenshots, savedata, and game binaries are excluded.

In-game compatibility and known limitations are documented in README.md.
