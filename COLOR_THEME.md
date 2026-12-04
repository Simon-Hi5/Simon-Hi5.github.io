# Color Theme

The website uses the custom Minimal Mistakes skin `navy_gold`. The palette matches the bio photo, LinkedIn banner, and GitHub profile README.

| Color | Hex | Role | Used for |
| --- | --- | --- | --- |
| Navy | `#1B2A38` | Background | Page background; darker shades for the footer, code blocks, and forms |
| Greige | `#C2BDB8` | Main | Body text; muted text and borders are mixed from it |
| White | `#FFFFFF` | Accent | Headings, site title, masthead links, and link hover state |
| Warm gold | `#E6B86A` | Highlight | Links, icons, buttons, focus outlines, and other highlights |

## Files

- Skin definition: [`_sass/minimal-mistakes/skins/_navy_gold.scss`](_sass/minimal-mistakes/skins/_navy_gold.scss)
- Skin selection: `minimal_mistakes_skin: "navy_gold"` in [`_config.yml`](_config.yml)
- Banner image: [`assets/images/banner.png`](assets/images/banner.png), used for social media link previews
- Favicon: [`assets/favicon/favicon.svg`](assets/favicon/favicon.svg), a white "SH" monogram on navy with a small greige-to-gold log line; the PNG and ICO files in the same folder are exports of it

To adjust the theme, change the color variables at the top of the skin file. Restart `bundle exec jekyll serve` after editing `_config.yml`.
