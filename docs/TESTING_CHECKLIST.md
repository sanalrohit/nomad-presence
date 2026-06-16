# Nomad Presence V1 — Testing Checklist

## 1. General release gate

Before any public release:

- [ ] `gofmt` completed
- [ ] `go test ./...` passes
- [ ] `go vet ./...` passes
- [ ] application builds
- [ ] Docker image builds
- [ ] no real credentials in repository
- [ ] no known critical security issue
- [ ] documentation matches behaviour
- [ ] clean deployment tested
- [ ] resource use measured

## 2. Public-page functional testing

- [ ] Home page loads
- [ ] Enabled sections render
- [ ] Disabled sections do not render
- [ ] Empty sections do not leave blank headings
- [ ] Header navigation links work
- [ ] Mobile navigation works
- [ ] Primary CTA works
- [ ] Secondary CTA works
- [ ] Social links work
- [ ] Email link works
- [ ] Telephone link works
- [ ] WhatsApp link works
- [ ] Booking link works
- [ ] Document links work
- [ ] Project links work
- [ ] vCard downloads
- [ ] Footer attribution displays by default
- [ ] Footer attribution can be removed
- [ ] External links use safe target/rel behaviour
- [ ] 404 page is professional
- [ ] error pages do not expose internals

## 3. Responsive testing

Test at minimum:

- [ ] 320 px width
- [ ] 375 px width
- [ ] 390 px width
- [ ] 768 px width
- [ ] 1024 px width
- [ ] 1366 px width
- [ ] 1920 px width

Check:

- [ ] no horizontal scrolling
- [ ] buttons remain usable
- [ ] text remains readable
- [ ] images do not overflow
- [ ] navigation remains accessible
- [ ] forms remain usable
- [ ] cards wrap cleanly
- [ ] footer remains readable

## 4. Browser testing

At minimum:

- [ ] Chrome desktop
- [ ] Chrome Android
- [ ] Edge desktop
- [ ] Firefox desktop
- [ ] Safari/iOS if available

## 5. Accessibility testing

- [ ] skip link works
- [ ] keyboard navigation works
- [ ] focus visible
- [ ] headings are hierarchical
- [ ] images have alt text
- [ ] form fields have labels
- [ ] required fields announced
- [ ] errors are understandable
- [ ] colour contrast checked
- [ ] social icons have accessible labels
- [ ] reduced motion respected
- [ ] no keyboard trap
- [ ] success message announced
- [ ] page usable with JavaScript disabled where expected

## 6. Authentication testing

- [ ] unauthenticated admin request blocked
- [ ] valid login succeeds
- [ ] invalid login fails generically
- [ ] password stored only as hash
- [ ] logout invalidates session
- [ ] session expires
- [ ] session cookie HTTP-only
- [ ] session cookie Secure in production
- [ ] SameSite configured
- [ ] session regenerated after login
- [ ] repeated failed logins throttled
- [ ] admin page noindex
- [ ] admin page no-store
- [ ] CSRF protection works
- [ ] credentials never appear in logs

## 7. Admin content testing

- [ ] profile saves
- [ ] services add/edit/delete
- [ ] projects add/edit/delete
- [ ] experience add/edit/delete
- [ ] credentials add/edit/delete
- [ ] documents add/edit/delete
- [ ] social links add/edit/delete
- [ ] visibility toggles work
- [ ] ordering works where implemented
- [ ] invalid URLs rejected
- [ ] `javascript:` URLs rejected
- [ ] unsafe HTML escaped
- [ ] overly long values rejected or handled
- [ ] preview reflects saved data
- [ ] data persists after restart

## 8. Appearance testing

- [ ] valid HEX accepted
- [ ] invalid HEX rejected
- [ ] theme values update
- [ ] restore defaults works
- [ ] heading font changes
- [ ] body font changes
- [ ] unapproved font rejected
- [ ] only required font weights loaded
- [ ] contrast remains acceptable or warning appears
- [ ] footer configuration works
- [ ] attribution removal works

## 9. Configuration backup testing

- [ ] export downloads valid JSON
- [ ] export contains schema version
- [ ] export excludes password hash
- [ ] export excludes session secret
- [ ] export handles Apps Script endpoint according to policy
- [ ] valid import succeeds
- [ ] invalid JSON rejected
- [ ] oversized import rejected
- [ ] unsupported schema rejected safely
- [ ] imported HTML/script is not executed
- [ ] confirmation required before overwrite
- [ ] rollback/recovery behaviour documented

## 10. Drive-link testing

Test common forms:

- [ ] Google Drive file share URL
- [ ] Google Drive open URL
- [ ] Google Drive direct file ID format
- [ ] normal HTTPS image URL
- [ ] normal HTTPS document URL
- [ ] malformed URL
- [ ] unsupported scheme
- [ ] missing Drive file ID

Check:

- [ ] preview conversion works
- [ ] download conversion works
- [ ] sharing-permission warning shown
- [ ] no server-side SSRF
- [ ] no file downloaded into Railway
- [ ] fallback works when external image fails

## 11. Contact-form testing

- [ ] required fields validated
- [ ] email validated
- [ ] phone optional
- [ ] message length bounded
- [ ] request body bounded
- [ ] honeypot catches bot submission
- [ ] rate limit works
- [ ] valid request reaches Apps Script
- [ ] Sheet receives correct column order
- [ ] timestamp recorded
- [ ] source page recorded
- [ ] timeout handled
- [ ] invalid endpoint handled
- [ ] success message shown
- [ ] failure message generic
- [ ] full enquiry not persisted locally
- [ ] full enquiry not logged
- [ ] Apps Script URL absent from public HTML
- [ ] optional shared secret validated
- [ ] duplicate submission behaviour documented

## 12. SEO testing

- [ ] page title correct
- [ ] meta description correct
- [ ] canonical URL correct
- [ ] Open Graph title correct
- [ ] Open Graph description correct
- [ ] Open Graph image correct
- [ ] social-card metadata valid
- [ ] `robots.txt` loads
- [ ] indexing toggle affects robots/meta
- [ ] `sitemap.xml` loads and is valid XML
- [ ] Search Console token appears when configured
- [ ] Search Console token absent when empty
- [ ] JSON-LD parses
- [ ] JSON-LD values escaped
- [ ] disabled sections do not create invalid structured data

## 13. GA4 testing

- [ ] valid Measurement ID accepted
- [ ] invalid ID rejected
- [ ] tag appears only when configured
- [ ] tag absent when empty
- [ ] tag absent from admin pages
- [ ] documentation includes privacy/consent warning

## 14. Security-header testing

- [ ] CSP present
- [ ] `X-Content-Type-Options` present
- [ ] `Referrer-Policy` present
- [ ] `Permissions-Policy` present
- [ ] HSTS correct in production
- [ ] frame protections active
- [ ] admin cache controls present
- [ ] no debug headers
- [ ] server version leakage minimised

## 15. XSS and injection testing

Try payloads in all configurable text fields:

- [ ] `<script>alert(1)</script>`
- [ ] HTML image error payload
- [ ] quote-breaking attribute payload
- [ ] `javascript:` URL
- [ ] JSON-LD escape payload
- [ ] newline/header injection payload
- [ ] CSS injection attempt
- [ ] template expression text

Expected:

- [ ] rendered as harmless text or rejected
- [ ] never executed
- [ ] never breaks document structure

## 16. Persistence testing

- [ ] clean first start
- [ ] database created with correct permissions
- [ ] default configuration created
- [ ] restart retains configuration
- [ ] migration from prior test schema works
- [ ] failed migration is safe
- [ ] database not publicly accessible
- [ ] concurrent save behaviour safe
- [ ] corrupted database recovery documented

## 17. Container testing

- [ ] multi-stage build
- [ ] minimal runtime image
- [ ] non-root runtime where practical
- [ ] binds to `PORT`
- [ ] graceful shutdown
- [ ] health endpoint works
- [ ] data path configurable
- [ ] persistent volume instructions valid
- [ ] no unnecessary exposed ports
- [ ] no development tools in runtime image
- [ ] startup logs contain no secrets

## 18. Railway deployment testing

- [ ] deploy from GitHub
- [ ] deploy from Railway template
- [ ] environment variables documented
- [ ] fresh instance starts
- [ ] custom domain instructions tested
- [ ] HTTPS works
- [ ] serverless sleeping compatible
- [ ] cold wake works
- [ ] persistence survives redeploy/restart
- [ ] no background activity prevents sleep
- [ ] no separate service created
- [ ] estimated monthly usage recorded

## 19. Performance testing

Measure:

- [ ] active RAM
- [ ] idle RAM
- [ ] startup time
- [ ] cold-start response
- [ ] warm response time
- [ ] Docker image size
- [ ] SQLite size
- [ ] public page payload
- [ ] static asset cache behaviour
- [ ] Lighthouse or equivalent performance
- [ ] image lazy loading

Targets:

- active RAM preferably below 100 MB
- Docker image preferably below 100 MB
- configuration below 20 MB
- initial payload below 1 MB excluding user-hosted images
- no background CPU use

Document deviations honestly.

## 20. Privacy testing

- [ ] no visitor data stored unexpectedly
- [ ] no analytics without configured ID
- [ ] no hidden tracking
- [ ] no enquiry PII in logs
- [ ] privacy page placeholder available
- [ ] consent field configurable
- [ ] owner warned about public Drive permissions
- [ ] owner warned about local legal obligations

## 21. Documentation testing

Ask a fresh tester to follow:

- [ ] local setup
- [ ] Docker setup
- [ ] Railway deployment
- [ ] admin login
- [ ] profile configuration
- [ ] Google Sheet creation
- [ ] Apps Script deployment
- [ ] Drive link setup
- [ ] Calendar setup
- [ ] GA4 setup
- [ ] Search Console setup
- [ ] custom domain
- [ ] backup and restore

Record points of confusion and update documentation.

## 22. Release checklist

- [ ] version tagged
- [ ] release notes written
- [ ] known limitations listed
- [ ] demo updated
- [ ] screenshots current
- [ ] Railway template current
- [ ] GitHub README current
- [ ] licence present
- [ ] security policy present
- [ ] contribution guide present
- [ ] sample data generic
- [ ] no secrets in git history
- [ ] dependency scan reviewed
- [ ] deployment video reflects current version
