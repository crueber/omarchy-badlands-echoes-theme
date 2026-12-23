# Badlands Echoes for Omarchy

**Badlands Echoes** — seven native 4K (`3840×2160`) animated Omarchy wallpapers (five silent intros and two seamless loops), painted in a bold, highly colorized psychedelic poster-illustration style. Native American homelands and stories in unexpected places, inspired by the palette and energy of *Badlands with Tipi*.

▶ **[Watch all 7 animations live side by side](https://crueber.github.io/omarchy-badlands-echoes-theme/)** (click any scene for a native 4K lightbox — or open [`index.html`](index.html) locally)

![All 7 scenes of Badlands Echoes for Omarchy](screenshots/badlands-echoes.webp)

## Scenes

| Wallpaper | Style & Origin | Animation |
| --- | --- | --- |
| [1. Painted Canyon Weave](backgrounds/1-painted-canyon-weave.webp) | Psychedelic Poster · Nano Banana 3 | [Intro (6s)](backgrounds/intros/1-painted-canyon-weave.mp4) — Dawn ignites the woven canyon strata, sun rays flare, and the silver river brightens while a tiny cliff figure watches |
| [2. Glacier Camas Fire](backgrounds/2-glacier-camas-fire.webp) | Psychedelic Poster · Seedream 5.5 | [Intro (6s)](backgrounds/intros/2-glacier-camas-fire.mp4) — Sunrise spills across the painted peaks, coral-gold light blooms on the wildflowers, and the alpine lake brightens |
| [3. Pyramid Lake Opal](backgrounds/3-pyramid-lake-opal.webp) | Psychedelic Poster · Seedream 5.5 | [Seamless loop (8s)](backgrounds/loops/3-pyramid-lake-opal.mp4) — Turquoise ripples shimmer in pink and violet rings while starlight glints above the sculptural tufa spires |
| [4. Firefly River](backgrounds/4-firefly-river.webp) | Psychedelic Poster · Nano Banana 3 | [Intro (6s)](backgrounds/intros/4-firefly-river.mp4) — Fireflies kindle along the river and waterfall, blooming into drifting green sparks among pink rhododendrons |
| [5. Tatanka Storm](backgrounds/5-tatanka-storm.webp) | Psychedelic Poster · Seedream 5.5 | [Intro (6s)](backgrounds/intros/5-tatanka-storm.mp4) — Lightning flares, golden sun rays break through the storm, and the bison herd catches the first rim light |
| [6. Cliff Alcove After Rain](backgrounds/6-cliff-alcove-after-rain.webp) | Psychedelic Poster · Seedream 5.5 | [Intro (6s)](backgrounds/intros/6-cliff-alcove-after-rain.mp4) — After-rain sun breaks through, the double rainbow blooms, golden cottonwoods glow, and droplets glint from the cliff lip |
| [7. Pictured Rocks Prism](backgrounds/7-pictured-rocks-prism.webp) | Psychedelic Poster · Seedream 5.5 | [Seamless loop (8s)](backgrounds/loops/7-pictured-rocks-prism.mp4) — Sunrise shimmer dances across the turquoise water while beadwork-like glints twinkle in the pastel clouds |

Each animation also has a lightweight `640×360` web preview in [`screenshots/web/`](screenshots/web/).

## Desktop Preview

![Badlands Echoes desktop preview](preview.png)

*A real Omarchy desktop running Badlands Echoes — Pictured Rocks Prism wallpaper, live showcase open in Chromium, and the palette open in Neovim.*

## Use the theme

Install directly with Omarchy:

```sh
omarchy theme install https://github.com/crueber/omarchy-badlands-echoes-theme
omarchy theme set "Badlands Echoes"
```

Or from a local clone:

```sh
git clone https://github.com/crueber/omarchy-badlands-echoes-theme
cd omarchy-badlands-echoes-theme
ln -sT "$PWD" ~/.config/omarchy/themes/badlands-echoes
omarchy theme set "Badlands Echoes"
```

Cycle between the 7 animated scenes anytime with `Super + Ctrl + Space` or `omarchy theme bg next`. If intros are disabled on your system, enable them with `omarchy theme bg intro enable`.

## Palette

The [color palette](colors.toml) pairs an inky violet-black background (`#07050c`, luminance `0.0018`) with warm ivory foreground (`#f4e9db`, **16.92:1 AAA** contrast) and a deep plum selection (`#2a1b3d`, **13.25:1 AAA**). Accents draw from sunset marigold (`#ffb454`, 11.49:1), coral rose (`#ff7d86`, 8.23:1), turquoise (`#63d8d1`, 11.85:1), electric cyan (`#7fb4ff`, 9.53:1), hot orchid (`#e88bdf`, 8.87:1), jewel green (`#7fd6a1`, 11.62:1), gold (`#ffd56e`, 14.47:1), tangerine (`#ff9f5e`, 10.01:1), and warm clay (`#c58d69`, 7.13:1). The 45° marigold-to-orchid active Hyprland border (`rgba(ffb454ff) rgba(e88bdfff) 45deg`) and plum inactive border (`rgba(2a1b3dcc)`) tie the desktop to the artwork.

## Note & License

Original AI-assisted artwork was generated with Nano Banana 3 (Google) and Seedream 5.5 (ByteDance) through OpenRouter, then animated with local 2D 4K renders. The concepts celebrate Native American homelands and visual traditions through generalized, respectful motifs — no copied clan or sacred designs, no ceremonial objects, and no close-up figures. Theme configuration, documentation, artwork, and showcase code are released under the [MIT License](LICENSE).
