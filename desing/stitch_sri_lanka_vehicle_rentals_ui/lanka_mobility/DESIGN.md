---
name: Lanka Mobility
colors:
  surface: '#f9f9ff'
  surface-dim: '#cfdaf2'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d8e3fb'
  on-surface: '#111c2d'
  on-surface-variant: '#3f493f'
  inverse-surface: '#263143'
  inverse-on-surface: '#ecf1ff'
  outline: '#6f7a6e'
  outline-variant: '#becabc'
  surface-tint: '#006d30'
  primary: '#00652c'
  on-primary: '#ffffff'
  primary-container: '#15803d'
  on-primary-container: '#d3ffd5'
  inverse-primary: '#79db8d'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed01b'
  on-secondary-container: '#6f5900'
  tertiary: '#97344a'
  on-tertiary: '#ffffff'
  tertiary-container: '#b64c62'
  on-tertiary-container: '#fff1f1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#95f8a7'
  primary-fixed-dim: '#79db8d'
  on-primary-fixed: '#00210a'
  on-primary-fixed-variant: '#005323'
  secondary-fixed: '#ffe083'
  secondary-fixed-dim: '#eec200'
  on-secondary-fixed: '#231b00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffd9dd'
  tertiary-fixed-dim: '#ffb2bd'
  on-tertiary-fixed: '#400013'
  on-tertiary-fixed-variant: '#81233b'
  background: '#f9f9ff'
  on-background: '#111c2d'
  surface-variant: '#d8e3fb'
typography:
  display-hero:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.03em
  display-hero-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 26px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 14px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-sm: 1rem
  margin: 2rem
  margin-mobile: 1rem
  margin-desktop: 3rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system frames premium Sri Lankan private transit and self-drive exploration through a lens of disciplined minimalism and tropical clarity. Rather than leaning on over-saturated tourist clichés, the aesthetic embodies calm logistical competence, safety, and curated leisure.

The target audience spans international independent travelers, digital nomads, and eco-conscious tourists seeking reliable overland transport—from coastal tuk-tuks to chauffeured hybrid SUVs across the central highlands. 

The aesthetic is built on high-whitespace modernism infused with subtle organic accents: generous structural negative space, pristine white surfaces, whisper-thin slate divisions, and tactile emerald controls. The visual tone evokes the refreshing breeze of a tea estate: unhurried, pristine, effortless, and dependable.

## Colors

The palette relies on absolute optical clarity. Large swaths of `#FFFFFF` anchor the foreground, while `#F8FAFC` handles alternate zoning and canvas depth without introducing muddy undertones. 

- **Primary (`#15803D`)**: Deep Tropical Emerald. Reserved strictly for forward momentum: primary booking buttons, confirmed status ticks, active filter pills, and price anchors.
- **Secondary (`#FACC15`)**: Warm Sunburst Yellow. Used sparingly for curated discovery flags ('Scenic Route Approved', 'Top Rated Host', star ratings, verified driver badges). It must never compete with primary conversion buttons.
- **Neutral Core (`#0F172A` / `#1E293B`)**: Charcoal slate for primary headings, specs, and vehicle classifications to ensure razor-sharp readability under direct sunlight conditions.
- **Supportive Slate (`#64748B`)**: Secondary vehicle specifications (luggage capacity, transmission, mileage allowances) and utility labels.
- **Divider & Border (`#E2E8F0`)**: Hairline definitions to cleanly demarcate cards, spec grids, and tabular itineraries without adding visual weight.

## Typography

The typography uses Plus Jakarta Sans across all levels to maintain a cohesive, clean geometric rhythm. Rounded terminal details provide approachable warmth without sacrificing architectural discipline.

Numerical data—rates per day, fuel efficiency figures, passenger counts, distance estimates—are set with tabular figures where applicable to align cleanly across vehicle comparison matrices. Uppercase treatment is strictly limited to micro-labels (`label-sm`), category pills, and operational tags (e.g., 'A/C INCLUDED', 'AUTOMATIC').

## Layout & Spacing

A 12-column responsive fluid grid anchors all vehicle fleet listings, itineraries, and booking funnels. The maximum layout boundary is constrained to 1280px on desktop screens to preserve scanning efficiency.

- **Breakpoints**:
  - Desktop (`≥ 1024px`): 12 columns, 24px gutters, 48px margins. Sticky sidebar for booking summaries and filter palettes.
  - Tablet (`768px – 1023px`): 8 columns, 16px gutters, 32px margins. Filters collapse into horizontal scroll pills.
  - Mobile (`< 768px`): 4 columns, 16px gutters, 16px margins. Bottom-docked sticky booking bar for date selection and check-out triggers.

Generous vertical separation (`space-xl` and higher) partitions distinct stages of the travel experience (search bar, featured tiers, curated regional recommendations, driver verification) to maintain an airy, luxury-grade feel.

## Elevation & Depth

Visual hierarchy is constructed through structural surface shifts rather than dramatic drops. The system prioritizes physical cleanliness with low-contrast hairpins and ambient diffused shadows.

- **Base Canvas**: Flat `#FFFFFF` canvas with structural sections alternating into `#F8FAFC`.
- **Card Surfaces**: Clean `#FFFFFF` backed by a 1px solid border in `#E2E8F0`. 
- **Subtle Elevation (Interactive Hover & Modals)**: Subtle, sunlit diffusion tinted slightly with charcoal slate: `box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.05), 0 8px 10px -6px rgba(15, 23, 42, 0.02)`.
- **Floating Overlays & Sticky Navbars**: `#FFFFFF` with 90% opacity and a `backdrop-filter: blur(12px)` effect to gracefully blend highland photography and beach views as users scroll.

## Shapes

The interface embraces inviting, soft contemporary curves. Base interactive containers, vehicle image slots, and cards feature a refined 16px border-radius (`rounded-lg` equivalent in this configuration), while full booking modals and hero search modules implement 24px cornering (`rounded-xl`). Small interactive pills, tags, and secondary action chips use fully rounded pill profiles to visually separate operational tags from content cards.

## Components

### Buttons
- **Primary**: Solid `#15803D` background, `#FFFFFF` text, `space-sm` vertical by `space-lg` horizontal padding, fully rounded pill or `rounded-lg`. Hover transitions to `#166534` with zero shadow jump.
- **Secondary / Ghost**: Transparent background, 1px `#E2E8F0` border, `#0F172A` text. Hover fills to `#F8FAFC` and darkens border to `#CBD5E1`.
- **Tertiary / Link**: `#15803D` text with underlined interaction on hover; used inside price breakdowns and cancellation terms.

### Badges & Chips
- **Curated / Rating Badges**: Pale yellow background (`rgba(250, 204, 21, 0.15)`), `#854D0E` text, featuring a solid `#FACC15` star or pin icon.
- **Feature Chips (Luggage, Fuel, Seats)**: Light neutral surface (`#F1F5F9`), `#475569` text, `rounded-sm`, paired with crisp monochrome vector icons.
- **Filter Tabs**: Unselected tabs show `#64748B` text over `#FFFFFF` with `#E2E8F0` border; active tabs switch to `#15803D` background with `#FFFFFF` text.

### Vehicle Cards
- Contained within `#FFFFFF` cards with 1px `#E2E8F0` borders and 16px corner radiuses.
- 16:10 aspect ratio vehicle photography atop clean `#F8FAFC` inset backgrounds.
- High-visibility price cluster: Large numerical total (`#0F172A`), subtext specifying "per day" or "with private chauffeur" (`#64748B`), and clear emerald CTA.

### Form Inputs & Date Selectors
- `#FFFFFF` background with 1px `#E2E8F0` border, transitions to 1.5px `#15803D` outline on focus.
- Floating location labels and dual-calendar date range picker designed for multi-destination routes (e.g., Colombo Airport -> Kandy -> Mirissa).

### Selection Controls (Checkboxes & Radios)
- Custom circular radios and rounded checkboxes with 2px borders. Selected state fills with `#15803D` featuring white check or dot indicator.

### Itinerary & Driver Trust Cards
- Dedicated card styling for verified chauffeur profiles: rounded driver avatar, emerald verification shield, language fluency chips, and verified tourist board registration badges.