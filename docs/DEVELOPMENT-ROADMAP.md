# iNWEB Photo Card Studio — Development Roadmap

**Status:** Proposed development plan  
**Repository:** `iNWEB-Official/iNWEB-Photo-Card-Studio`  
**Default branch:** `main`  
**Product type:** Standalone, browser-based photo-card editor  
**Current baseline:** HTML, CSS, JavaScript, Canvas API; no backend, account system, or database.

## 1. Product vision

Evolve the current single-template photo-card generator into a reliable, mobile-first creative studio where users can create multiple kinds of visual cards, switch between professionally designed templates, customize layout and content, and export high-quality images.

The application remains an independent project. Integration with iNWEB Framework is explicitly deferred until that framework is ready and a separate integration plan is approved.

## 2. Product principles

1. **Mobile-first:** Core editing and export must work on modern Android browsers as well as desktop browsers.
2. **Local-first processing:** Images and project data should be processed in the browser wherever practical. Do not upload user images by default.
3. **Template-driven design:** Each design is a reusable template with defined editable fields and layout rules.
4. **Non-destructive editing:** Changing text, image position, colors, or template should not unexpectedly discard other work.
5. **Export fidelity:** The exported image must match the preview as closely as technically possible.
6. **Accessibility:** Keyboard navigation, visible focus, labels, readable contrast, and meaningful status messages are required.
7. **Progressive delivery:** Ship tested increments; do not add complex services before they are needed.

## 3. Current baseline

Implemented in the initial version:
- Direct HTTP/HTTPS image URL input
- Editable brand/logo text, date text, and CTA text
- Live preview of the initial red/white design
- 1200 × 1200 PNG and JPG export
- Responsive two-column desktop / one-column mobile layout
- Client-side image loading and Canvas rendering
- Basic URL validation and status messaging

Known limitations to address:
- External image export depends on the image host's CORS policy.
- Only one card design is available.
- Preview markup and Canvas export drawing are maintained separately and can drift.
- No image upload from device, crop controls, template library, undo/redo, project saving, or automated tests yet.
- GitHub Pages deployment must be verified independently; a workflow file alone does not prove the site is live.

## 4. Development phases

### Phase 0 — Stabilize and verify the foundation

**Goal:** Make the current version dependable before expanding features.

Deliverables:
- Verify GitHub Pages configuration and successful deployment.
- Test the current app on Android Chrome and at least one desktop browser.
- Test valid, invalid, unreachable, and non-image URLs.
- Test PNG/JPG export and CORS-denied images.
- Fix export/preview discrepancies, text overflow, and image-loading state bugs.
- Add clear loading, success, and failure messages.
- Add a basic manual test checklist and record supported browser versions.

**Exit criteria:** The existing template can be used and exported reliably on supported browsers, or known external-host CORS limitations are clearly reported.

### Phase 1 — Refactor into a maintainable application

**Goal:** Separate responsibilities so new designs and features do not make the code fragile.

Proposed structure:
- `index.html` — application shell
- `assets/css/` — layout, controls, preview, responsive styles
- `assets/js/app.js` — application startup and UI wiring
- `assets/js/state/` — editor state and history
- `assets/js/image/` — image loading, validation, crop calculations
- `assets/js/templates/` — template registry and template definitions
- `assets/js/render/` — shared card rendering and export
- `assets/js/export/` — PNG/JPG export and download
- `assets/icons/` — interface icons
- `docs/` — product, architecture, testing, and release documentation

Implementation requirements:
- Use one shared design model for both preview and export.
- Define a stable card document schema (versioned JSON).
- Keep UI state separate from template definitions.
- Add safe text rendering; never inject user-entered text as HTML.
- Keep dependencies minimal and document any dependency added.

**Exit criteria:** Existing functionality still works after refactoring, and a new template can be added without rewriting the editor core.

### Phase 2 — Multiple templates and design library

**Goal:** Let users choose different card layouts instead of being locked to one design.

Initial template families:
1. News / breaking-news card
2. Social media post card
3. Promotional / offer card
4. Announcement card
5. Quote / inspirational card
6. Event / invitation card
7. Birthday / celebration card
8. Product showcase card
9. YouTube / video thumbnail
10. Custom blank canvas

Template controls:
- Template gallery with preview thumbnails
- Categories and search
- Favorite or recently used templates (stored locally)
- Template-specific editable fields
- Duplicate template as a starting point
- Switch templates with a warning only when an actual incompatibility would lose content

Design quality requirements:
- Consistent spacing and alignment
- Responsive preview scaling without changing export dimensions
- Readable Bengali and Latin typography
- Safe text wrapping and overflow handling
- Consistent contrast and accessible color combinations

**Exit criteria:** At least five distinct, tested templates can be selected and exported; remaining template families can follow incrementally.

### Phase 3 — Complete editor controls

**Goal:** Give users meaningful control over every major visual element.

Image controls:
- Upload image from device
- Paste image URL
- Replace and remove image
- Crop, zoom, pan, and focal-point positioning
- Fit / Fill modes
- Rotate and flip
- Optional background image and image overlay

Text controls:
- Add, edit, duplicate, and delete text layers
- Font family, size, weight, alignment, line height, and letter spacing
- Text color, background, outline, and shadow
- Bengali-friendly font choices
- Text position and safe-area guides

Design controls:
- Background color, gradient, or image
- Palette presets and custom colors
- Border, radius, shadow, and spacing
- Layer ordering and alignment guides
- Show/hide individual layers
- Undo, redo, and reset selected element

**Exit criteria:** Users can construct and customize a card without editing source code, and editing actions behave consistently.

### Phase 4 — Project management and reusable assets

**Goal:** Let users preserve and reuse their work without requiring an account.

Deliverables:
- Save project as versioned JSON file
- Open/import a previously saved project
- Auto-save draft locally in the browser, with clear storage controls
- Duplicate, rename, and delete local projects
- Save reusable brand kits: logo, colors, and preferred fonts
- Recent projects list
- Import/export template configuration where safe and supported

Privacy requirements:
- Explain that local browser storage is device/browser-specific.
- Provide a clear delete-local-data action.
- Do not transmit projects or images to a server without explicit user action.
- Validate imported JSON and enforce reasonable file-size limits.

**Exit criteria:** A user can close the browser, return later on the same browser, and continue a locally saved project; portable project files can be moved between devices.

### Phase 5 — Export and publishing improvements

**Goal:** Make output options suitable for common social and publishing workflows.

Export presets:
- Square: 1200 × 1200
- Portrait: 1080 × 1350
- Story / vertical: 1080 × 1920
- Landscape: 1200 × 675
- Custom dimensions with sensible limits

Export formats:
- PNG
- JPG with quality control
- WebP where browser support permits

Additional features:
- Preview export dimensions and estimated output size
- High-resolution rendering independent of preview size
- Transparent background when the template supports it
- Optional filename and metadata controls
- Export error diagnostics, especially for CORS and memory limits
- Batch export for multiple cards after single-card export is stable

**Exit criteria:** Exported files have the selected dimensions, match the preview, and fail with actionable error messages rather than silent errors.

### Phase 6 — Advanced creative features

Prioritize only after core editing and export are stable:
- Multiple images and collage layouts
- Shapes, stickers, icons, and decorative elements
- QR code element
- Brand kit and reusable layout presets
- Grid, guides, snapping, and safe zones
- Color palette extraction from an image
- Multi-page or multi-card projects
- Optional local font import, subject to browser support and licensing

AI-assisted features are not part of the initial release. Any future AI feature must be separately scoped, privacy-reviewed, and must not upload user content without clear consent.

### Phase 7 — Quality, performance, and release readiness

Deliverables:
- Automated unit tests for validation, state, template schema, and export calculations
- Browser-based end-to-end tests for core user journeys
- Accessibility review
- Performance tests on mid-range Android devices
- Large-image and low-memory handling
- Security review of URL handling, imported project files, and dependencies
- Versioned releases, changelog, issue templates, and support documentation

**Release gate:** No known data-loss bug in save/import, no critical security issue, no blocking mobile editing/export defect, and all core test journeys pass.

### Phase 8 — Optional services and future platform integration

Only if a validated requirement justifies it:
- Optional image proxy/service to address external CORS limitations
- Cloud sync and account-based project access
- Shared template catalog
- Team collaboration
- Public API

These features require separate architecture, hosting-cost, privacy, security, and abuse-prevention decisions. They are not prerequisites for the standalone browser editor.

After iNWEB Framework is ready, prepare a separate integration proposal covering identity, shared design assets, API boundaries, permissions, and migration. Do not couple this standalone app to the Framework before that review.

## 5. Navigation and workspace concept

Proposed main workspace:
- **Create:** start a new card
- **Templates:** browse design families
- **Editor:** edit image, text, layers, and styling
- **Projects:** open and manage local projects
- **Brand Kit:** manage reusable brand assets
- **Export:** choose dimensions and file format
- **Help:** usage guide, privacy notes, and troubleshooting

On mobile, use a compact top bar and bottom navigation or collapsible panels. Keep the preview prominent and make editing controls reachable without horizontal scrolling.

## 6. Suggested implementation order

| Priority | Work item | Dependency |
|---|---|---|
| P0 | Verify deployment and baseline behavior | None |
| P0 | Fix preview/export consistency | Baseline |
| P1 | Modular architecture and shared renderer | P0 |
| P1 | Template registry and first template pack | P1 architecture |
| P1 | Device image upload and crop controls | Shared image model |
| P1 | Text, color, and layout controls | Shared renderer |
| P2 | Undo/redo and local project save/import | Editor state |
| P2 | Multiple export dimensions and WebP | Export core |
| P2 | Brand kits, favorites, and recent projects | Local storage |
| P3 | Layers, collage, QR, stickers, batch export | Stable editor |
| P3 | Automated test suite and release process | Core features |
| Future | Cloud sync, API, Framework integration | Separate approval and architecture |

## 7. Definition of done for every feature

A feature is complete only when:
- Its expected behavior is documented.
- It works on a supported Android browser and desktop browser.
- It does not break existing templates or projects.
- It has appropriate validation and error handling.
- Preview and exported output agree.
- Keyboard and screen-reader basics are considered.
- Relevant tests pass.
- Documentation and changelog are updated.

## 8. Explicitly out of scope for the initial standalone release

- Mandatory account or login
- Server-side storage of user images
- Cloud synchronization
- Paid features or subscriptions
- Premature iNWEB Framework integration
- AI image generation or AI editing without a separate approved scope

## 9. Progress tracking

Track each roadmap item with one status:
- `Not Started`
- `In Progress`
- `Blocked`
- `Testing`
- `Done`

For each completed item, record the commit, test evidence, and any known limitation. Do not mark deployment or a feature complete based only on configuration or code presence; verify the live behavior.

---

**Initial milestone:** Complete Phase 0, then Phase 1. Do not begin a large feature set until the current editor has a verified deployment and a stable shared rendering foundation.
