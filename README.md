# revenge-mvlice

fluffyloopy's themes for [Revenge](https://github.com/revenge-mod) on Discord Android.

Built and tested against **Discord 356.11 (Stable, 356011)**. You need Revenge 1.11.7 or newer for chat backgrounds on Discord 350 and later.

## Themes

### Sakiko & Wakaba — [`themes/sakiko-wakaba.json`](themes/sakiko-wakaba.json)

Colours sampled straight from the two girls in the background art.

| Role | Colour | From |
| --- | --- | --- |
| Headings, channel names, bold | `#E5EEFF` | Sakiko's powder-blue hair |
| Buttons, brand text, mentions, reactions | `#59598D` / `#B0B2E7` | Sakiko's periwinkle shadows |
| Links | `#98B8EE` | Sakiko's powder blue, deepened |
| Body text | `#D9EBE2` | Mutsumi's pale mint-sage hair |
| Toggles, checkboxes, progress, online | `#337159` / `#8FCEB3` | Mutsumi's sage, saturated |
| Idle and "you were mentioned" | `#E5B65C` | Mutsumi's amber eyes |
| Alerts, danger, unread badge | `#EA9FAC` / `#9D314E` | the pink scarves |
| Surfaces | `#222331` → `#191926` → `#11111B` | slate with a periwinkle tint |

How it's built:

- In 356.11, Revenge themes against Discord's `DARK` theme (internally `"darker"`). That theme draws its colours from the raw `NEUTRAL_*`, `BLURPLE_*`, `GREEN_NEW_*`, `RED_NEW_*`, `YELLOW_NEW_*`, `BLUE_NEW_*` and `OPACITY_*` families. Each step of every family is recoloured with the girls' hues at Discord's original lightness, so Discord's own contrast carries through every screen. The older `PLUM_*`, `BRAND_*` and `PRIMARY_*` ramps that a few tokens still use are recoloured the same way.
- 73 semantic colours are set on top of that. Every key is a real 356.11 token.
- Readability: in Revenge, `background.alpha` is how much of the art shows through the chat. At `0.15`, each text colour was checked against the chat background mixed over the brightest 5% of the image. Body text and headings measure ≥ 9:1, and muted text, links, danger, online, idle, mentions and code measure ≥ 4.5:1. White text on buttons, the switch, badges and the connected button also measures ≥ 4.5:1. To show more of the art, raise `alpha`. Past about `0.17`, timestamps drop under 4.5:1.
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
