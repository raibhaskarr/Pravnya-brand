# Pravnya Brand Asset Inventory

Date: 2026-07-01  
Status: Phase 1 extraction  
Source: `PranTrackingSystem/frontend/src/assets/brands/pravnya/`

## Logos

| Filename | Type | Source | Current usage | Future usage | Approval status |
| --- | --- | --- | --- | --- | --- |
| `logos/logo-light.svg` | Logo mark SVG | `PranTrackingSystem/frontend/src/assets/brands/pravnya/logos/logo-light.svg` | Frontend `brandAssets.ts`, login/onboarding via `PravnyaLogo` | Primary app logo variant; possible website/favicon source after optimization | Provisional canonical; needs designer approval |
| `logos/logo-soft.svg` | Logo mark SVG | `PranTrackingSystem/frontend/src/assets/brands/pravnya/logos/logo-soft.svg` | Frontend `brandAssets.ts` theme-aware logo variant | Dark-background or alternate brand contexts | Provisional canonical; needs designer approval |
| `logos/logo-dark.svg` | Logo mark SVG | `PranTrackingSystem/frontend/src/assets/brands/pravnya/logos/logo-dark.svg` | Frontend `brandAssets.ts` theme-aware logo variant | Light-background or alternate brand contexts | Provisional canonical; needs designer approval |

## App Icons

| Filename | Type | Source | Current usage | Future usage | Approval status |
| --- | --- | --- | --- | --- | --- |
| `app-icons/primary/152-2.png` | App icon PNG | Frontend primary icon set | Frontend manifest source | iOS/App Store derived size | Provisional canonical; needs designer approval |
| `app-icons/primary/180-2.png` | App icon PNG | Frontend primary icon set | Byte-identical source for frontend `apple-touch-icon.png` | Apple touch icon and generated frontend runtime copy | Provisional canonical; needs designer approval |
| `app-icons/primary/192-2.png` | App icon PNG | Frontend primary icon set | Byte-identical source for frontend PWA `icon-primary-192.png` | PWA, Android, website favicon generation | Provisional canonical; needs designer approval |
| `app-icons/primary/512-2.png` | App icon PNG | Frontend primary icon set | Byte-identical source for frontend PWA `icon-primary-512.png` | PWA, Android, store listing source | Provisional canonical; needs designer approval |
| `app-icons/primary/1024-2.png` | App icon PNG | Frontend primary icon set | Frontend brand manifest | App Store / Play Store master export | Provisional canonical; needs designer approval |
| `app-icons/soft/152-1.png` | App icon PNG | Frontend soft icon set | Frontend brand manifest | Alternate icon variant | Provisional canonical; needs designer approval |
| `app-icons/soft/180-1.png` | App icon PNG | Frontend soft icon set | Frontend brand manifest | Alternate Apple touch icon | Provisional canonical; needs designer approval |
| `app-icons/soft/192-1.png` | App icon PNG | Frontend soft icon set | Frontend brand manifest | Alternate PWA icon | Provisional canonical; needs designer approval |
| `app-icons/soft/512-1.png` | App icon PNG | Frontend soft icon set | Frontend brand manifest | Alternate store/PWA icon | Provisional canonical; needs designer approval |
| `app-icons/soft/1024-1.png` | App icon PNG | Frontend soft icon set | Frontend brand manifest | Alternate store master export | Provisional canonical; needs designer approval |
| `app-icons/dark/152-3.png` | App icon PNG | Frontend dark icon set | Frontend brand manifest | Dark-theme alternate icon | Provisional canonical; needs designer approval |
| `app-icons/dark/180-3.png` | App icon PNG | Frontend dark icon set | Frontend brand manifest | Dark-theme Apple touch icon | Provisional canonical; needs designer approval |
| `app-icons/dark/192-3.png` | App icon PNG | Frontend dark icon set | Frontend brand manifest | Dark-theme PWA icon | Provisional canonical; needs designer approval |
| `app-icons/dark/512-3.png` | App icon PNG | Frontend dark icon set | Frontend brand manifest | Dark-theme store/PWA icon | Provisional canonical; needs designer approval |
| `app-icons/dark/1024-3.png` | App icon PNG | Frontend dark icon set | Frontend brand manifest | Dark-theme store master export | Provisional canonical; needs designer approval |

## Splash

| Filename | Type | Source | Current usage | Future usage | Approval status |
| --- | --- | --- | --- | --- | --- |
| `splash/splash-light.png` | Splash screen PNG | `PranTrackingSystem/frontend/src/assets/brands/pravnya/splash/splash-light.png` | Frontend `SplashScreen` via `PravnyaSplashLogo` | Light-mode app splash, launch collateral | Provisional canonical; needs designer approval |
| `splash/splash-dark.png` | Splash screen PNG | `PranTrackingSystem/frontend/src/assets/brands/pravnya/splash/splash-dark.png` | Frontend `SplashScreen` via `PravnyaSplashLogo` | Dark-mode app splash, launch collateral | Provisional canonical; needs designer approval |

## Design Tokens

| Filename | Type | Source | Current usage | Future usage | Approval status |
| --- | --- | --- | --- | --- | --- |
| `design-tokens/colors.json` | Color tokens | `PranTrackingSystem/frontend/src/styles/tokens.ts` | Frontend product UI colors | Shared product/marketing token source after reconciliation | Provisional canonical |
| `design-tokens/typography.json` | Typography tokens | `PranTrackingSystem/frontend/src/styles/tokens.ts` plus marketing typography direction | Frontend and website font stacks | Shared typography reference | Provisional canonical |
| `design-tokens/spacing.json` | Spacing tokens | `PranTrackingSystem/frontend/src/styles/tokens.ts` | Frontend layout rhythm | Shared spacing reference | Provisional canonical |
| `design-tokens/radius.json` | Radius tokens | `PranTrackingSystem/frontend/src/styles/tokens.ts` | Frontend card/control radius | Shared radius reference | Provisional canonical |
| `design-tokens/shadows.json` | Shadow/elevation tokens | `PranTrackingSystem/frontend/src/styles/tokens.ts` | Frontend elevation styles | Shared elevation reference | Provisional canonical |
| `design-tokens/motion.json` | Animation timing tokens | `PranTrackingSystem/frontend/src/styles/tokens.ts` | Frontend motion timing | Shared motion reference | Provisional canonical |
| `design-tokens/icons.json` | Icon sizing/library tokens | `PranTrackingSystem/frontend/src/styles/tokens.ts` and package usage | Frontend Lucide sizing | Shared iconography reference | Provisional canonical |

## Empty Categories

These folders were created intentionally but have no approved canonical assets yet:

- `wordmarks/`
- `favicons/`
- `illustrations/`
- `onboarding/`
- `social/`
- `website/`
- `screenshots/`
- `fonts/`

Do not fill these folders with placeholders. Add only approved canonical assets.

## Duplicate Assets Found But Not Migrated

| Source path | Reason not migrated | Recommendation |
| --- | --- | --- |
| `PranTrackingSystem/frontend/src/assets/brands/pravnya/raw/Icon/*` | Byte-identical duplicates of organized icon files | Archive separately only if original raw exports are required |
| `PranTrackingSystem/frontend/src/assets/brands/pravnya/raw/Logo/P1.svg` | Duplicate of organized logo variant | Keep out of canonical runtime folders |
| `PranTrackingSystem/frontend/src/assets/brands/pravnya/raw/Logo/P2.svg` | Duplicate of organized logo variant | Keep out of canonical runtime folders |
| `PranTrackingSystem/frontend/src/assets/brands/pravnya/raw/Logo/P3.svg` | Duplicate of organized logo variant | Keep out of canonical runtime folders |
| `PranTrackingSystem/frontend/src/assets/brands/pravnya/raw/Splash/*` | Raw splash duplicates or source exports | Archive only after source verification |
| `PranTrackingSystem/frontend/public/pwa/icons/*` | Runtime duplicates generated from primary app icons | Keep in frontend as runtime copies |
| `pravnya-marketing/website/public/assets/brand/pravnya-wordmark.svg` | Generated website placeholder wordmark, not approved canonical | Keep in marketing until final wordmark approval |
| `pravnya-marketing/website/public/assets/brand/pravnya-logo-mark.svg` | Generated website placeholder logo mark, different from frontend canonical mark | Keep in marketing until brand decision |
| `pravnya-marketing/website/public/assets/badges/*` | Placeholder store badges | Replace with official badges later |
