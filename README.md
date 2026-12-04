# Shikon

An Omarchy theme after Japanese lacquerware, in shikon purple and silver leaf.

Shikon (紫紺) is a deep blue-violet: the colour of the highest judo belt and
formal men's wear. This theme is [Urushi](https://github.com/itscallssh/omarchy-urushi-theme)
re-cut in that colour: black-violet lacquer for the background, moon-white
text, shikon violet for the highlights, and silver leaf (*ginpun*) where Urushi
had gold. The four backgrounds and their animated intros and loops are Urushi's
original artwork, regraded from vermilion and gold to violet and silver.

![Shikon on the desktop](preview.png)

![Tsuki](backgrounds/1-tsuki.jpg)

| Nagashi | Yama | Nami |
| --- | --- | --- |
| ![Nagashi](backgrounds/2-nagashi.jpg) | ![Yama](backgrounds/3-yama.jpg) | ![Nami](backgrounds/4-nami.jpg) |

## What you get

- **Palette**: violet-black lacquer (`#0d0a12`), moon-white text (`#e8e3f0`),
  a shikon violet accent (`#8b5cf6`) and a cool, readable terminal palette:
  rose, cold champagne, terracotta, sage, steel teal, periwinkle and violet.
  Every colour reads at 4.4:1 or better on the background, body text at 15.6:1.
- **Silver leaf border**: the focused window's border runs from silver leaf to
  shikon violet and back.
- **Shell**: menus, the launcher and the lock screen are lacquer cards framed
  in silver leaf and violet.
- **Backgrounds**: four, all 3840x2160, each with a 4K intro and a seamless
  12-second loop:
  1. **Tsuki** (moon): a silver moon over a violet lacquer sea, with violet
     haze drifting across it.
  2. **Nagashi**: *suminagashi*, silver and violet ink rings floated on black
     lacquer.
  3. **Yama** (mountains): ranges fading into violet mist at dusk, each ridge
     lit with a silver rim.
  4. **Nami** (waves): maki-e waves outlined in silver under a pale violet sun.

## Install

```bash
git clone --depth 1 https://github.com/natedekaka/shikon ~/.config/omarchy/themes/shikon
rm -rf ~/.config/omarchy/themes/shikon/.git
omarchy theme set shikon
```

## Notes

- Intros play when you log in, switch to Shikon, or pick one of its
  backgrounds. `omarchy theme bg intro toggle` turns them off on their own.
- Appearance > Animations turns the intros and loops off.
- Omarchy pauses the background loops on battery by itself.

## Credit and license

Shikon is a derivative of **Urushi** by Saman Shirdel
(https://github.com/itscallssh/omarchy-urushi-theme), used under the MIT
License. The background art and animations are Urushi's, recoloured; the
palette, shell colours and border are new.

- Original artwork and animations: Saman Shirdel
- Shikon changes: shikon violet/silver palette, shell colours, Hyprland
  border, recoloured backgrounds, README and preview
- Not endorsed by the original author

Licensed under the MIT License. See [LICENSE](LICENSE) and
[NOTICE](NOTICE) for the full attribution.
