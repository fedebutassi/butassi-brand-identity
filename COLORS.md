# Color Palette — Butassi Hnos.

## Primary Colors

The palette is inspired by the Argentine countryside: deep greens representing crops and fields, and golden yellow representing wheat and harvest.

### Primary Green (Campo)
- **HEX**: `#1C6617`
- **HSL**: `100 55% 25%`
- **Usage**: Main brand color. Used in navigation, buttons, headings, hero overlays, links, and primary CTAs.
- **Represents**: The Argentine fields, growth, reliability

### Secondary Green (Cultivo)
- **HEX**: `#376B35`
- **HSL**: `95 45% 38%`
- **Usage**: Secondary actions, gradient endpoints, subtle backgrounds, card accents
- **Represents**: Agriculture, crops, nature

### Accent Gold (Cosecha)
- **HEX**: `#F0C031`
- **HSL**: `45 90% 58%`
- **Usage**: Accent highlights, decorative lines under headings, attention-grabbing elements, call-to-action emphasis
- **Represents**: Wheat, harvest, prosperity, warmth

## Text Colors

| Name | HEX | HSL | Usage |
|---|---|---|---|
| Foreground (dark green) | `#173617` | `120 40% 15%` | Primary body text |
| Primary Foreground | `#FFFFFF` | `0 0% 100%` | Text on primary/secondary backgrounds |
| Muted Foreground | `#687068` | `120 10% 45%` | Secondary/descriptive text, captions |
| Accent Foreground | `#173617` | `120 40% 15%` | Text on accent (gold) backgrounds |

## Background Colors

| Name | HEX | HSL | Usage |
|---|---|---|---|
| Background | `#FFFFFF` | `0 0% 100%` | Main page background |
| Card | `#FFFFFF` | `0 0% 100%` | Card surfaces |
| Muted | `#F5F5F4` | `60 5% 96%` | Subtle background sections |
| Popover | `#FFFFFF` | `0 0% 100%` | Dropdown/dialog backgrounds |

## Border & Input Colors

| Name | HEX | HSL | Usage |
|---|---|---|---|
| Border | `#D9E0D9` | `120 15% 88%` | Card borders, dividers |
| Input | `#D9E0D9` | `120 15% 88%` | Form input borders |
| Ring | `#1C6617` | `100 55% 25%` | Focus rings (matches primary) |

## Utility Colors

| Name | HEX | Usage |
|---|---|---|
| Destructive | `#EF4444` | Error states, delete actions |
| WhatsApp Green | `#25D366` | WhatsApp floating button |
| WhatsApp Hover | `#1DA851` | WhatsApp button hover state |

## Gradients

### Hero Gradient
```css
linear-gradient(135deg, #1C6617, #376B35)
```
Primary to secondary green — used as hero section overlay.

### Accent Gradient
```css
linear-gradient(135deg, #F0C031, hsl(40 85% 65%))
```
Golden tones — used for accent decorative elements.

### Section Gradients (subtle)
```css
/* Radar section background */
background: linear-gradient(to bottom, rgba(28,102,23,0.05), rgba(240,192,49,0.05), #FFFFFF);
```

## Dark Mode Colors

| Token | HEX | HSL |
|---|---|---|
| Background | `#0E1A0E` | `120 30% 8%` |
| Foreground | `#FAFAFA` | `0 0% 98%` |
| Card | `#172617` | `120 25% 12%` |
| Primary | `#376B35` | `95 45% 38%` |
| Secondary | `#26592B` | `100 40% 25%` |
| Accent | `#F0C031` | `45 90% 58%` (unchanged) |
| Muted | `#253725` | `120 20% 18%` |
| Muted Foreground | `#9CA89C` | `120 10% 65%` |
| Border | `#253725` | `120 20% 18%` |
| Ring | `#376B35` | `95 45% 38%` |

## Color Usage Rules

1. **Primary green** is the dominant color — use it for all main interactive elements
2. **Accent gold** is used sparingly for emphasis — decorative lines, badges, highlights
3. **Text is never pure black** — always use the dark green (`#173617`) for text to maintain brand warmth
4. **Borders are tinted green** — even neutral elements carry a subtle green undertone
5. **White space is generous** — backgrounds are clean white with colored elements creating contrast
6. **Gradients flow from primary to secondary** green, never the reverse
