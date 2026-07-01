# Pravnya Brand

Shared brand source for Pravnya assets, design tokens, and usage guidance.

This repository is the canonical home for approved Pravnya brand assets extracted from the current frontend source:

```text
PranTrackingSystem/frontend/src/assets/brands/pravnya/
PranTrackingSystem/frontend/src/brand/brandAssets.ts
PranTrackingSystem/frontend/src/styles/tokens.ts
```

No frontend imports have been changed yet. The frontend remains stable and continues to use its existing local assets until a planned migration is approved.

## Repository Structure

```text
logos/          Approved logo mark variants.
wordmarks/      Approved wordmarks. Empty until final wordmark approval.
app-icons/      Approved app icon exports by variant and size.
favicons/       Generated favicon assets. Empty until generated from approved marks.
illustrations/  Approved reusable illustration assets.
onboarding/     Approved onboarding illustration assets.
splash/         Approved splash screen assets.
social/         Approved social profile and sharing assets.
website/        Approved website-specific brand assets.
screenshots/    Approved product screenshots for brand/marketing use.
fonts/          Font files or licensing notes when approved.
design-tokens/  Machine-readable color, type, spacing, radius, shadow, motion, and icon tokens.
```

## How The Website Should Consume Assets

The marketing website should copy approved assets from this repository into:

```text
pravnya-marketing/website/public/assets/
```

Generated website artifacts such as OpenGraph images, favicons, campaign images, and store badges should remain in `pravnya-marketing` unless they are approved as reusable brand masters.

Do not consume placeholder assets from the website as canonical brand assets.

## How The Frontend Should Consume Assets

The product frontend currently uses local assets and a local manifest:

```text
PranTrackingSystem/frontend/src/brand/brandAssets.ts
```

For now, keep those imports unchanged. In a future migration, the frontend should either:

- copy versioned assets from `pravnya-brand` during release preparation, or
- consume a generated package derived from `pravnya-brand`.

Runtime copies such as PWA icons should remain inside the frontend because they are build/runtime artifacts.

## How Marketing Should Consume Assets

Marketing should use:

- `logos/` for official logo marks.
- `app-icons/` for app icon and store listing usage.
- `splash/` for app launch and onboarding collateral.
- `design-tokens/` for palette, typography, spacing, radius, shadow, and motion references.
- `website/`, `social/`, and `illustrations/` only after assets have been approved and moved here.

Marketing should not use raw frontend exports, placeholder website badges, generated temporary wordmarks, or unapproved screenshots.

## Versioning Strategy

Use semantic versioning for brand releases:

- `v0.x` for provisional internal brand assets.
- `v1.0` for the first approved public brand system.
- Patch versions for non-breaking exports or metadata corrections.
- Minor versions for new approved variants.
- Major versions for logo, palette, typography, or core identity changes.

Every release should include:

- asset inventory update,
- approval owner,
- source path,
- generated artifact notes,
- migration instructions for frontend, website, and marketing.

## Current Status

This is a Phase 1 extraction. Assets are treated as provisional canonical because they are already structured and used by the product frontend, but they still need designer review before external brand publication.
