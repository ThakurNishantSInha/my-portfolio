# Agent handoff · Wireframe 04

**Resume with the project sequence and Show process panel.** Nishant last requested smoother transitions linked to the timeline, a half-page process panel over a shaded background and removal of the eye. All three are implemented. The next step is to review the experience with him. No feedback on revision 04 has been recorded yet. Production work has not started.

## Start here

1. Read [PROJECT_BRIEF.md](PROJECT_BRIEF.md) for the approved headline, broad designer identity, natural fit with everyday life, references and open decisions. Read [WIREFRAME.md](WIREFRAME.md) for the current interaction notes. This handoff supersedes earlier milestone instructions.
2. Use the private repository [ThakurNishantSInha/my-portfolio](https://github.com/ThakurNishantSInha/my-portfolio), branch **main**. The current [prototype commit](https://github.com/ThakurNishantSInha/my-portfolio/commit/0ab5950eeab958a2c4243ce812d5b0db0505af78) and [wireframe notes](https://github.com/ThakurNishantSInha/my-portfolio/commit/bc3eaec159009efc0ca0fcf6f5ce40d2319a9089) are the revision 04 baseline. Check for newer work before editing.
3. Download [portfolio-wireframe.html](portfolio-wireframe.html) and open it directly in a modern browser. GitHub displays the source. No install, build, API keys, fonts, external libraries or server are required. Alternatively, use an authenticated Git client.

~~~sh
git clone https://github.com/ThakurNishantSInha/my-portfolio.git
cd my-portfolio
git status
git log -5 --oneline
~~~

If a checkout already exists, inspect its branch and local changes first. Prior edits used the signed-in GitHub browser. Browser sign-in does not establish CLI access. The previous local preview at http://127.0.0.1:4173/#project-1 works only while its temporary helper runs. The helper is outside the repository. Use the tracked HTML as the portable source.

## First review with Nishant

Open the first project using the Unplug timeline link. Scroll forward and back through Veda and Trace, watching the image, headline and marker. Open Show process, scroll to step four, close it and check the same project is still in view. Ask how the pace feels and whether the panel shows enough of the project behind it. Keep the current examples until Nishant wants to revisit project selection.

## Where to edit

All markup, CSS and JavaScript live in the single HTML file. Search for the following names.

| Area | Location and behavior |
| --- | --- |
| Copy and examples | The stories array drives belief links, projects, quick overviews and step copy. The steps and captions arrays supply four step names and twelve labelled photo boxes. Keep indexes aligned. Three projects are assumed in the timeline, anchor IDs and scroll math. |
| Scroll sequence | layout measures space, selects pinned or stacked display and assigns anchor targets. updateTimeline drives image clipping, text movement, active project and marker. Preserve the stacked fallback for reduced motion or insufficient room. |
| Project summaries | The cover and In brief open the overview dialog. Its process button leads to the same panel as Show process. |
| Process panel | showProcess populates the drawer. readProgress updates the step counter, dots and progress line. The native dialog is 50vw on desktop and 94vw at widths up to 900px. The background is dimmed. The panel scrolls independently. |
| Contact | The full-width blush section contains four choices and a local message draft. No submission, storage or backend exists. Preserve the owner’s decision to remove the eye. |

## What changed

- **01** established the standalone wireframe, overview, timeline and local contact draft.
- **02** fixed the header with About before Work, added the beliefs and linked provisional projects.
- **03** expanded spacing and contact. LottieFiles Creator MCP was authenticated and used to export [perspective.json](perspective.json). This is now a historical asset. Authentication is local to the environment. Consult [MOTION_TOOLKIT.md](MOTION_TOOLKIT.md) and check access before future Creator work. Never commit secrets or temporary sign-in links.
- **04** retired the eye, synchronised scrolling with the project transitions and replaced the inline process expansion with the current dialog. The site uses native browser features and does not load the Lottie export.

## Verification and limits

Revision 04 was manually exercised on desktop and at 390 × 844. Checks covered the active timeline, forward and reverse project navigation, process opening, progression to step four, Escape and stationary page position while scrolling inside the panel. The narrow view had no horizontal overflow in the checked state. Earlier revisions exercised the overview and contact draft. There is no automated test suite, cross-browser sign-off or accessibility audit.

After edits, retest direct project links, both directions of the scroll transition, and all three projects. Test both paths into Show process, counter reset, close button, backdrop, Escape and keyboard focus return. Check reduced motion, short screens, zoom, resizing, touch scrolling and the local-only contact flow. Confirm the fixed bars do not obscure controls.

## Content and outstanding work

- The headline in the brief is approved. The supporting bio, beliefs and case narratives are drafts. See [POSITIONING_EXPLORATION.md](POSITIONING_EXPLORATION.md) and [PORTFOLIO_REVIEW.md](PORTFOLIO_REVIEW.md). Strengths are an interpretation aid. Do not infer tested outcomes or individual credit from the concepts.
- The [old portfolio](https://bynishant.framer.media/) review covered the homepage, About, index and six written cases. What Am I?, DesignUp and Wipro are alternatives alongside the three examples. Red Bull had only an index description. Films, motion execution, external Figma files and the full chair pitch still need review if selected.
- Confirm the audience, desired opportunity and primary action. Once Nishant is ready, confirm the lineup, personal contributions to Unplug and Veda, evidence of testing and the Veda date discrepancy (index 2026, case page 2025).
- Collect approved covers, portrait, twelve process photos or equivalent artifacts, captions, alt text, source credits and publication permissions. Retain placeholders until suitable material is available.
- Agree on typography, palette, motion, final content, accessibility, performance, contact delivery and project scope before choosing production tools, hosting, domain, budget and launch schedule.

## Continue responsibly

Keep the repository private. Commit meaningful changes with their assets and decisions. Update the brief for direction changes and this handoff for progress, setup, tests, limitations and next actions. Verify the saved files on main. No public deployment or external contact delivery is configured.
