# Nomad Presence V1 — Product Requirements

## 1. Product summary

Nomad Presence is a free, open-source, responsive professional website kit for budding freelancers and independent professionals.

It gives a user:

- a polished professional public website
- a private owner-only configuration area
- a downloadable professional profile or résumé
- clickable social and contact links
- appointment-booking integration
- an enquiry form that writes to the owner's Google Sheet
- configurable SEO metadata
- Google Analytics 4 integration
- Google Search Console verification
- customisable colours and fonts
- ownership of source code and deployment

The public experience is professionally branded and must not expose Google Forms or a Google Sheets interface.

## 2. Product objective

Allow a budget-conscious professional to create and operate a credible online presence without:

- paying for a conventional website builder
- installing WordPress
- maintaining plugins
- purchasing a separate CRM
- purchasing file storage
- using Google Forms publicly
- learning web development
- depending on AI services
- operating resource-heavy infrastructure

## 3. Target users

Primary users:

- budding freelancers
- independent consultants
- engineers
- architects
- designers
- developers
- trainers
- speakers
- tutors
- photographers
- virtual assistants
- students beginning a professional career
- professionals transitioning into independent work

Secondary users:

- career coaches deploying sample profile sites
- training organisations demonstrating professional presence
- open-source contributors
- developers who want a lightweight profile-site starter

## 4. Positioning

Nomad Presence is not:

- a social influencer platform
- a blogging CMS
- a full website builder
- an ecommerce platform
- a social network
- a portfolio marketplace
- a CRM dashboard
- a high-traffic media site

Nomad Presence is:

> A lightweight, self-hosted professional presence kit using a polished public frontend and owner-controlled Google services for files, enquiries, calendar, analytics, and search visibility.

## 5. Product principles

1. Open source and portable.
2. Lightweight enough for inexpensive or free hosting under light use.
3. Professional by default.
4. Mobile-first and accessible.
5. Simple enough for nontechnical users with guided documentation.
6. No Google branding on the visitor-facing form or website.
7. No mandatory Google OAuth.
8. Owner remains in control of files and Sheet data.
9. No visitor data monetisation.
10. Footer attribution is voluntary and removable.
11. No political, religious, adult, gambling, deceptive, illegal, or reputationally risky features.
12. No unauthorised scraping or data collection.

## 6. V1 user journey

### 6.1 Deployment

1. User opens the GitHub repository or Railway template.
2. User deploys the application.
3. User provides required environment variables.
4. User receives the deployed URL.
5. User manually enters the private admin route.
6. User logs in.
7. User configures their public profile.
8. User optionally connects Google Sheets through an Apps Script endpoint.
9. User optionally adds Drive file links, a calendar link, GA4, and Search Console verification.
10. User previews and publishes the site.

### 6.2 Public visitor

1. Visitor opens the professional website.
2. Visitor views profile, services, work, credentials, and contact options.
3. Visitor may download a résumé or profile.
4. Visitor may save the professional's vCard.
5. Visitor may open social or booking links.
6. Visitor may submit the branded enquiry form.
7. The enquiry is relayed to the owner's Google Apps Script endpoint.
8. The Apps Script appends the enquiry to the owner's Google Sheet.

### 6.3 Owner administration

1. Owner manually opens `/nomad-admin`.
2. Owner authenticates.
3. Owner edits content and appearance.
4. Owner previews changes.
5. Owner saves changes.
6. Public website reflects the saved configuration.

## 7. Public website requirements

### 7.1 Required sections

- Header/navigation
- Hero/profile section
- Professional summary/About
- Services or capabilities
- Selected work/projects
- Experience highlights
- Credentials/certifications
- Documents/downloads
- Booking or availability call-to-action
- Contact/enquiry form
- Social/contact links
- Footer

### 7.2 Section behaviour

- Sections can be enabled or disabled.
- Sections should render only when relevant data exists.
- V1 may use a fixed section order.
- Reordering is optional for V1 and may be deferred if it complicates implementation.
- Navigation should automatically exclude disabled sections.
- All sections must be responsive.

### 7.3 Profile fields

- Full name
- Professional title
- Short headline
- Short introduction
- Extended professional summary
- Location
- Availability/status
- Profile image URL
- Cover/background image URL
- Logo URL, optional
- Primary call-to-action label and URL
- Secondary call-to-action label and URL

### 7.4 Services/capabilities

Each service supports:

- title
- short description
- optional icon name
- optional URL
- visibility
- display order

### 7.5 Projects/selected work

Each project supports:

- title
- short description
- image URL
- category
- external URL
- optional document URL
- visibility
- display order

### 7.6 Experience and credentials

Support simple repeatable entries for:

- role/title
- organisation
- date range
- short description
- credential name
- issuing organisation
- year
- verification URL

### 7.7 Documents

Each downloadable item supports:

- title
- button label
- public URL
- file type label
- optional description
- visibility
- display order

The application stores only the URL. It does not upload or host the file.

### 7.8 vCard

The public site provides a “Save Contact” action that generates or downloads a `.vcf` file containing configured contact data.

### 7.9 Social and custom links

Support configurable links for:

- LinkedIn
- WhatsApp
- email
- telephone
- Instagram
- Facebook
- X
- YouTube
- GitHub
- Behance
- Dribbble
- Medium
- Substack
- Calendly
- Google Calendar or appointment schedule
- custom URL

Each link supports:

- platform/type
- display label
- URL
- location: header, hero, footer, contact, or multiple
- visibility
- display order

A reasonable V1 limit is 12 visible social/custom links.

### 7.10 Contact form

Public form fields:

- Name, required
- Email, required
- Phone/WhatsApp, optional
- Subject, required
- Enquiry type, optional
- Message, required
- Consent checkbox, configurable and required when enabled
- Hidden honeypot field
- Source page, generated by application
- Timestamp, generated by the Apps Script or relay

The public form must not display Google Forms.

### 7.11 Contact-form success behaviour

- Show a professional success message.
- Do not expose Apps Script internals.
- Do not reveal whether a Sheet exists.
- Provide a generic failure message with retry guidance.
- Do not persist the full enquiry on Railway.

## 8. Private admin requirements

### 8.1 Route

Default private route:

`/nomad-admin`

The route:

- must not be linked from the public page
- must include `noindex`
- may later become configurable
- is not considered a security control by itself

### 8.2 Authentication

- Username/password or email/password authentication
- Password stored only as a secure hash
- Secure session cookie
- Logout function
- Login throttling
- Session expiration
- No universal default password committed to the repository

Initial credentials are provided through deployment environment variables or a secure first-run setup flow.

### 8.3 Admin pages

V1 admin categories:

1. Profile
2. Services
3. Projects
4. Experience and credentials
5. Documents
6. Social and contact links
7. Contact-form connection
8. Booking/calendar
9. Appearance
10. SEO and analytics
11. Footer and attribution
12. Backup/import-export
13. Preview

### 8.4 Appearance configuration

Editable values:

- Primary colour, HEX
- Secondary colour, HEX
- Accent colour, HEX
- Background colour, HEX
- Surface/card colour, HEX
- Heading text colour, HEX
- Body text colour, HEX
- Button colour, HEX
- Heading font
- Body font
- Border radius preset
- Light/dark preference if supported
- Restore Nomad Professional defaults

All colour inputs must be validated.

### 8.5 Font selection

Use a curated list of open-source Google Fonts.

Initial recommended list:

- Inter
- Roboto
- Open Sans
- Lato
- Montserrat
- Poppins
- Source Sans 3
- Merriweather
- Playfair Display
- IBM Plex Sans

The application must not dynamically permit arbitrary unvalidated CSS injection.

### 8.6 Drive-link handling

The admin may enter:

- normal HTTPS image URLs
- Google Drive public share links
- Google Drive document links
- other public document URLs

The system may:

- extract a Google Drive file ID
- provide a generated preview or download URL
- validate URL format
- warn that “Anyone with the link” permission is required
- offer a test link action

The system does not use Google Drive API in V1.

### 8.7 Google Sheets integration

A normal Sheet URL alone is not sufficient for public form submission.

The owner must:

1. Create a Sheet.
2. Add the recommended columns.
3. Add the provided Apps Script.
4. Deploy it as a web app.
5. Paste the Apps Script web-app endpoint into the admin configuration.

Recommended Sheet columns:

- Timestamp
- Name
- Email
- Phone
- Subject
- Enquiry Type
- Message
- Source Page

The application stores only the Apps Script endpoint and optional shared secret configuration.

### 8.8 Calendar integration

V1 supports a configurable booking URL, such as:

- Google Calendar appointment schedule
- Calendly
- Cal.com
- Microsoft Bookings
- another HTTPS scheduling URL

No Calendar API integration is required in V1.

### 8.9 Backup

Owner can:

- export the application configuration as JSON
- import a compatible configuration backup
- validate imported configuration before applying it
- restore Nomad Professional default theme values

No personal enquiry data is included because enquiries remain in Google Sheets.

## 9. SEO requirements

Admin fields:

- Page title
- Meta description
- Canonical URL
- Site name
- Author name
- Open Graph title
- Open Graph description
- Open Graph image URL
- Social card type
- Search indexing enabled/disabled
- Google Search Console verification value
- Structured-data profile type

The application generates:

- `<title>`
- meta description
- canonical tag
- Open Graph metadata
- social card metadata
- `robots.txt`
- `sitemap.xml`
- JSON-LD structured data
- favicon links where configured

Supported structured-data types should include:

- `Person`
- `ProfilePage`
- `ProfessionalService`
- `WebSite`

## 10. Analytics requirements

Optional Google Analytics 4 field:

- Measurement ID in format similar to `G-XXXXXXXXXX`

When empty:

- no GA4 script is included

When valid:

- application adds the standard Google tag
- no custom tracking beyond page views is required in V1

## 11. Footer requirements

Default footer text:

`Powered by Nomad Professional`

Default link:

`https://nomadprofessional.com`

Requirements:

- enabled by default
- editable
- removable through admin
- no hidden tracking
- no dark patterns
- documentation politely requests voluntary retention
- MIT licence governs user modification rights

## 12. Deployment requirements

- Works from GitHub.
- Works as a Railway template.
- Designed to work on other compatible platforms.
- Provides a Dockerfile.
- Provides documented environment variables.
- Uses one application service.
- No separate managed database required.
- No persistent file uploads.
- Supports custom domains where the hosting platform permits.
- Supports Railway serverless sleeping where applicable.

## 13. Resource targets

V1 targets:

- One Railway service
- No external database service
- Active memory preferably below 100 MB
- Docker image preferably below 100 MB
- SQLite/configuration below 20 MB
- Initial page payload below 1 MB excluding externally hosted user images
- No background jobs
- No local file uploads
- No AI inference
- No continuous polling
- Low cold-start time

These are targets, not guaranteed contractual limits.

## 14. Accessibility requirements

Target WCAG 2.1 AA where practical:

- semantic headings
- keyboard navigation
- visible focus states
- sufficient colour contrast
- labels for all form fields
- alt text fields for configurable images
- reduced-motion respect
- screen-reader-friendly navigation
- accessible error messages

## 15. Legal and ethical requirements

- MIT licence
- Privacy-policy placeholder/template
- Optional cookie/analytics notice where legally required
- Consent checkbox capability
- No collection of unnecessary personal data
- No sale of visitor data
- No hidden trackers
- No politics or religion built into default content
- No adult, gambling, deceptive, illegal, or harmful content features
- No unauthorised scraping
- Clear disclaimer that deployers are responsible for local legal compliance

## 16. V1 exclusions

Do not build in V1:

- AI features
- Google OAuth
- Google Drive API
- Google Sheets API credentials
- Google Calendar API
- direct file uploads
- file storage on Railway
- user registration for visitors
- multiple administrators
- CRM dashboard
- email inbox
- newsletter system
- blog or CMS
- ecommerce
- payment processing
- drag-and-drop page builder
- arbitrary custom CSS editor
- plugin system
- multiple themes
- multilingual editor
- social feed ingestion
- job scraping
- heavy analytics dashboard
- Redis
- PostgreSQL
- n8n
- background workers
- queues

## 17. Success criteria for V1

V1 is successful when:

1. A nontechnical user can deploy it using documentation.
2. The user can configure a credible profile without editing code.
3. The site looks professional on mobile and desktop.
4. Enquiries reach the owner's Google Sheet.
5. Drive-hosted links work for normal light usage.
6. Booking links function.
7. SEO metadata and GA4 can be configured.
8. The application remains lightweight.
9. The repository is suitable for public open-source release.
10. A Railway template can deploy a clean instance.
