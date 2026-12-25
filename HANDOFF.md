# Agent handoff · Wireframe 04

**Resume with Wireframe 04.** Review the refined rotation, email draft and restrained hover button treatment with Nishant. Real skills and social links are pending. Read [PROJECT_BRIEF.md](PROJECT_BRIEF.md) and [WIREFRAME.md](WIREFRAME.md) first. For a fresh chat see [CODEX_START_PROMPT.md](CODEX_START_PROMPT.md). The repository is public and the homepage is deployed at https://nishantis.me/. Nishant has given a standing instruction to implement requested portfolio changes on GitHub and deploy them to the live site. Do not make or publish unrelated changes.

## Setup

Open [portfolio-wireframe.html](portfolio-wireframe.html) directly. It contains all page markup, native CSS and JavaScript. No build, external assets, network dependency or installation is needed. The local preview is http://127.0.0.1:4173/ while the helper runs. If needed, run `node work/serve-wireframe.cjs` from the local workspace with the already installed Node runtime. The helper is local only. The browser may require a refresh after an edit.

Use [ThakurNishantSInha/my-portfolio](https://github.com/ThakurNishantSInha/my-portfolio), branch **main**. Check the latest head before editing. Earlier [HTML](https://github.com/ThakurNishantSInha/my-portfolio/commit/4ba59b534ab904b13115c51c57179d73d953e808) and [notes](https://github.com/ThakurNishantSInha/my-portfolio/commit/caec6b0969cdc73310753e6ca0cc950c7258edad) are historical baselines before this update. GitHub displays source. Download the latest HTML to run it or use an authorised Git client.

~~~sh
git clone https://github.com/ThakurNishantSInha/my-portfolio.git
cd my-portfolio
git status
git log -5 --oneline
~~~

If a checkout exists, inspect the branch and local changes first. The original workspace had no Git metadata and used signed-in GitHub browser editing. Browser sign-in does not establish CLI access. Keep work/ test helpers, backups, downloads and account data out of commits. Ask before downloading or installing software or dependencies. Never change browser security settings to test a flow.

## First review with Nishant

Start at Unplug using the timeline. Scroll forward and back through Veda and Trace, watching the covers, headlines and marker. Open Show process, reach step four, close it and verify the same project remains in view. Ask about the pace and how much of the background should remain visible. Keep the lineup provisional until Nishant revisits selection.

## Milestones

1. Standalone wireframe with three projects, quick overviews and a timeline.
2. Fixed About-first navigation, linked principles and three provisional cases.
3. More space, experimental blush contact and the original [Creator MCP eye export](perspective.json). Creator was authenticated in the previous local session. Consult [MOTION_TOOLKIT.md](MOTION_TOOLKIT.md) and verify availability before reuse. Never commit sign-in links or secrets.
4. Scroll-linked rotation, a single labeled timeline, process drawer, skill and social placeholders and neutral contact flow. The eye was removed by request. Preserve perspective.json unchanged and off the page.

Wireframe 04 follow-ups include compact work spacing, a responsive Work landing, 22px overview corners, a single visible set of rotating copy, and a visitor-controlled mailto draft. The current pass refines timing, contrast, feedback and dialogs and fixes a narrow-screen image collision. No new runtime or library was added.

## Where to edit

- Search for stories, captions and steps to edit the case summaries, belief links, overview and twelve photo slots. Three projects are assumed in the anchor and timeline logic.
- layout chooses the pinned or stacked presentation. updateTimeline syncs the label and cursor. rotateProjects uses scroll-based angles and staggered offsets. The active copy fades through the midpoint. In a single column the projected face dimensions are contained during turns. Leave rest dimensions, rotation angles, spacing and the desktop arrangement intact.
- Covers and In brief open the rounded overview. Both the overview and the project offer Show process. Its native panel spans 50vw on desktop and 94vw up to 900px wide.
- showProcess and readProgress control the native drawer and step counter. Preserve Escape, backdrop dismissal, focus restoration and the overview-to-drawer handoff.
- In the current root `index.html`, `.hover-fill` adds the expanding-dot and incoming-label hover treatment to project Show process buttons, the overview Show process button and the contact Next button. It runs only when reduced motion is not requested, also responds to keyboard focus, and leaves native button behavior intact. This is a local, uncommitted change and is not live yet. `portfolio-wireframe.html` is not the deployed homepage and has not been updated with this treatment.
- updateDraft encodes the need, name, email and optional message. The destination is nishantsinha2406@gmail.com. Keep the browser link inactive until required fields are valid. Never activate the mail client during automated checks. Back retains the choice and entries for the current page session.
- Skills and Socials await supplied values. Keep all current placeholders. No external social URLs have been supplied.

## Verification

- Checked the local browser at desktop and mobile sizes. Work landed around y=119 at 1300 × 576 and y=79 at 390 × 844 and 320 × 576. Verified belief links, timeline navigation, overview via cover and In brief, drawer through step four, Escape, close button, stationary background and keyboard focus return.
- Reproduced the user’s persistent frame in the in-app browser at 749 × 901 CSS pixels, scrollY 1976, about 39% from Unplug to Veda. The Veda face ended near y=349 and the visible Unplug title began near y=333. After correction the edge was near y=322 and title near y=339 at the same angle, leaving 17px clear.
- Measured both project pairs in both directions at one-percent intervals across 17 sizes. No intersection between visible headline and image bounds after correction. The 400 × 475 viewport uses stacked content. The smallest sampled clearance was about 7px. For local regression checks the optional work/scan-both.cjs serves a same-origin test page on loopback port 4193. Open / and /?second=1 while it runs. This fixture directly advances the existing page renderer for deterministic sampling.
- Simulated reduced motion in an isolated local test page using the same reduced CSS/JS branches. Checked stacked presentation, static current marker, instant dialogs and contact. The device preference was untouched. This was not an OS setting test or a cross-browser accessibility audit.
- Confirmed invalid email produces no draft URL. Checked Back, Next, changed selection and decoded special characters, Unicode and newlines without opening a mail app. No email was sent. Default mail app behavior remains untested.

After edits, check direct anchors, both scroll directions, all three projects, drawer counter reset, backdrop, Escape, focus return, fixed bars, short screens and touch input. There is no tracked automated suite, cross-browser sign-off or formal accessibility audit.

## Next review

Review the motion with Nishant. Confirm audience, personal contribution and launch projects before finalising copy. Obtain verified skills, social links and approved images. Check Veda’s date discrepancy (2026 index versus 2025 case). See [positioning](POSITIONING_EXPLORATION.md) and [review](PORTFOLIO_REVIEW.md). Only the central headline is approved copy. Beliefs, bio and case summaries remain drafts. The [old portfolio](https://bynishant.framer.media/) review covered the homepage, About, index and six written cases. Alternatives include What Am I?, DesignUp and Wipro. Red Bull had only an index entry. Films, motion execution, Figma files and the full Wipro pitch still need review if selected. Do not infer outcomes. Test real devices, browser compatibility, zoom, touch and reduced-motion preferences before production.

Gather the portrait, covers, twelve process artifacts, captions, alt text, source credits and publication permissions. Verify individual contributions for Unplug and Veda and evidence of testing. Agree on final typography, palette, accessibility, performance, scope, production stack, hosting, domain, budget and launch schedule.

The repository is public and GitHub Pages serves the root `index.html` at https://nishantis.me/. Keep credentials and private material out of version control. Implement and deploy portfolio changes Nishant requests. Maintain the brief and handoff, record validation and limitations, and verify the resulting files on main.
