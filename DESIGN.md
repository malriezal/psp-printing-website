# PSP website system — V6

## Sitemap and templates
- Home: production hero, four capability statements, brand story, six services, searchable enquiry catalogue, five-step ordering journey, approved-client placeholder, concept portfolio, customer-feedback placeholder, FAQ and quotation CTA.
- About Us: brand introduction, proposed story, vision, mission, values and pending production/team content.
- Services: overview and six dedicated landing pages at `#service/0` through `#service/5`. Each uses category-specific product ranges, applications, material questions, production-method caveats, artwork checklists, ordering steps, FAQs, related products and enquiry context.
- Products: searchable category-filtered catalogue, `#product/:id` details, illustrative full-image/detail-crop gallery, specification guidance and quotation entry.
- Portfolio: category-filtered concept gallery and `#project/:id` details. No concept is represented as verified PSP work.
- Insights: guides and `#article/:id` article template.
- Contact Us: pending business information, map and WhatsApp placeholders, local enquiry form.
- Quotation: `#quote`, product-context `#quote/:id`, service-context `#quote/service/:id`.
- Privacy: prototype storage notice and removal of device-local demo enquiries.

## Visual system
- Brand: red #E5252A, orange #F15A24, yellow #FFC72C, charcoal #303033, off-white #F7F7F5 and white.
- Typography: Space Grotesk display (Google Fonts provides weight 700, not an invented ExtraBold file), Manrope bold headings and Inter body/UI.
- Grid: max-width 1440px shell, approximately 1312px content, 12-column editorial compositions, 24px mobile gutters, 48–64px larger gutters.
- Rhythm: 4/8px spacing foundation; 80–96px section padding; 14px minimum body/UI copy, 12px compact labels.
- Components: shared logo, image/error fallback, arrow, CTA, heading, section, service cards, catalogue cards, filters, portfolio, process steps, FAQs and bilingual enquiry form.
- Actions: pill-shaped primary red buttons, bordered secondary buttons, underlined contextual links, yellow directional highlights.

## Responsive and interaction specification
- Mobile: stacked composition, two-column product tiles, collapsible navigation, visible language controls and persistent quotation/contact access.
- Tablet at 800px: editorial columns, two-column process flow, adapted typography and image crops.
- Desktop at 1024px: five-step process and four-column catalogue; full navigation at 1280px.
- Header reduces height after 48px scroll. Native FAQ disclosures support keyboard interaction. Links and buttons have visible focus rings and touch-friendly targets.
- Hero entrance runs only when reduced motion is not requested. Hover effects are restrained; content never waits for animation to become visible.
- Hash routing retains the current page on language changes. Category values are stable identifiers; category selection remains selected across translation.
- Product and service entry points preselect quotation context. Search and filters produce a visible empty state. Artwork selection provides filename, size and a 10MB validation message.

## Content and launch boundaries
This remains a React/Vite frontend prototype, not a connected CMS or operational ordering system. Structured bilingual arrays can be replaced with approved CMS records later.

No client logos, testimonials, confirmed product inventory, technical specifications, production guarantees, payment policies or contact information have been invented. Existing category imagery is illustrative; production imagery includes generated visuals. Approved PSP photographs and real project galleries remain launch requirements.

Enquiries save only text, artwork filename and timestamp to browser localStorage. No file uploads, PSP submissions, payments, WhatsApp messages or email delivery occur. Storage failures have a visible response. A verified WhatsApp number is required before adding a working WhatsApp link.

Before launch: approve service availability and methods; replace draft product examples with confirmed records; supply actual product imagery, size charts, material options, contact details, business hours, privacy policy and ordering terms; connect a secured enquiry backend; review Bahasa Melayu copy; complete visual browser, keyboard and assistive-technology testing.
