# Typography — Butassi Hnos.

## Font Families

### Body & UI Text
The website uses the **system font stack** (Tailwind CSS default), ensuring fast loading and native feel:

```css
font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont,
  "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif;
```

This means:
- **Apple devices**: San Francisco
- **Windows**: Segoe UI
- **Android**: Roboto
- **Fallback**: Helvetica Neue, Arial

### Logo Typography
The logo uses two distinct typefaces:
- **"Butassi"**: Elegant **script/cursive** font in dark green — conveys tradition, heritage, and elegance
- **"HERMANOS"**: **Bold sans-serif, all uppercase** in dark green — conveys strength, solidity, and professionalism

The contrast between the flowing script and the bold sans-serif creates a balance between tradition and modernity.

## Font Weights

| Weight | Tailwind Class | Value | Usage |
|---|---|---|---|
| Bold | `font-bold` | 700 | H1, H2, H3 headings, company name, card titles |
| Semibold | `font-semibold` | 600 | Subtitles, labels, CTA buttons, contact info, footer links |
| Medium | `font-medium` | 500 | Navigation links, buttons, emphasized text |
| Regular | (default) | 400 | Body text, paragraphs, descriptions |

## Text Size Hierarchy

### Headings
| Level | Desktop | Mobile | Weight | Usage |
|---|---|---|---|---|
| H1 (Hero) | `text-5xl` (3rem) | `text-3xl` (1.875rem) | Bold | Main hero heading |
| H2 (Section) | `text-4xl` (2.25rem) | `text-3xl` (1.875rem) | Bold | Section titles ("Nuestra Empresa") |
| H3 (Card) | `text-xl` (1.25rem) | `text-xl` | Bold/Semibold | Card titles, feature names |

### Body Text
| Style | Size | Weight | Color | Usage |
|---|---|---|---|---|
| Lead paragraph | `text-xl` (1.25rem) | Regular | Muted foreground | Section introductions |
| Body | `text-base` (1rem) | Regular | Foreground | Standard paragraphs |
| Small/Caption | `text-sm` (0.875rem) | Regular/Medium | Muted foreground | Captions, meta info |
| Extra small | `text-xs` (0.75rem) | Medium | Muted foreground | Labels, badges |

## Text Styling Patterns

### Section Headers
```
[H2: Bold, centered, dark green foreground]
[Decorative gold line: w-24 h-1, centered, accent color]
[Subtitle: text-xl, muted foreground, centered, max-w-2xl]
```

### Card Pattern
```
[Icon in rounded-lg primary/10 background]
[H3: Bold, foreground]
[Description: text-sm or text-base, muted-foreground]
```

### CTA Buttons
- Primary: Bold/Semibold, white text on primary green background
- Secondary: Medium, primary green text on transparent/outline

## Text Color Rules

1. **Headings**: Always use `foreground` (dark green `#173617`), never pure black
2. **Body text on white**: Use `foreground` for emphasis, `muted-foreground` for descriptions
3. **Text on primary/secondary backgrounds**: Always `#FFFFFF`
4. **Text on accent (gold) background**: Use `accent-foreground` (dark green)
5. **Links**: Primary green with underline on hover
