# Last One pack design

The flip-top pack drawn by the widget. Every widget size draws this same box; only its size changes. All of it is drawn in code in [`claude-widget/widget.js`](../claude-widget/widget.js) (`packArt` and `pack`), with no images.

| Closed | Open, 6 logged |
| --- | --- |
| ![Closed pack](pack-closed.png) | ![Open pack](pack-open.png) |

## Proportions

Measured from the full drawing height `h` (reference: 148 pt, the large widget).

| Part | Size |
| --- | --- |
| Space above the box for the open lid | 13% of `h` |
| Box height `B` | 87% of `h` |
| Box width | 64% of `B` |
| Top section (recess, collar, closed lid) | 26% of `B` |
| Medallion centre | 45% down `B`; radius 15% of the box width |
| Red double rule | 86% down `B` |
| Corner radius | 3.5% of the box width |

## Colours

The pack keeps its own colours in light and dark mode.

| Use | Hex |
| --- | --- |
| Lid red | `#C0141C` |
| Lid red, deep | `#7E0A10` |
| Lid red, light | `#E2343A` |
| Gold (laurel, ring, lid rule) | `#A6853F` |
| Wordmark ink | `#141212` |
| Carton front | `#E2DED7` → `#FDFCFA` → `#D9D5CD` (side to side) |
| Collar | `#F7F6F2` → `#DCD8D0` (top to bottom) |
| Filter cork | `#BA7230`, shade `#7A3D17`, light `#D69A4E`, cap `#E3B878` |
| Foil | `#6E706B` → `#C9C9C3` |

## Parts

- **Front:** carton-white with a soft side-to-side shade.
- **Medallion:** red disc with a gold ring, ten gold laurel leaves and a serif bold "1".
- **Wordmark:** "Last One" in a bold serif, on one line under the medallion.
- **Rule:** a red double rule near the bottom.
- **Closed lid:** a red flap over the top 26% of the box, with a gold double rule just below its middle.
- **Inside:** grey back wall, crumpled foil, white collar with a cut-out.
- **Filter tips:** one cork tip per logged entry, at most 8, centred. Halves stand lower.
- **Open lid:** the grey cardboard underside stands above the box, narrower at the top, with the red front as a thin edge.

## Motion

![Lid motion, closed to open](../screenshots/lid-motion.png)

The hinge is at the back of the box top. On each add the red front lifts up and back, getting shorter and narrower as it tips away, while the underside rises above the box. The new tip drops in, and about 4 seconds later the lid shuts the same way back. The motion takes about 0.45 s on a "snappy" curve. The lid button keeps the lid open.

## Rules

- Keep it original: no real tobacco brand's chevron, crest, name or lettering.
- Change sizes in one place (`REF_W`, `REF_H` and the percentages above) so every widget size stays the same design.
