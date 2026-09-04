# Design System

Surfline's look is driven entirely by a **token-based design system** in a
single module: `theme.py`. No widget hard-codes colors; everything pulls from
the dictionaries.

## Tokens

### `COLORS` - ocean palette

| Token | Hex | Use |
| :--- | :--- | :--- |
| `bg_light` | `#0F1E2E` | Main backgrounds |
| `bg_mid` | `#152A3E` | Cards / panels |
| `bg_dark` | `#0A1628` | Deep backgrounds |
| `teal` | `#0E7C94` | Primary accent |
| `teal_light` | `#17A5BC` | Hover / highlights |
| `teal_dim` | `#0A5F72` | Subtle accent |
| `ice` | `#90C8D8` | Light text / borders |
| `ice_light` | `#B8E0EC` | Bright highlight |
| `coral` | `#FF6F61` | Warm accent (brand) |
| `text` | `#C8DAE4` | Body text |
| `text_dark` | `#E8F0F4` | Bright text |
| `text_muted` | `#6882A0` | Secondary text |
| `border` | `#1E3A52` | Borders |
| `hover` | `#1A3048` | Hover state |
| `pressed` | `#0D1A2A` | Pressed state |

### `FONTS`

| Token | Value |
| :--- | :--- |
| `ui` | `Segoe UI` |
| `mono` | `JetBrains Mono` |
| `size_xs` ... `size_title` | 10 ... 24 px |

### `RADIUS_*`

- `RADIUS_SM` = `8px`
- `RADIUS_MD` = `12px`
- `RADIUS_LG` = `16px`

## Conventions

- **Import tokens** from `theme`:

  ```python
  from theme import COLORS, FONTS, RADIUS_SM
  ```

- **Use f-string stylesheets** that reference tokens dynamically:

  ```python
  widget.setStyleSheet(f"""
      QLabel {{
          color: {COLORS['ice']};
          font-size: {FONTS['size_md']}px;
      }}
  """)
  ```

- **Duplicate braces** (`{{` / `}}`) inside Qt stylesheet f-strings so Python
  does not mistake them for format placeholders.
- **Reskin by editing `theme.py`** - change a token and the whole UI follows.

## Rationale

The palette is derived from the deep ocean / teal tones of the Nautilus
wallpaper, with coral as the single warm accent for brand and calls-to-action.
Keeping all colors in one dictionary makes the theme easy to customize.