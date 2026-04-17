# BananaCares — Design Brief

## Brand Synopsis

BananaCares is the web home of a mental health and suicide awareness outreach effort that has lived on Instagram (@bananacares) for a decade. Born out of Zack's near-death experience with depression in 2016 — and a clown in a bar who made him laugh hard enough to keep going — the account has since seen him wear a banana suit through airports, grocery stores, and across the country for Suicide Awareness Month, hand out 4,000+ sunflowers to strangers, and build a community around one idea: **leave people better than how you found them.**

The site exists to give that work a permanent home beyond social media — a place where people can find the framework, the resources, and the story on their worst day, not just when the algorithm happens to serve a post. The centerpiece is **The 8 Bits** — a first-person diagnostic Zack runs on himself when depression creeps back in, backed by research, delivered with lived experience and a sense of humor.

Not a crisis line. Not clinical. Not a corporate wellness brand. A guy who's been in the pit, has figured some things out, is still figuring some things out, sharing what's actually worked — plus the latest research, treatments, and therapies — to bring hope.

---

## Design Decisions

### Direction: Warm Manifesto
The "friend texted you at 2am" version of a mental health site. Editorial warmth over arcade flash. Banana yellow is the signature, navy is the grounding — yellow disarms, navy lands. The "8-bit" pun is honored in micro-moments (the Bit Check LED panel, the oversized 8 motifs, the mono-font metadata), not as a wall-to-wall aesthetic. The page is cream and human; the interactive diagnostic is where the retro-digital nod earns its keep.

- **Mood**: Warm. Honest. Weird on purpose. Hope without sugar. Humor as on-ramp, not destination.
- **Fonts**:
  - Display: **Fraunces** (Google Fonts) — optically sized serif with real personality. Italic is the workhorse for the earned puns and emphasis.
  - Body: **DM Sans** (Google Fonts) — warm, readable geometric sans. Legibility is a moral issue on a site people read on their worst day.
  - Accents: **Space Mono** (Google Fonts) — metadata, labels, the 8-bit LED nods. Keeps the digital pun subtle.
- **Colors**:
  - `#FFD23F` — Banana yellow (primary, the signature)
  - `#F9A825` — Sunflower gold (secondary, ties to the flower project)
  - `#1A1F2E` — Deep navy (grounding, the "land" to yellow's "disarm")
  - `#FDF8EC` — Cream (backgrounds, breathing room)
  - `#F7EFD7` — Cream deep (alternate section backgrounds)
  - `#6BAA3A` — Accent green (the clown's wig, small callouts, "Dialed" state)
  - `#E63946` — Alert red ("Off" state in Bit Check, never decorative)
  - `#FFA630` — Amber ("Slipping" state in Bit Check)
- **Layout**: Editorial magazine grid with intentional asymmetry. Oversized display type. Generous whitespace. Section rhythm alternates cream / cream-deep / banana / navy to create visual breathing and signal the disarm → land formula. Nothing is centered for the sake of being centered.
- **Signature element**: **The Bit Check** — an interactive 8-question self-diagnostic modal. A navy LED panel at the top. Each bit lights up green/amber/red as you answer (Dialed / Slipping / Off). No scores, no storage, no sharing — just a personal reflection at the end that names where the work goes. This is the on-ramp. Everything else is the road.
- **Trends used**:
  - Editorial / vintage (cream backgrounds, serif display, drop caps, thin rules, grain texture overlay)
  - Oversized display number (the "8" recurs as a background motif, pulling visual weight without adding noise)
  - Tactile / squishy hover (bit tiles tilt-and-lift on hover with hard-shadow offset — feels like sticker cards)
  - Kinetic typography — marquee strip repeating the tagline in italic display type with alternating 🌻/🍌 emoji
  - Intentional asymmetry (broken-grid hero, oversized numbers bleeding off-canvas)

### What we're killing from the category
- Stock-photo sadness (head in hands, black-and-white crying)
- Inspirational-poster copy ("you got this!")
- Clinical corporate wellness tone
- Centered-everything layouts
- Purple/blue gradients on white
- Generic card grids that look like every SaaS site ever

---

## Content Inventory

### Pages built
- `index.html` — Homepage with all Home sections: hero, 8 Bits preview grid (2×4 on desktop, 2×4 on mobile), origin teaser, The Ripple (4,000+ flowers), The Stat (gun deaths are primarily suicides), marquee tagline strip, resources strip, footer.
- `the-8-bits.html` — Full deep-dive page: hero, The Framing block (dark card with the "diagnostic, not checklist" language), quick-nav pills, all 8 bits as individual sections with alternating backgrounds, "What helps" + "What the research says" cards on each, page-footer CTA in banana-yellow band.

### Pages stubbed (links reserved, not built this pass)
- `the-story.html` — linked from nav + footer + home origin teaser
- `the-stat.html` — linked from nav + footer + home stat section
- `resources.html` — linked from home resources section + footer
- `connect.html` — linked from footer

### Copy
All copy verbatim from the brief. No Lorem ipsum. Voice is first-person throughout — the site sounds like Zack. Tagline "Leave people better than how you found them." appears in: homepage hero pull-out, hero marquee strip (both pages), footer (both pages), In Memory Of section. Six+ placements, per the non-negotiable.

### Links preserved
- Instagram: https://instagram.com/bananacares (multiple placements)
- 988 (tel: link)
- Crisis Text Line (sms: link pre-populated with "HOME")
- Newsletter form (styled but non-functional placeholder — submits fake-thanks)
- All nav anchor links working (`#eight-bits`, `#story`, `#stat`, `#resources`)

---

## Image Strategy

**No images were generated for this build.** The brief is built on "honest over polished" and specifies real imagery — banana suit in the wild, real sunflowers handed to real people, the clown-at-the-bar photo with reverence. Generating AI stand-ins for any of those would be dishonest by the brief's own standard. The current build uses CSS art (gradient blocks with emoji, banana + sunflower icons) in image slots that are clearly labeled as placeholders waiting for real photography.

### Slots needing Zack's archive (priority order)

**1. Hero image — homepage**
- **Slot**: Right column of homepage hero, 4:5 aspect
- **What's needed**: Banana suit photo in an unexpected public setting — airport, Whataburger, Albertsons, grocery store aisle. Ideally warm lighting, candid, in-the-world. Not posed, not studio.
- **Current placeholder**: Banana yellow → gold gradient with banana + sunflower emoji overlay and a labeled "Image slot · hero" chip
- **Priority**: High — this is the first impression

**2. Origin / clown photo — homepage**
- **Slot**: Right column of origin teaser section, 4:5 aspect
- **What's needed**: The original clown-at-the-bar photo, used sparingly and with reverence per the brief. It's the genesis.
- **Current placeholder**: Sunflower-to-amber gradient with "Image slot · origin" chip
- **Priority**: High — this image is the story

**3. Flower grid — homepage**
- **Slot**: 3×2 grid on homepage Ripple section
- **What's needed**: 6 candid photos of strangers receiving flowers. Real faces, real reactions. The brief's "5% cry rate" comes alive here.
- **Current placeholder**: 6 gradient cells with rotating sunflower emojis
- **Priority**: High — this section needs the humanity

**4. Banana suit "in the wild" gallery (future)**
- **Slot**: Not in this pass — recommend as a section on `the-story.html` or a dedicated `gallery.html`
- **What's needed**: 10-20 banana suit photos across 10 years. Airports, Whataburger, Albertsons, conferences, on the street, in snow, at weddings, wherever the suit has gone.
- **Priority**: Medium — wait for Story page build

### Optional atmospheric generations (Grok Imagine prompts — only if Zack wants them)

If Zack wants atmospheric backdrops that support mood without depicting the real work, these are safe Grok Imagine prompts. **Recommend against using these unless archive photos are unavailable for a specific slot.** Keep the site honest first.

#### Atmospheric 1 — Sunflower petal macro
- **Slot**: Potential hero backdrop, or section banner if Ripple section wants a full-bleed photo treatment
- **Aspect ratio**: 16:9
- **Prompt**: "Extreme macro close-up of sunflower petals in warm afternoon light, dense yellow and amber tones fading into deeper orange at the petal bases, shot with a 100mm macro lens at shallow depth of field, the texture of the pollen-dusted center just visible at the edge of frame, natural window light with soft shadows, the particular golden light of late October in the American Southwest. 16:9."
- **Why**: Atmospheric backdrop only — generic sunflower nature, no people, no handoff. Clearly decorative, not documentary.

#### Atmospheric 2 — Warm paper / desk texture
- **Slot**: Section background texture, very subtle
- **Aspect ratio**: 1:1 (tileable-ish)
- **Prompt**: "Overhead macro photograph of handmade cream-colored paper with faint fiber texture and a slight yellow tint in the natural daylight, a single dried sunflower petal resting at the edge of frame, shot with natural window light from the left, 45-degree angle, editorial still life photography, 1:1 square composition."
- **Why**: Subtle paper texture for editorial section backgrounds. Would add tactile warmth if used at low opacity behind text blocks.

#### Atmospheric 3 — Banana peel abstract
- **Slot**: Optional section divider or footer decoration
- **Aspect ratio**: 3:1 (wide strip)
- **Prompt**: "Macro close-up of a banana peel's inner texture, cream and pale yellow organic fibers catching soft backlight, shot at an extreme angle so the peel fills the frame horizontally, natural light, shallow depth of field with the center in sharp focus falling off at the edges, editorial food photography aesthetic, 3:1 wide banner composition."
- **Why**: Playful brand-perfect texture for transitional strips between sections. Completely abstract — no people, no lie.

**I recommend Zack skip all three of these and use the site as-is until his photo archive is ready.** The current CSS art slots are clearly placeholders; swapping them for atmospherics would be worse than leaving them as intentional placeholders.

---

## The Bit Check — Interactive Spec

Live and functional on both pages. Opens from:
- Nav CTA ("Run the Bit Check") — both pages
- Hero primary CTA — both pages
- Inline CTAs throughout (8 Bits preview section on home, page-footer CTA on deep-dive)

**Flow:**
1. **Intro screen** — "Run a quick check on 8 bits. No scores. No judgment. Nothing stored or shared. Just a diagnostic." Single "Start the Bit Check →" button.
2. **Question screens (×8)** — LED panel at top shows progress (each LED lights up as that bit is answered, with state color: green/amber/red). Large display-italic question. Three answer buttons: Dialed in / Slipping / Off. Back link to previous bit.
3. **Summary screen** — Final LED panel state visible. Contextual reflection generated from answer pattern:
   - All Dialed → "That's real. If you're still in the pit, that's not failure — that's information." + Bit 6 nudge.
   - Slipping only → names the slipping bits, recommends starting with the most doable.
   - Off only → names the off bits, same guidance.
   - Mixed → combines.
   - Two CTAs: "See the 8 Bits →" and "Run it again."

**Privacy non-negotiables honored:**
- `answers` array is held in memory only; never persisted
- No analytics, no localStorage, no network calls
- Summary screen explicitly says "Nothing was stored, nothing was shared. This was for you."

**Keyboard:** ESC closes. Tab order works. Focus ring visible.
**Click outside modal:** closes.

---

## Suggested Next Mockups

1. **The Story page** (`the-story.html`) — long-form origin with pull quotes, banana suit photo carousel, "In memory of" dedication section. Most visual page in the system — where the archive gets its biggest stage.
2. **The Stat page** (`the-stat.html`) — recurring education series with the three-block structure (number / reframe / action). Filterable by topic. Pilot entry (gun deaths) already drafted; would build out 5-8 starting entries.
3. **Resources page** (`resources.html`) — crisis numbers, organizations, safe messaging guidelines, means restriction resources. The page that gets linked when someone says "send me a resource." Utility over flash.
4. **Bit Check v2** — add optional note-to-self after each answer, saveable as an email-to-self or a printable PDF reflection. Still no server storage; client-generated blob. Stretch idea.
5. **Connect page** (`connect.html`) — press, speaking, collaboration contact form + clear crisis-not-for-this disclaimer.

---

## Non-Negotiables Met

- ✅ "Leave people better than how you found them." appears on every page (tagline, marquee, footer, dedication line)
- ✅ Humor is on-ramp, not destination (earned puns, the banana motif, cheeky CTAs like "🌻 thanks" on newsletter)
- ✅ The banana is the messenger, the message is the message (site is not a banana-themed gag; it's a mental health site that happens to have banana warmth running through it)
- ✅ Honest over polished (first-person voice throughout, no corporate polish, no inspirational-poster copy)
- ✅ Ripple not reach (flower section is larger and warmer than the social strip; no "follow us on all 7 platforms" footer)
- ✅ Crisis resources never more than one tap away (sticky crisis strip at top of every page, resources strip on home, crisis reminder in footer on both pages)

---

## Build Timing

| Phase | Notes |
|---|---|
| Step 1: READ | Input: Zack's hand-written brief (deep, specific, near-script) |
| Step 2: DIRECTION | One direction committed, no variants — brief was this clear |
| Step 3: BUILD | `index.html` + `the-8-bits.html`, both with shared styles + Bit Check modal |
| Step 4: VERIFY | See `ACCURACY.md` |
| Step 5: BRIEF | This file |
| Step 6: PUBLISH | GitHub Pages at Banana-Daddy/banana-cares |
| Image generation | Skipped intentionally — honest > polished |
| Image QA | N/A |

(Timestamps logged separately; total build time reported in delivery message.)

---

## Production Notes

To build this into a real site, use Claude Code (Opus, high effort). Likely architecture:
- **Static site generator** (Astro or Eleventy) for the content pages (Story, Stat entries) with MD-based editing so Zack can write new Stat entries in his own voice without touching code
- **Cloudflare Pages / Vercel** for hosting — free tier, zero-config, custom domain
- **Buttondown or ConvertKit** for the newsletter ("Get a sunflower in your inbox")
- **No analytics that phone home aggressively** — Plausible or Simple Analytics, or none
- **Dark pattern audit before launch** — no pop-ups, no confirm-shaming, no "are you sure you want to leave"

Key features to implement for production:
- Bit Check: keep client-side, never phone home. Add optional reflection note that downloads as a PDF/email-to-self (no server storage).
- Safe-messaging review of all copy before launch
- Crisis resources as a persistent footer strip with an ever-visible 988 CTA on every page
- Accessibility audit at WCAG AA minimum
- Performance budget — this site should load fast on a shitty 3G connection at 2am

🌻🍌
