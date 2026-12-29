# Field & Finish Painting — FireWorks template handoff

- Primary industry: painting contractor. Adaptable to residential painting, commercial painting, cabinet/trim specialists, wallpaper and finishing services after replacing service-specific language and form options.
- Demo: https://fireworks-painting.vercel.app/
- Status: fictional demonstration; form requests validate only in the browser and are never transmitted, stored, scheduled or sent to an email address.
- Pages: Home, Services, Project Concepts, Service Areas, Request an Estimate. Shared navigation, responsive hero, three service modules, process, clearly illustrative portfolio, local coverage checklist, FAQ-ready content area, estimate CTA and footer.
- Primary CTA: Request an estimate. Required fields: name, email, phone, city/ZIP, property type, project type, surfaces, approximate scope and desired timeframe. Optional preferred contact and notes. Never collect sensitive details in demo.
- Integration proposal: client-selected email/CRM or scheduling after vendor selection, credentials, privacy copy and end-to-end test. No current integrations or uploads.
- Client inputs needed: legal business name and contact details, actual coverage and address visibility, hours, services, surface and coating specialties, project process, warranty terms, business-owned photos with permission, real reviews and verified credentials, privacy policy, destination for form delivery.
- Local SEO: editable titles, descriptions and URLs; canonical links, OG metadata, sitemap, robots, contextual links and HomeAndConstructionBusiness schema. Replace fictional schema and confirm actual business details before launch. Do not generate city-name duplicates.
- Recommended build: **$1,499 one time** for five pages, responsive art direction, illustrated project framework and detailed estimate intake. Hosting separately **Standard $499/year** (primary) or **$59.99/month**. Domain **$20/year**. No discounts on hosting, domain or integrations.
- Add-ons: live form delivery/CRM setup from $299 after provider and scope confirmation; scheduling integration from $199; client photo preparation/gallery expansion from $199. Third-party subscriptions are separate.
- Hero: original generated photograph of a painter at work, optimized WebP 1672×941, with headline space at left and mobile subject crop. Later versions could feature exterior prep, commercial crew, or cabinet refinishing; avoid changing workflows merely to create cosmetic variants.
- Testing: `python build.py`; all five static routes, navigation targets, canonical links, nine required fields and non-transmitting form script passed. Vercel production deployment `dpl_5vGqyFdqPTPxH8GA8ZZJ9Rdge3f7` reached READY; five public pages and both WebP images returned HTTP 200. Desktop hero was visually reviewed; a completed browser form preview confirmed “No request was sent, stored or booked.” Mobile CSS rules were reviewed in source; physical mobile viewport and storefront checkout remain to be verified.
- Source: https://github.com/colonnamedia/AGENT-FIREWORKS/tree/main/templates/painting — initial GitHub commit `b16dc543bd811fd3c9d7b1cd0ce49522e7d882be` (local build commit `100eb297c5d00051af5f8c5bce4e22795e019503`). Storefront source commit `7fbfa4430a36c38ba0ae11ea821ee16b26a312ca` adds an idempotent database seed. Production catalog must be checked after Render deploy.

The FireWorks template is a sample. Client-specific form delivery, real testimonials, coverage, hours, pricing, licenses and emergency availability must not be inferred from this demo.


## Homepage image audit — October 19, 2026

Added three distinct supporting stock photographs to the homepage, with responsive layout, descriptive alt text, explicit dimensions, lazy loading and local optimized WebP assets. Existing hero imagery remains. Source and license references are in `PHOTO-SOURCES.md`. Standing rule: every homepage should contain four to five distinct, relevant photographs; repeated hero crops and logos do not count.

## Homepage hero and photo pass — November 7, 2026

The source generator (`python build.py`) now gives the homepage a shorter project-led hero with an estimate preview CTA. The existing photo-first mobile hero is retained. The repeated three-photo card block is replaced by a wide planning image and two alternating process sections. The homepage uses four distinct locally stored WebP photographs (hero plus three supporting), with actual width/height attributes, descriptive alt text and lazy loading below the fold. All supporting photos are illustrative, never completed customer jobs.

Source checks: generated five static public pages in `dist/`; each has one title, description and canonical; all four homepage photo assets exist; JavaScript syntax and `git diff --check` passed. The estimate form remains browser-only. Direct production routes, real 404, navigation/form interactions and desktop/mobile visual behavior require verification after the deployment limit resets. Do not claim this revision live from source checks alone.

## Current stock hero — 2026-12-29

Replaced the earlier generated hero artwork with locally stored Pexels photograph 994164 (`assets/painting-hero.webp`). It is illustrative stock, not a team member, patient, client result, project, listing or endorsement. Source and license are recorded in `PHOTO-SOURCES.md`. Desktop and mobile crop verification is required on the deployed URL.
