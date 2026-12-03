# revenge-mvlice

fluffyloopy's themes for [Revenge](https://github.com/revenge-mod) on Discord Android.

Built and tested against **Discord 356.11 (Stable, 356011)**. You need Revenge 1.11.7 or newer for chat backgrounds on Discord 350 and later.

## Themes

### Sakiko & Wakaba — [`themes/sakiko-wakaba.json`](themes/sakiko-wakaba.json)

Colours sampled straight from the two girls in the background art.

| Role | Colour | From |
| --- | --- | --- |
| Headings, header icons, focused tab | `#E0EBFF` | Sakiko's powder-blue hair |
| Buttons, brand text, mentions, selected channel, header line | `#59598D` / `#B0B2E7` | Sakiko's periwinkle shadows |
| Links | `#98B8EE` | Sakiko's powder blue, deepened |
| Body text | `#C6EFDD` | Mutsumi's pale mint-sage hair |
| Channel names, tab labels, chat input icons and border | `#95BDAC` | Mutsumi's sage |
| Toggles, checkboxes, progress, online | `#337159` / `#8FCEB3` | Mutsumi's sage, saturated |
| Idle and "you were mentioned" | `#E5B65C` | Mutsumi's amber eyes |
| Alerts, danger, unread badge | `#EA9FAC` / `#9D314E` | the pink scarves |
| Surfaces | `#21213D` → `#171732` → `#100F25` | deep periwinkle indigo |

How it's built:

- In 356.11, Revenge themes against Discord's `DARK` theme (internally `"darker"`). That theme draws its colours from the raw `NEUTRAL_*`, `BLURPLE_*`, `GREEN_NEW_*`, `RED_NEW_*`, `YELLOW_NEW_*`, `BLUE_NEW_*` and `OPACITY_*` families. Each step of every family is recoloured with the girls' hues at Discord's original lightness, so Discord's own contrast carries through every screen. The older `PLUM_*`, `BRAND_*` and `PRIMARY_*` ramps that a few tokens still use are recoloured the same way.
- 105 semantic colours are set on top of that. Every key is a real 356.11 token.
- The background is baked, not the raw art. It's multiplied toward periwinkle, its highlights are compressed, and its top 18% and bottom 26% fade into the chat colour, so the art melts into the header and the input bar.
- Readability: in Revenge, `background.alpha` is how much of the art shows through the chat. At `0.3`, each text colour was checked against the chat background mixed over the brightest 5% of the baked art. Body text and headings measure ≥ 8:1. Muted text, links, channel names, danger, online, idle, mentions and code measure ≥ 4.5:1. White text on buttons, the switch, badges and the connected button also measures ≥ 4.5:1. `0.3` is the highest step where every check still passes.
- `plus.mentionLineColor` paints the mention gutter amber when the [Themes+](https://github.com/nexpid/RevengePlugins/tree/main/src/plugins/themes-plus) plugin is installed. Themes+ is currently flagged as partly broken, so this is optional.

## Install

In Revenge: **Settings → Themes → +**, then paste:

```
https://raw.githubusercontent.com/fluffyloopy/revenge-mvlice/main/themes/sakiko-wakaba.json
```

## Layout

```
themes/
  sakiko-wakaba.json
  backgrounds/
    sakiko-wakaba.jpg
```

## Credits

- Theme structure started from [PurpDark V3](https://github.com/vorlie/VendettaThemes/tree/main/Purpdark/PurpDark_BG) by vorlie.
- Background art: @nekobako_1225.
