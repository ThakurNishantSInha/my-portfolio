# Agent handoff · Wireframe 04

## Current site and setup

The repository is public. GitHub Pages serves [nishantis.me](https://nishantis.me/) from the root index.html on main. Keep the domain, visibility and access settings unchanged. Treat pushes to main as publication. Check current user authorization before publishing. Never commit secrets, personal notes, browser storage or work/ test files.

Use index.html as the homepage and keep portfolio-wireframe.html identical. Both load the original PNGs from assets/unplug/ relative to the document. Open either file with its assets directory, or serve the repository root with a local static server. For example, with Python already installed run `python -m http.server 4174 --bind 127.0.0.1` and visit [the preview](http://127.0.0.1:4174/#project-1). No build or package install is needed. The earlier HTML-only preview on 4173 was a separate working copy with embedded PNGs. Do not overwrite the website with an older preview.

The reviewed local version replaces the former homepage. The existing expanding dot interaction on Show process is retained for mouse and keyboard, with reduced motion respected. The previous Next button was superseded by direct conversation prompts. Keep the original eye asset off the page. Guestbook messages stay in the visitor’s browser and cannot reach Nishant. Social links are pending. Experience details and the AI and career case studies still need approved content. Do not infer dates, results, or individual credit.


## Unplug · case study

This entry supersedes previous Unplug copy and placeholder instructions. Open https://nishantis.me/#project-1, hover or focus the cover for the summary, activate it for the six-screen gallery or choose Show process for the four chapters. The gallery now has a light translucent backdrop and square image frames. Other projects still have placeholders.

Unplug explores what would help a retail owner switch off while away from the shop. Five people worked on the project. “Team 6” is the group identifier on the cover slide. Nishant contributed across research and design, especially UX ideation, task delegation and coordination. No formal leadership title is implied. Nishant confirmed approximately 50 survey responses, 12 qualitative interviews and prototype testing with around 12 business owners. Do not sum these groups. The CCTV question has 40 responses. Long-term outcomes, retention and onboarding remain unevaluated.

### Sources and export map

All paths below are PNG stems in assets/unplug. Use the original PNGs from the repository. Both entry points share these assets.

- [Research board](https://www.figma.com/board/iGXRhpaH7PxrYJr8x9k35Q/Business-Owners?node-id=0-1). Chapter 1 uses the anonymous first sentence from transcript 40000052:1842, with context from 40000052:1843. Question 40000257:1037, cctv-frequency 40000257:964 and cctv-key 40000257:965 show 20 of 40 checking a few times daily. The other counts are 7, 2 and 11. Avoid summing rounded percentages.
- Chapter 2 uses integrated-insight 25:326. The design question is a readable paraphrase of slide 12, not a verbatim citation.
- Chapter 3 pairs priority-idea 40000614:2018 (Crazy Eights) with owner journey add-task 40000981:3518 and delegate 40000981:3553, then employee-check 40000986:3907 from the employee journey. The example illustrates delegation across two paths. It does not claim every ideation feature shipped.
- [Design file](https://www.figma.com/design/Hz6APNy40gioNig7PduzRr/Unplug?node-id=0-1) and [owner prototype](https://www.figma.com/proto/Hz6APNy40gioNig7PduzRr/Unplug?node-id=919-1664&starting-point-node-id=919%3A1664&page-id=0%3A1). Screen exports include dashboard 919:1664, employee-list 1674:1590, overdue-tasks 1544:777, new-task 1884:2415, staff-dashboard 1109:681 and analytics 949:640. The first three form the cover. The gallery presents six screens. Keep reminder-sent 1838:2774 as supporting source material.
- [Final presentation](https://www.figma.com/slides/FZXnLQ9v8vVCOHMFf8BW2H). See slides 1, 12, 15, 16–39 for project framing and owner/employee flows. Chapter 4 follows slides 40–43. Slide 40 (395:19) supports the back arrow sentence. Nishant supplied the three PNGs used for employee-comparison (41, 395:38), overdue-comparison (42, 397:55) and reminder-comparison (43, 395:50) directly after Slides image export was unavailable. Slide 45 describes proposed measures. No improvement percentages are established.
- Before reusing project material elsewhere, confirm clearance for the prototype portraits, team credit on the idea note, quotations and external prototype access. The selected excerpt has no participant name. No participant total, formal title, or long-term outcome should be inferred.


## Current hero and contact update

The one-liner has its original scroll exit again. Desktop lines move left, right, left with a 24% drift over 86% of the available height. Narrow or short layouts retain the earlier upward drift. There is no morph or blur. The existing introduction is a separate Syne h2 below the hero, before What I Believe. It stays centered while its words darken in reading order with reversible scroll progress, inspired by Magic UI TextReveal. Native fitIntro and paintIntro handle the reveal without React. Reduced motion or insufficient reading room shows the full text without pinning. This supersedes all older hero motion notes.


## Project galleries and browser-local guestbook

- Click a project cover to open a full-screen native dialog. Hover and keyboard focus still preview the description. Close with × or Escape. Show process remains separate. Replace null slots in galleryImages with {src, alt} objects, one array per project. Keep six slots per project. The light, translucent, non-scrolling gallery uses fixed landscape and portrait grids. Redesign the grid areas before adding slots. Unplug uses six prototype screens in square-cornered frames. Only the other two galleries use placeholders.
- The guestbook sits lower between the fixed bars at the end of the page. Short screens place tools beside the note. The footer uses the confirmed email and pending social labels in .socials. Replace labels only when approved URLs are available. The guestbook stores typed text and normalized drawing paths in localStorage on this origin only. Clearing site data clears the wall. The editor supports 160 characters, 3000 points, and up to 30 local notes. See settings and #editor in portfolio-wireframe.html. Anyone using the same browser profile can remove local notes.
- No backend is connected. For a shared wall, use a Cloudflare Worker with a D1 binding and an indexed moderation status. Validate plain text and bounded stroke coordinates server-side, enforce a 64 KiB body limit and rate limits, and verify Turnstile on the server. Keep secrets in the Worker. Accept anonymous submissions as pending. Serve only paginated approved notes. Restrict moderation and deletion to Nishant behind authenticated admin access. Do not upload any local test notes. Confirm hosting, moderation and retention policy before activation.

Removed numbered section labels and enlarged Let’s Talk. The chosen What if we… endings are “started with a question?”, “looked at a problem together?” and “talked about working together?”. Keep the custom note and visitor-sent email draft. Tested forward and reverse scrolling, narrow and wide layouts, reduced motion and draft retention locally. No email sent.


## Earlier design history

The following notes are archived. Earlier instructions about deployment, preview files, motion, project counts and contact controls are superseded by the current sections above.

### Current local pass · What if we…

Preview the contact experiment at http://127.0.0.1:4173/#contact. The one-time morph now takes 2.5 seconds. Capabilities keeps its #skills anchor and measured start and center stop with about 28% less scroll travel. Projects replaces Unplug in the timeline. The second and third project stops remain keyboard-accessible dots with no visible labels. The moving dot tracks all three projects.

The user requested the recommended What if + personal note direction. Four questions or a blank note replace the red service selector. The question becomes part of the subject and body without assuming a deliverable. Back retains typed values. The visitor must send the draft manually. No sending or backend storage. This is a local design trial. Earlier contact notes are historical.

Browser checks covered full and interrupted reveals, the centered scroll stop, all timeline project anchors, five contact paths, validation, retention and encoding at mobile, tablet and desktop sizes and under simulated reduced motion. No external sync.
### Current local direction · hero reveal and skills timing

The black hero again contains the introduction and Projects shortcut. The headline morphs once on a top-of-page load using native Web Animations and an SVG threshold, informed by Magic UI MorphingText. It clears on scroll and skips reduced motion and direct links into later sections. The project heading keeps its type with larger vertical margins.

Skills cards deliberately start completely off the left at the pin, including when navigating to #skills. Scroll down to reveal them. fitSkills measures the strip and frame and ends at the final card's center. Tune skillPace for scroll distance. Keep the static fallback for short screens and reduced motion.

The existing red contact selector remains unchanged pending Nishant's approval. Proposed directions are What if questions, Understand / Shape / Make, an editable working sentence, one idea in several forms, and a personal note. No concept selected yet. Earlier notes below are historical. No remote sync or deployment.
### Latest local pass · editorial refinement

The one-liner stands alone in the black hero. The introduction and Projects shortcut sit outside its animation. Work still targets #work, now a single oversized Projects heading. Project faces, previews and the process drawer are unchanged.

What I Bring starts offscreen. Its continuous eased track reaches the first full card at the sticky header, slows at the second and settles before release. The stage fills the measured height down to the timeline. Short screens and reduced motion retain the static fallback.

Contact supersedes the earlier paired text loop. The live Awake reference informed the red band, fixed prompt, vertical service pills, centered choice, next arrow and reversible details step. Four existing enquiries map to short labels. Web design is initially selected. Click, tap or use arrow keys. The choice above the form returns to the selector. The last action opens a mailto draft for the visitor to send. No booking, external submission or storage. Keep the optional message, validation and encoded subject and body.

Local work only. No sync or deployment. The older passes below are historical.

### Current local interaction pass · supersedes earlier layout notes

Open http://127.0.0.1:4173/#skills in the original editorial workspace. What I Bring shares the belief heading scale. The portrait is removed. Native scrolling pins the introduction while three 20px cards move right in order. Scrolling up reverses them. Reduced motion and insufficient height use a static layout. Keep fitSkills in the layout pass before measuring the project anchors.

SYQI and the Red Bull photoshoot share equal columns, aligned text and 1.6 image proportions. Project images reveal short descriptions on hover, focus or tap. The overview modal and In brief are retired. Show process remains the detailed route. No standalone case-study URLs exist. Keep approved facts and provisional outlines separate.

The contact sentence uses two opposing word tracks with a 3.1s beat. Shape a product, tell a story and build a website select existing prototype, film and web choices. Visual identity remains available separately. Keep all four choices, pause, reduced motion, Back, Next and the visitor-sent email draft. No dependencies, publication or sync.

Local scans covered both directions of both project pairs and the skills stops at 320×800, 390×844, 400×475, 749×901, 768×1024, 1024×768 and 1440×900. Short split view uses stacked sections. Remaining content requirements are unchanged.

### Earlier notes

### Local Web Design Guidelines follow-up

The HTML served at 4173 includes a horizontally scrollable timeline up to 900px with 13px labels and 44px minimum targets. Its active label follows the reading area independently of dot movement. Layout measurements are cached and invalidated on resize. Pinned slides are inert around the rotation midpoint so fading controls cannot intercept clicks or focus. Short screens and reduced motion retain the stacked fallback.

What I bring uses semantic lists and shorter descriptions. Experience and project placeholders use visitor-facing copy. Still request dates, responsibilities, deliverables and approved photos, real AI examples and hackathon artifacts before publishing any case studies. Contact supports autofill, inline errors and focus on the first invalid field. The visitor sends the mailto draft manually.

Both project transitions were scanned forwards and backwards at 320×800, 400×475 (stacked), 390×844, 768×1024 and 1440×900. No headline/image intersections or document overflow detected. Checked Skills and Experience anchors, opening both dialogs, invalid contact focus, Back/Next retention and draft encoding. No email sent. No remote sync. Earlier notes below describe previous passes.

### Current local pass · capabilities, experience and selected work

Start at http://127.0.0.1:4173/#skills in the original editorial workspace. This HTML and its sibling notes are the local working copy. Avoid overwriting them with the older ns03 wireframes. No sync or launch. Preserve these changes before reconciling with GitHub.

What I bring uses the supplied introduction and three descriptions. Nishant clarified that system designing means service design. Keep the capability text visible and the tool names secondary. MorphingText is exploratory only. The green section grows with the text. The portrait enters from the right and sticks alongside the text above 639px. Phones stack the portrait below. What I have done follows, then Selected work. The eight timeline stops use #hello, #beliefs, #skills, #experience, #project-1 through #project-3 and #contact. About links to #beliefs. Work retains #work.

### Material Nishant will supply later

- SYQI internship in motion graphics and contribution to a Red Bull photoshoot are confirmed. For each, collect dates, precise role, responsibilities, deliverables, approved images, credits, captions and usage rights. Do not infer employment by Red Bull.
- Unplug remains first. Use the current evidence map above for its team of five, owner research and prototype tests.
- AI usage skill and career platform are working labels. Both drawers contain outline questions and empty artifact slots. Get final names, dates, collaborators, personal role, decisions, artifacts, learning, open questions and evidence before finalizing chapters or claiming outcomes.
- AI usage skill needs an actual usage problem, verbatim instruction, response, revision and rationale. Remove sensitive material before displaying examples.
- Career platform needs the hackathon brief, graduate context, actual options and decision flow, original sketches or screens and what was built.
- Veda and Trace remain in the HTML archive comment and prior notes. Keep their evidence separate. The second and third personal beliefs stand alone until links are supported.

### Latest checks

The local scan checked both project pairs forwards and backwards at one-percent intervals at 17 viewport sizes. A wrapped career title at 320 × 800 required shared header heights. After correction no image/headline overlap or page overflow appeared. Minimum sampled clearance about 5px. Checked mobile and desktop navigation, partial and complete portrait entry, keyboard project focus, process drawer, Escape and return focus, and simulated reduced motion. Real devices remain untested.

### Previous local pass · editorial review

Local HTML supersedes the visual treatment at 88de6fe. No sync or launch. Start at #hello and review the type-only hero, About landing at #beliefs, and right-to-left Skills entry. Skills holds the sole temporary portrait. Verify the 420ms Show process slide via Close, Escape and the backdrop. The native dialog stays open through dismissal to keep focus and scroll locked. Ask Nishant about the scroll pace and pale green accent. The larger type and new frames supersede earlier size specifications. Keep the historic eye off the page. The embedded Latin WOFF2 fonts and their OFL notices are in the local-fonts style element. No installer required.

Current pass checked desktop and phone layouts, About, portrait travel, overview to drawer, Close and Escape. The previous pass checked contact Next and Back without sending mail. Ran the local rotation fixture with font readiness for both pairs in both directions across 17 sizes. No visible image/headline intersections, including 749 × 901. Smallest measured gap about 7.7px. Simulated the reduced-motion branches using the existing local fixture. Still review on physical devices. Older measurements below refer to the previous revision.

**Resume with Wireframe 04.** Review the refined rotation and email draft with Nishant. Social links and approved media are pending. Read [PROJECT_BRIEF.md](PROJECT_BRIEF.md) and [WIREFRAME.md](WIREFRAME.md) first. For a fresh chat see [CODEX_START_PROMPT.md](CODEX_START_PROMPT.md). This earlier private review phase has ended. No publication, permission changes or deployment are authorised.

### Setup

Open [portfolio-wireframe.html](portfolio-wireframe.html) directly. It contains all page markup, native CSS and JavaScript. No build, external assets, network dependency or installation is needed. The local preview is http://127.0.0.1:4173/ while the helper runs. If needed, run `node work/serve-wireframe.cjs` from the local workspace with the already installed Node runtime. The helper is local only. The browser may require a refresh after an edit.

Use [ThakurNishantSInha/my-portfolio](https://github.com/ThakurNishantSInha/my-portfolio), branch **main**. Check the latest head before editing. Earlier [HTML](https://github.com/ThakurNishantSInha/my-portfolio/commit/4ba59b534ab904b13115c51c57179d73d953e808) and [notes](https://github.com/ThakurNishantSInha/my-portfolio/commit/caec6b0969cdc73310753e6ca0cc950c7258edad) are historical baselines before this update. GitHub displays source. Download the latest HTML to run it or use an authorised Git client.

~~~sh
git clone https://github.com/ThakurNishantSInha/my-portfolio.git
cd my-portfolio
git status
git log -5 --oneline
~~~

If a checkout exists, inspect the branch and local changes first. The original workspace had no Git metadata and used signed-in GitHub browser editing. Browser sign-in does not establish CLI access. Keep work/ test helpers, backups, downloads and account data out of commits. Ask before downloading or installing software or dependencies. Never change browser security settings to test a flow.

### First review with Nishant

Start at Unplug using the timeline. Scroll forward and back through the AI usage skill and career platform, watching the covers, headlines and marker. Open Show process, reach step four, close it and verify the same project remains in view. Ask about the pace and how much of the background should remain visible. Keep the lineup provisional until Nishant revisits selection.

### Milestones

1. Standalone wireframe with three projects, quick overviews and a timeline.
2. Fixed About-first navigation, linked principles and three provisional cases.
3. More space, experimental blush contact and the original [Creator MCP eye export](perspective.json). Creator was authenticated in the previous local session. Consult [MOTION_TOOLKIT.md](MOTION_TOOLKIT.md) and verify availability before reuse. Never commit sign-in links or secrets.
4. Scroll-linked rotation, a single labeled timeline, process drawer, skill and social placeholders and neutral contact flow. The eye was removed by request. Preserve perspective.json unchanged and off the page.

Wireframe 04 follow-ups include compact work spacing, a responsive Work landing, rounded overview corners, a single visible set of rotating copy, and a visitor-controlled mailto draft. The current pass refines timing, contrast, feedback and dialogs and fixes a narrow-screen image collision. No new runtime or library was added.

### Where to edit

- Search for stories, chapters and principlesCopy to edit the case summaries, belief links, overview and twelve photo slots. Three projects are assumed in the anchor and timeline logic.
- layout chooses the pinned or stacked presentation. updateTimeline syncs the label and cursor. rotateProjects uses scroll-based angles and staggered offsets. The active copy fades through the midpoint. In a single column the projected face dimensions are contained during turns. Leave rest dimensions, rotation angles, spacing and the desktop arrangement intact.
- Covers and In brief open the rounded overview. Both the overview and the project offer Show process. Its native panel spans 50vw on desktop and 94vw up to 900px wide.
- showProcess and readProgress control the native drawer and step counter. Preserve Escape, backdrop dismissal, focus restoration and the overview-to-drawer handoff.
- updateDraft encodes the need, name, email and optional message. The destination is nishantsinha2406@gmail.com. Keep the browser link inactive until required fields are valid. Never activate the mail client during automated checks. Back retains the choice and entries for the current page session.
- Socials await supplied values. Keep all current placeholders. No external social URLs have been supplied.

### Verification

- Checked the local browser at desktop and mobile sizes. Work landed around y=119 at 1300 × 576 and y=79 at 390 × 844 and 320 × 576. Verified belief links, timeline navigation, overview via cover and In brief, drawer through step four, Escape, close button, stationary background and keyboard focus return.
- Reproduced the user’s persistent frame in the in-app browser at 749 × 901 CSS pixels, scrollY 1976, about 39% from Unplug to Veda. The Veda face ended near y=349 and the visible Unplug title began near y=333. After correction the edge was near y=322 and title near y=339 at the same angle, leaving 17px clear.
- Measured both project pairs in both directions at one-percent intervals across 17 sizes. No intersection between visible headline and image bounds after correction. The 400 × 475 viewport uses stacked content. The smallest sampled clearance was about 7px. For local regression checks the optional work/scan-both.cjs serves a same-origin test page on loopback port 4193. Open / and /?second=1 while it runs. This fixture directly advances the existing page renderer for deterministic sampling.
- Simulated reduced motion in an isolated local test page using the same reduced CSS/JS branches. Checked stacked presentation, static current marker, instant dialogs and contact. The device preference was untouched. This was not an OS setting test or a cross-browser accessibility audit.
- Confirmed invalid email produces no draft URL. Checked Back, Next, changed selection and decoded special characters, Unicode and newlines without opening a mail app. No email was sent. Default mail app behavior remains untested.

After edits, check direct anchors, both scroll directions, all three projects, drawer counter reset, backdrop, Escape, focus return, fixed bars, short screens and touch input. There is no tracked automated suite, cross-browser sign-off or formal accessibility audit.

### Next review

Review the motion with Nishant. Confirm audience, personal contribution and launch projects before finalising copy. Obtain social links and approved images. Check Veda’s date discrepancy (2026 index versus 2025 case). See [positioning](POSITIONING_EXPLORATION.md) and [review](PORTFOLIO_REVIEW.md). Only the central headline is approved copy. Beliefs, bio and case summaries remain drafts. The [old portfolio](https://bynishant.framer.media/) review covered the homepage, About, index and six written cases. Alternatives include What Am I?, DesignUp and Wipro. Red Bull had only an index entry. Films, motion execution, Figma files and the full Wipro pitch still need review if selected. Do not infer outcomes. Test real devices, browser compatibility, zoom, touch and reduced-motion preferences before production.

Gather the portrait, covers, twelve process artifacts, captions, alt text, source credits and publication permissions. Verify individual contributions for the active projects and evidence of testing. Agree on final typography, palette, accessibility, performance, scope, production stack, hosting, domain, budget and launch schedule.

When authorised, commit meaningful changes with related assets and documentation. Maintain the brief and handoff, record validation and limitations, and verify the resulting files on main.
