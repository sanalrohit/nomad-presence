# Nomad Presence V1 — UI Specification

## 1. Design objective

Create a polished, credible professional website suitable for budding freelancers and independent professionals.

The default experience should look complete before customisation. A user should be able to replace the sample content, image URLs, and links without redesigning the site.

The visual language should be:

- professional
- modern
- calm
- accessible
- credible
- mobile-first
- fast-loading
- not influencer-oriented
- not overly decorative
- appropriate across technical, consulting, creative, and professional fields

## 2. Default product theme

The default theme uses Nomad Professional-inspired branding.

Exact brand values may be refined before implementation. Until then, use editable semantic colour tokens rather than hard-coding values throughout the CSS.

Suggested initial tokens:

```css
--color-primary: #1F3A5F;
--color-secondary: #3F6B8F;
--color-accent: #D99A3D;
--color-background: #F7F8FA;
--color-surface: #FFFFFF;
--color-heading: #172033;
--color-body: #4A5568;
--color-border: #DDE3EA;
--color-success: #2F855A;
--color-error: #C53030;
```

These values are provisional and fully editable through admin.

## 3. Typography

Default fonts:

- Heading: Montserrat or Poppins
- Body: Inter or Source Sans 3

The admin allows selection from the approved font list.

Typography requirements:

- clear hierarchy
- readable line height
- responsive sizes
- no excessively thin weights
- no more than two active font families
- avoid loading unused weights
- system-font fallback

Suggested hierarchy:

- H1: 2.4–3.5rem responsive
- H2: 1.75–2.4rem
- H3: 1.2–1.5rem
- Body: 1rem
- Small/meta: 0.875rem

## 4. Layout principles

- Maximum content width approximately 1120–1200 px.
- Generous but controlled whitespace.
- Single-column mobile layout.
- Two-column desktop layouts where useful.
- Cards used selectively.
- No masonry or complex animated layouts in V1.
- Sticky header optional but must not consume excessive mobile space.
- All key actions accessible within one or two taps.

## 5. Public page structure

### 5.1 Header

Contents:

- optional logo or profile mark
- owner name or site name
- navigation to enabled sections
- primary call-to-action
- mobile menu

Behaviour:

- compact
- keyboard accessible
- responsive
- excludes disabled sections
- does not include admin login link

### 5.2 Hero

Contents:

- profile image
- professional name
- title/headline
- short introduction
- location/availability
- primary CTA
- secondary CTA
- selected social links

Desktop:

- two-column layout
- text and image balanced

Mobile:

- single-column
- image placement should not push the headline too far below the fold
- CTA buttons stack or wrap cleanly

### 5.3 About

- section heading
- short professional narrative
- optional highlights or facts
- no wall of text
- paragraphs limited for readability

### 5.4 Services/capabilities

- responsive grid
- 1 column mobile
- 2 columns tablet
- up to 3 columns desktop
- each card contains title and short description
- optional icon
- consistent card heights where practical

### 5.5 Selected work/projects

- project cards with image, category, title, short description
- optional external and document links
- images use consistent aspect ratio
- lazy loading
- fallback treatment when no image is provided

### 5.6 Experience

- clean timeline or stacked list
- role/title prominent
- organisation and date secondary
- short description
- mobile-friendly without horizontal scrolling

### 5.7 Credentials

- compact cards or list
- credential title
- issuer
- year
- optional verification link

### 5.8 Documents

- clear download cards or buttons
- title
- short description
- file-type label
- accessible external-link/download indication

### 5.9 Booking

- focused CTA panel
- short explanation
- booking button
- external link opens safely
- no embedded Google Calendar in V1

### 5.10 Contact

- two-column desktop: contact information + form
- single-column mobile
- clear labels
- required-field markers
- inline validation
- success and error messages
- honeypot invisible to normal users and assistive technology where appropriate

### 5.11 Footer

Default:

- owner name/site name
- selected footer links
- privacy link if enabled
- copyright
- “Powered by Nomad Professional”

Attribution:

- enabled by default
- removable in admin
- optional editable link
- no visual coercion
- no tracking

## 6. Buttons

Button types:

- Primary
- Secondary
- Text/link
- Icon/social
- Download

Requirements:

- minimum accessible touch size
- visible hover, focus, active states
- sufficient contrast
- consistent border radius
- no excessive gradients
- loading state for contact submission
- disabled state

## 7. Social links

- use a small local SVG icon set
- include accessible labels
- do not rely on colour alone
- allow configurable placement
- prevent visual overload
- custom links use generic link icon when no platform icon exists

## 8. Admin UI

The admin is functional, clean, and lightweight rather than highly decorative.

### 8.1 Login page

- product name
- username/email field
- password field
- login button
- generic error
- no public navigation
- no password hints
- no Google sign-in
- no default credentials displayed

### 8.2 Admin layout

Desktop:

- compact sidebar or top navigation
- main form area
- save status
- preview link
- logout

Mobile:

- collapsible navigation
- single-column forms
- sticky save action optional

### 8.3 Admin categories

- Profile
- Sections
- Services
- Projects
- Experience
- Credentials
- Documents
- Social links
- Enquiries
- Booking
- Appearance
- SEO & Analytics
- Footer
- Backup

### 8.4 Form controls

- labelled inputs
- helper text
- validation messages
- character guidance where useful
- safe URL input
- HEX colour input plus visual colour picker
- curated font dropdown
- visibility switches
- add/remove repeated item controls
- ordering controls
- destructive actions require confirmation

### 8.5 Live preview

V1 minimum:

- preview button opens public preview in a new tab or preview mode

Optional:

- split-screen live preview if it can be implemented without significant complexity

Do not delay V1 for a sophisticated visual editor.

## 9. Colour editor

Fields:

- Primary
- Secondary
- Accent
- Background
- Surface
- Heading text
- Body text
- Button

Requirements:

- HEX validation
- colour swatch
- contrast warning where feasible
- restore defaults
- prevent arbitrary CSS injection
- preview changes

## 10. Font editor

- heading font dropdown
- body font dropdown
- only approved fonts
- preview sample
- no arbitrary external stylesheet URLs
- load only selected font families and weights

## 11. Image handling UI

For image fields:

- label
- URL input
- alt-text input
- preview
- test link
- optional Drive-link converter
- warning about public sharing permission
- warning that Drive is intended for light traffic

No upload control in V1.

## 12. SEO UI

Fields grouped into:

### Search

- Page title
- Meta description
- Canonical URL
- Indexing enabled
- Search Console verification

### Social sharing

- Open Graph title
- Open Graph description
- Open Graph image URL
- Social card type

### Structured data

- Profile type
- Professional/business name
- Primary URL

Provide character-count guidance, but do not hard block reasonable values unless technically necessary.

## 13. Analytics UI

- GA4 Measurement ID input
- format validation
- short explanation
- disable by clearing value
- no analytics dashboard

## 14. Responsive breakpoints

Use content-driven breakpoints. Suggested starting points:

- Mobile: under 640 px
- Tablet: 640–959 px
- Desktop: 960 px and above

Avoid device-specific hacks.

## 15. Accessibility

- keyboard-operable navigation
- skip-to-content link
- visible focus indicators
- correct form labels
- ARIA only when native semantics are insufficient
- alt text configurable
- accessible colour contrast
- error summary for admin forms where practical
- success messages announced to screen readers
- reduced-motion preference respected
- no autoplay
- no flashing content

## 16. Motion

- subtle transitions only
- no parallax
- no heavy scroll effects
- no animation required for comprehension
- disable or reduce through `prefers-reduced-motion`

## 17. Empty states

When sections have no content:

- hide public section
- show clear admin empty-state guidance
- offer “Add first service/project/document”
- do not display blank headings

## 18. Sample content

Repository includes generic sample content that:

- demonstrates layout
- contains no real personal data
- contains no political or religious messaging
- does not make fake performance claims
- clearly indicates that users should replace it

## 19. Theme expansion

V1 includes one polished theme.

The CSS architecture should use semantic design tokens so future themes can be implemented without rewriting templates.

Future themes may include:

- Executive
- Technical
- Creative
- Speaker/Trainer
- Architect/Designer

Do not build these in V1 unless separately approved.
