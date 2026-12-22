# Portfolio wireframe 04

## Current brief and handoff

This is the current private review version. Read [the brief](PROJECT_BRIEF.md) and [the handoff](HANDOFF.md) alongside it. Open `portfolio-wireframe.html` in a modern browser. No installation, network, fonts, or build step required. The owner requested a fixed header, About before Work, smoother transitions, a Nesil Noble-inspired work section and beliefs connected to projects through CliftonStrengths.

## Story and decisions

Keep the approved headline “I make things that help people see things differently.” The supporting introduction, beliefs and case summaries are drafts for review. The three example projects demonstrate the connections and can change. Keep image boxes until actual assets are selected.

- **Unplug / Restorative and Relator.** The question behind scheduling breaks is trust. Ask whether the owner’s view could undermine the staff member’s ability to disconnect.
- **Veda / Individualisation and Relator.** A pilgrimage is personal. Test where guidance is welcome and when it should recede.
- **Trace / Arranger and Futuristic.** Reorganising language, milestones and documentation suggests another way to experience coursework. Check whether students actually feel more ownership.

These are interpretations of the strengths, not evidence of outcomes. Let visitors encounter the design questions first. Confirm personal contributions to team projects before publishing. Consider testing a film or physical project in one slot to show range.

## Experience

About → What I believe → Skills → Selected work → I need → Socials. Each belief links to its example. Each project links back to the belief. A fixed timeline tracks all six chapters. Project images and In brief open a dialog. Escape, Close and backdrop dismiss it. Show process opens a scrollable right-hand panel. Contact details stay on the page until the visitor explicitly opens a draft in their email app.

The work section borrows concise project storytelling from [Nesil Noble](https://nesilnoble.com/). Project images and text rotate in a stagger inspired by Awake. [Awake](https://www.awakeagency.dev/) inspired the contact selector and [Griflan](https://labs.griflan.com/) the short overviews. Motion uses native CSS and JavaScript with a stacked fallback and reduced-motion support. See MOTION_TOOLKIT.md for tools. Creator MCP requires local account authorization. Check connection before use. The earlier eye asset is retired and no longer loaded.

## Next session

Review beliefs in Nishant’s voice, compare the three examples with a more varied lineup, confirm audience and desired action, then review the motion and spacing. Check the header, links, dialog, timeline and motion on mobile and desktop after edits. Production implementation, final media and real-device mail app testing remain open.



## Revision 04 / current handoff

Scroll through the three projects. The image starts turning first, then the title, supporting copy and controls follow. The labeled timeline and moving dot share the same scroll position. The extra progress bar is gone. The chapter links and belief links go directly to the relevant project. Short viewports, oversized text and reduced motion use a readable stacked layout if the stage cannot fit or motion is disabled.

Show process opens an independent dialog on the right. It occupies half the desktop and most of the phone width. The page is dimmed and stays in place. Four steps connect down a line, with photo slots, text, a sticky counter and a progress indicator. Close with the button, Escape or the shaded area. In brief also leads to this panel.

The neutral contact section offers four specific needs. Next shows the selected need, required Name and Email, and an optional Message. Back retains the choice and entries. Open email draft builds an encoded mailto link to nishantsinha2406@gmail.com. The visitor must review and send it in their email app. The page has no automatic sending or storage. Skills and social accounts are placeholders until Nishant provides them. The owner removed the eye from the design. The previous perspective.json export is historical only. No runtime library or network request is needed.

Next review transition timing and drawer width. Replace the twelve labelled photo boxes with approved process photos and captions. Confirm project choices and individual contributions. Keep the visitor-controlled email draft and do not add a booking calendar.

## Local motion and visual polish

Keep the existing typography, neutral palette and all portrait, project and process placeholders. Secondary text uses a darker neutral. The eye file stays unchanged and off the page. Compact Work spacing and a responsive anchor offset keep Selected work below the fixed header. The overview retains its rounded 22px edges.

Use 180ms for small feedback and 420ms for entrances, with 55ms between contact options. Keep movement short and resolve reveals early. Focus takes priority over animation. Native dialogs use 260ms entry and 160ms exit when the browser supports discrete top-layer transitions. Other browsers retain native open and close behavior. With reduced motion, remove the reveals and rotating stage, use instant navigation and dialogs, and mark the active chapter without moving the cursor.

The two image faces rotate together while only one set of project copy is visible. In the single-column pinned view, scale the projected image faces and headline during rotation to keep them separate. Preserve angles, timing and at-rest dimensions. Check the Unplug-to-Veda handoff at 39–50% in particular. See HANDOFF.md for the measured regression results.

Guidance consulted from Motion’s [accessibility](https://motion.dev/docs/react-accessibility), [performance](https://motion.dev/docs/performance) and [stagger](https://motion.dev/docs/stagger) documentation. No Motion package is bundled. Run locally for review. No deployment is authorised.
