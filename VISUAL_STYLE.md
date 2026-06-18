# Visual Style — Butassi Hnos.

## Design Philosophy

Clean, modern, and professional with agricultural warmth. The design balances:
- **Modern web standards** (glassmorphism, gradients, animations) with **rural authenticity**
- **Generous whitespace** for breathing room
- **Green-dominant palette** anchored in the agricultural identity
- **Gold accents** for warmth and harvest symbolism

## Border Radius

| Token | Value | Usage |
|---|---|---|
| Base (`--radius`) | `12px` (0.75rem) | Default radius |
| `--radius-md` | `10px` | Medium elements |
| `--radius-sm` | `8px` | Small elements, inputs |
| `rounded-md` | `6px` | Buttons |
| `rounded-lg` | `8px` | Icon containers, small cards |
| `rounded-xl` | `12px` | Feature cards |
| `rounded-2xl` | `16px` | Large cards, hero logo container |
| `rounded-full` | `9999px` | WhatsApp button, social icons, decorative lines, badges |

**Style**: Rounded and soft — never sharp corners. The design favors curves that feel approachable.

## Shadows

| Name | Value | Usage |
|---|---|---|
| `--shadow-soft` | `0 4px 20px -4px rgba(28,102,23, 0.15)` | Subtle elevation |
| `--shadow-card` | `0 8px 30px -8px rgba(28,102,23, 0.2)` | Card elevation |
| `shadow-md` | Tailwind default | Default button shadow |
| `shadow-lg` | Tailwind default | Cards, elevated elements |
| `shadow-xl` | Tailwind default | Hover state for cards |
| `shadow-2xl` | Tailwind default | Hero logo, WhatsApp button |

**Note**: Custom shadows are **tinted green** (using primary color at low opacity), not neutral gray. This gives shadows a natural, organic feel.

## Animations

### Entrance Animations
| Name | Duration | Effect | Usage |
|---|---|---|---|
| `fade-in` | 0.6s ease-out | Opacity 0→1, translateY 20px→0 | Sections appearing |
| `fade-in-up` | 0.8s ease-out | Opacity 0→1, translateY 30px→0 | Cards with staggered delay (150ms between items) |
| `slide-in-right` | 0.6s ease-out | Opacity 0→1, translateX 30px→0 | Side elements |

### Continuous Animations
| Name | Duration | Effect | Usage |
|---|---|---|---|
| `float` | 3s ease-in-out infinite | translateY 0→-10px→0 | Hero logo floating effect |
| `pulse-soft` | 2s ease-in-out infinite | Opacity 1→0.8→1 | Subtle pulsing |
| `bounce` | Tailwind default | Bounce | Scroll indicator chevron |

### Interaction
- **Hover transitions**: `transition-all duration-300` (300ms) on most elements
- **Hover scale**: `hover:scale-110` on WhatsApp button and social icons
- **Shadow lift**: `shadow-lg → shadow-xl` on card hover
- **Navbar hide/show**: `transition-transform duration-300` with translate-y

### Loading States
- `animate-spin` — Loading spinners
- `animate-pulse` — Skeleton placeholders

## Glassmorphism / Blur Effects

- **Navbar**: Semi-transparent background + `backdrop-blur-sm`
- **Hero logo container**: `bg-background/95 backdrop-blur-sm` — frosted glass effect

## Layout & Spacing

### Container
```css
container mx-auto px-4
/* Max-width: responsive, centered, 16px horizontal padding */
```

### Section Spacing
| Pattern | Value | Usage |
|---|---|---|
| Section vertical padding | `py-20` (80px) or `py-16` (64px) | Between major sections |
| Section header margin | `mb-16` (64px) | Space between section title and content |
| Card grid gap | `gap-8` (32px) | Between cards in a grid |
| Content stacking | `space-y-8` / `space-y-6` / `space-y-4` | Vertical flow within sections |
| Navbar height | `h-20` (80px) | Fixed top navigation |

### Content Width Constraints
| Class | Width | Usage |
|---|---|---|
| `max-w-6xl` | 72rem (1152px) | Full-width sections |
| `max-w-4xl` | 56rem (896px) | Content sections |
| `max-w-3xl` | 48rem (768px) | Text-heavy sections |
| `max-w-2xl` | 42rem (672px) | Centered descriptions |

### Grid Patterns
- **3-column features**: `grid grid-cols-1 md:grid-cols-3 gap-8`
- **2-column about**: `grid grid-cols-1 lg:grid-cols-2 gap-12`
- **Responsive cards**: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`

## Decorative Elements

### Section Title Underline
A short golden line below section headings:
```css
w-24 h-1 bg-accent mx-auto mb-6 rounded-full
/* 96px wide, 4px tall, gold color, centered */
```

### Card Top Bars
Thin gradient lines at the top of cards:
```css
h-1 bg-gradient-to-r from-primary to-secondary  /* Green gradient */
h-1 bg-gradient-to-r from-secondary to-primary  /* Reverse green */
h-1 bg-gradient-to-r from-accent to-accent/60   /* Gold gradient */
```

### Decorative Gradient Lines
```css
h-1 w-12 bg-gradient-to-r from-primary to-accent rounded-full
/* Short gradient lines from green to gold */
```

## Icon Style

- **Library**: Lucide React (stroke-based, consistent line-weight icons)
- **Icon containers**: Rounded background (`rounded-lg`) with `bg-primary/10` (primary at 10% opacity)
- **Icon color**: Primary green (`text-primary`)
- **Common sizes**: `h-6 w-6` (24px), `h-5 w-5` (20px), `h-4 w-4` (16px)

## Button Variants

### Primary (Default)
- Background: Primary green
- Text: White
- Shadow: `shadow-md`, hover `shadow-lg`
- Radius: `rounded-md` (6px)

### Secondary
- Background: Secondary green
- Text: White

### Outline
- Border: Input color
- Background: Transparent
- Text: Foreground

### Ghost
- Background: Transparent
- Hover: Accent at 10% opacity

### WhatsApp CTA
- Background: `#25D366`
- Text: White
- Hover: `#1DA851`
- Shape: `rounded-full` (pill shape)
- Scale: `hover:scale-110`
- Shadow: `shadow-2xl`

## Image Treatment

- **Hero background**: Full-width image with gradient overlay (`from-primary/80 via-primary/70 to-background/95`)
- **Logo**: PNG on transparent background, displayed on white/frosted container
- **Product images**: Not used (text-based product catalog)
- **OG Image**: 1200x630 branded image for social sharing
