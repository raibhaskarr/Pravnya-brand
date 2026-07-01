# Pravnya Brand Guidelines

Status: Draft  
Source: Extracted from current Pravnya frontend assets and design tokens.

## Brand Direction

Pravnya should feel calm, warm, trustworthy, intelligent, and parent-first. The visual system should reduce anxiety and support clarity.

Avoid visual language that feels clinical, generic SaaS, attention-seeking, or fear-driven.

## Logo Usage

Use approved assets from `logos/`.

Current variants:

- `logo-light.svg`
- `logo-soft.svg`
- `logo-dark.svg`

Use the variant that provides the best contrast for the background. Do not recolor the SVG manually in product or marketing code. Request a new approved variant if a new background treatment is needed.

## Minimum Size

- App icon / standalone logo mark: minimum 32px on digital screens.
- Header or navigation usage: minimum 40px visual height where possible.
- Splash or presentation usage: minimum 96px visual height.

If the mark becomes visually unclear, use a larger size or a simpler approved variant.

## Clear Space

Maintain clear space around the logo equal to at least 25% of the logo mark width.

Do not place text, icons, borders, or dense imagery inside the clear-space area.

## Color Palette

Primary product brand colors:

| Token | Value | Usage |
| --- | --- | --- |
| Brand | `#2E7D5B` | Primary actions, product identity, positive progress |
| Brand Dark | `#1C5A3D` | High-contrast text, dark accents |
| Brand Light | `#C6E4D0` | Soft backgrounds and supportive surfaces |
| Accent | `#F39C4A` | Warm highlights and parent-origin signals |
| Surface | `#FFFFFF` | Cards and raised surfaces |
| Background | `#F8FAF8` | Product background |
| Text | `#1A3328` | Primary product text |

Supporting semantic colors:

- Parent: warm orange
- Centre / therapy team: blue
- Pravnya AI: lavender
- Positive progress: green
- Needs attention: red
- Celebration: soft pink

Use semantic colors consistently. Do not use red for ordinary warnings or urgency unless the content genuinely requires attention.

## Typography

Product UI typography:

```text
Manrope, Plus Jakarta Sans, Segoe UI, sans-serif
```

Marketing website typography:

```text
Headings: Fraunces, Georgia, Times New Roman, serif
Body/UI: Plus Jakarta Sans, Inter, ui-sans-serif, system-ui, sans-serif
Technical labels: JetBrains Mono, SFMono-Regular, Consolas, monospace
```

Keep typography calm and readable. Avoid decorative type effects, excessive letter spacing, and compressed layouts.

## Iconography

Product frontend:

- Use `lucide-react`.
- Prefer simple outline icons with the shared icon sizing tokens.
- Avoid filled, novelty, or decorative icon styles in core workflows.

Marketing website:

- Use Phosphor Icons as the primary icon set.
- Use Lucide only where needed for existing implementation compatibility.

## Photography

Photography should be warm, candid, and family-centered.

Use:

- Real parent-child moments.
- Natural light.
- Calm home or everyday settings.
- Images that show trust, attention, and care.

Avoid:

- Hospital-like scenes.
- Therapy stock photography.
- Staged clinical imagery.
- Fear-driven or emotionally manipulative scenes.
- Real child data, faces, or private family images without explicit approval.

## Illustrations

Illustrations should be simple, warm, and supportive. They should clarify an idea rather than decorate the page.

Preferred themes:

- Scattered information becoming organized.
- Small progress over time.
- Parent confidence.
- Evidence and memory coming together.

Avoid:

- Cartoonish mascots.
- Overly playful child-tracker visuals.
- Generic AI sparkle motifs.
- Dark, futuristic, or clinical AI imagery.

## Do's

- Use approved logo and app icon files from this repository.
- Preserve logo proportions.
- Use semantic color tokens.
- Keep generous spacing around important brand moments.
- Use screenshots only after Product, Legal, Security, Marketing, and Design approval.
- Generate runtime derivatives from canonical source files.

## Don'ts

- Do not use placeholder website badges as final store assets.
- Do not stretch, recolor, crop, rotate, or add effects to the logo.
- Do not use real child, parent, school, clinic, or professional data in marketing assets.
- Do not create fake product screenshots.
- Do not use unapproved AI-generated photography as final brand imagery.
- Do not treat frontend raw duplicate exports as separate canonical assets.

## Approval

All public brand assets require final approval from:

- Founder / Brand owner
- Product Design
- Marketing
- Legal or Security when the asset includes product screenshots, family imagery, or claims
