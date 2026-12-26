# Portfolio wireframe 04

## Current site and setup

The repository is public. GitHub Pages serves [nishantis.me](https://nishantis.me/) from the root index.html on main. Keep the domain, visibility and access settings unchanged. Treat pushes to main as publication. Check current user authorization before publishing. Never commit secrets, personal notes, browser storage or work/ test files.

Use index.html as the homepage and keep portfolio-wireframe.html identical. Both load the original PNGs from assets/unplug/ relative to the document. Open either file with its assets directory, or serve the repository root with a local static server. For example, with Python already installed run `python -m http.server 4174 --bind 127.0.0.1` and visit [the preview](http://127.0.0.1:4174/#project-1). No build or package install is needed. The earlier HTML-only preview on 4173 was a separate working copy with embedded PNGs. Do not overwrite the website with an older preview.

The reviewed local version replaces the former homepage. The existing expanding dot interaction on Show process is retained for mouse and keyboard, with reduced motion respected. The previous Next button was superseded by direct conversation prompts. Keep the original eye asset off the page. Guestbook messages stay in the visitor’s browser and cannot reach Nishant. Social links are pending. Experience details and the AI and career case studies still need approved content. Do not infer dates, results, or individual credit.


## Current Unplug update

Unplug is an operations and people management app by a team of five. The case asks what would help a shop owner truly switch off. Nishant contributed to research and design with a focus on UX ideation and coordination. Keep about 50 shop-owner responses, 12 interviews and testing with around 12 owners distinct. See HANDOFF.md for sources and export IDs. The cover opens a translucent six-image gallery with square corners. Show process presents research, synthesis, delegation and testing in four chapters with expandable evidence. The other projects remain provisional.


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

### Current editorial treatment

Use the CSS variables under Editorial scale and shared surfaces for colours, gutters, display and body sizes, and corners. The editorial object controls headline drift, exit range and portrait slide range. measureEditorial caches dimensions and paintEditorial shares the timeline animation frame. Short viewports allow extra reading space before the exit. Below 640px, the headline wraps naturally, the Skills portrait sits below the labels and the belief line moves alongside the statements. Reduced motion keeps the portrait visible and the projects stacked.

The standalone HTML embeds [Syne Medium](https://github.com/google/fonts/blob/main/ofl/syne/OFL.txt) and [DM Sans](https://github.com/google/fonts/blob/main/ofl/dmsans/OFL.txt) from Google Fonts with SIL OFL 1.1 notices. DM Sans replaces Aeonik because [CoType](https://cotypefoundry.com/licensing) lists separate web licensing. Keep both notices when distributing. Replace the Skills .study with the approved portrait later, retaining its parent frame. About targets #beliefs. The name still targets #hello. The process panel slides in and out from the right using --slide. dismissProcess waits for the transform to finish before closing the native dialog.

### Current brief and handoff

This section describes a previous review version. Read [the brief](PROJECT_BRIEF.md) and [the handoff](HANDOFF.md) alongside it. Open `portfolio-wireframe.html` in a modern browser. No installation, network, external fonts or build step required. The owner requested a fixed header, About before Work, smoother transitions, a Nesil Noble-inspired work section and beliefs connected to projects through CliftonStrengths.

### Current lineup

Unplug → AI usage skill → career platform. Preserve the last two as provisional outlines. Use the confirmation checklist in HANDOFF.md before drafting studies. The timeline locates the first project by hash. Shared project header heights keep covers aligned during rotation.

### Previous lineup and decisions

Keep the approved headline “I make things that help people see things differently.” The supporting introduction, beliefs and case summaries are drafts for review. The three example projects demonstrate the connections and can change. Keep image boxes until actual assets are selected.

- **Unplug / Restorative and Relator.** The concern is an owner’s confidence in the team while away.
- **Veda / Individualisation and Relator.** A pilgrimage is personal. Test where guidance is welcome and when it should recede.
- **Trace / Arranger and Futuristic.** Reorganising language, milestones and documentation suggests another way to experience coursework. Check whether students actually feel more ownership.

These are interpretations of the strengths, not evidence of outcomes. Let visitors encounter the design questions first. Confirm personal contributions to team projects before publishing. Consider testing a film or physical project in one slot to show range.

### Experience

Hello → What I Believe → What I bring → What I have done → Selected work → I need → Socials. The first belief links to Unplug in both directions. A fixed timeline tracks eight chapters. Project images and In brief open a dialog. Escape, Close and backdrop dismiss it. Show process opens a scrollable right-hand panel. Contact details stay on the page until the visitor explicitly opens a draft in their email app.

The work section borrows concise project storytelling from [Nesil Noble](https://nesilnoble.com/). Project images and text rotate in a stagger inspired by Awake. [Awake](https://www.awakeagency.dev/) inspired the contact selector and [Griflan](https://labs.griflan.com/) the short overviews. Motion uses native CSS and JavaScript with a stacked fallback and reduced-motion support. See MOTION_TOOLKIT.md for tools. Creator MCP requires local account authorization. Check connection before use. The earlier eye asset is retired and no longer loaded.

### Next session

Review beliefs in Nishant’s voice, compare the three examples with a more varied lineup, confirm audience and desired action, then review the motion and spacing. Check the header, links, dialog, timeline and motion on mobile and desktop after edits. Production implementation, final media and real-device mail app testing remain open.



### Revision 04 / current handoff

Scroll through the three projects. The image starts turning first, then the title, supporting copy and controls follow. The labeled timeline and moving dot share the same scroll position. The extra progress bar is gone. The chapter links and belief links go directly to the relevant project. Short viewports, oversized text and reduced motion use a readable stacked layout if the stage cannot fit or motion is disabled.

Show process opens an independent dialog on the right. It occupies half the desktop and most of the phone width. The page is dimmed and stays in place. Four steps connect down a line, with photo slots, text, a sticky counter and a progress indicator. Close with the button, Escape or the shaded area. In brief also leads to this panel.

The neutral contact section offers four specific needs. Next shows the selected need, required Name and Email, and an optional Message. Back retains the choice and entries. Open email draft builds an encoded mailto link to nishantsinha2406@gmail.com. The visitor must review and send it in their email app. The page has no automatic sending or storage. Social accounts are placeholders until Nishant provides them. The owner removed the eye from the design. The previous perspective.json export is historical only. No runtime library or network request is needed.

Next review transition timing and drawer width. Replace the twelve labelled photo boxes with approved process photos and captions. Confirm project choices and individual contributions. Keep the visitor-controlled email draft and do not add a booking calendar.

### Local motion and visual polish

Keep all placeholders until approved media is available. Secondary text uses a darker neutral. The eye file stays unchanged and off the page. Compact Work spacing and a responsive anchor offset keep Selected work below the fixed header. The overview retains its rounded 20px edges.

Use 180ms for small feedback and 420ms for entrances, with 55ms between contact options. Keep movement short and resolve reveals early. Focus takes priority over animation. Native dialogs use 260ms entry and 160ms exit when the browser supports discrete top-layer transitions. Other browsers retain native open and close behavior. With reduced motion, remove the reveals and rotating stage, use instant navigation and dialogs, and mark the active chapter without moving the cursor.

The two image faces rotate together while only one set of project copy is visible. In the single-column pinned view, scale the projected image faces and headline during rotation to keep them separate. Preserve angles, timing and at-rest dimensions. Check the Unplug-to-AI handoff at 39–50% in particular. See HANDOFF.md for the measured regression results.

Guidance consulted from Motion’s [accessibility](https://motion.dev/docs/react-accessibility), [performance](https://motion.dev/docs/performance) and [stagger](https://motion.dev/docs/stagger) documentation. No Motion package is bundled. Run locally for review. No deployment is authorised.
