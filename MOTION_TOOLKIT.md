# Animation tools and MCP options

Research checked against official product documentation during wireframe creation. Capabilities, plans, and client support may change. These are recommendations, not installed integrations or purchase commitments.

## Recommended starting point

For this portfolio, prioritize the scroll timeline, chapter transitions, and quick-overview interaction. Those are page behaviors implemented in code. A stock animation file cannot implement the page navigation itself.

Use one main animation approach when moving beyond this wireframe: GSAP ScrollTrigger for intricate pinned or scroll-synchronized storytelling, or Motion for a broader UI animation system. Select after agreeing the motion storyboard and stack; avoid adding both without a clear reason. LottieFiles is useful for supporting motion assets. Spline is optional if a specific 3D idea earns its place.

The current prototype uses plain HTML, CSS, and JavaScript and does not need any of these services.

## 1. Motion / Motion AI Kit — interface animation and timing

Website: https://motion.dev/

Use for project reveals, overview transitions, hover feedback, and tuned interface motion. Its official AI Kit provides a skill and MCP integration. Free features include current documentation and example metadata search. Motion+ adds features including the transition editor, spring generation, performance audits, and premium example source. Verify current access before relying on paid features.

Setup route: follow the official AI Kit guide and select the correct agent/client integration. The documented installer is `npx motion-ai`; support in a particular client should be verified before installation. Advanced MCP tools require Motion+ sign-in. No installer has been run for this project. The plugin-directory product called “Motion” for ad creative analytics is a different product from motion.dev.

Official sources:
- https://motion.dev/docs/ai-kit
- https://motion.dev/docs/ai-kit-install

## 2. LottieFiles — ready-made animations and custom lightweight motion

Website and stock animation collection: https://lottiefiles.com/free-animations

Useful for animated line illustrations, small graphic accents, icons, and other supporting assets. Choose any eventual stock piece for relevance to the design and record its author, original URL, license, modifications, and export in the repository before shipping. No stock assets have been downloaded or licensed yet.

Two different official MCP connections exist:

### Creator MCP: create and edit animation content

Server: `https://creator.mcp.lottiefiles.com/mcp`

An agent can create and refine animations, preview frames or playback where supported, and export. Specify a Lottie-compatible deliverable early; not all video effects are supported by the Lottie format. Requires a LottieFiles account and a client that supports remote HTTP MCP and OAuth. Account/plan limits apply.

Official sources:
- https://docs.lottiefiles.com/en/creator-mcp
- https://docs.lottiefiles.com/en/creator-mcp/quickstart

### Web MCP: work with account and workspace assets

Server: `https://mcp.lottiefiles.com/mcp`

Search, organize, and update accessible workspace/project data and obtain file CDN links. This is not the animation-content editor and does not directly download files. The public stock collection should not be assumed to be fully searchable through this workspace MCP. Use the website to browse stock if the connected tools do not expose that search.

Official sources:
- https://docs.lottiefiles.com/en/platform/mcp/connect
- https://help.lottiefiles.com/web-mcp/what-is-web-mcp

## 3. Spline — interactive 3D and visual scenes

Website: https://spline.design/

Use only if we choose a purposeful 3D concept, for example a small object that illustrates changing perspective. The official MCP can create and edit Spline scenes; export/embed and publishing are separate steps. Keep mobile loading and fallback behavior in the design plan.

Hosted MCP: `https://mcp.spline.design/mcp`

Requires Spline sign-in. Official documentation also describes a Spline plugin route for ChatGPT/Codex and a desktop-server route. The plugin search in this session did not return a Spline listing, so availability in this account is not confirmed. Use the official hosted-MCP setup in a client that supports it rather than assuming a plugin is already connected. Plan usage limits apply.

Official source: https://docs.spline.design/generate/spline-mcp-server

## 4. GSAP ScrollTrigger — best candidate for complex timeline choreography

Website/docs: https://gsap.com/docs/v3/Plugins/ScrollTrigger/

Supports scroll-triggered and scroll-synchronized animation, pinning, and timelines. Suitable for developing the Nesil-inspired chapter progression. It is a code library: we can integrate it directly without an MCP connection. This research does not claim a verified official GSAP MCP server. A library is not the same as a remote design service.

## Figma already available

Figma is installed in this session's plugin inventory. It can support layout and motion prototyping as a separate design phase. No Figma file has been created for this wireframe, and no animation tool has been newly connected.

## Connection status and handoff

- Recommendations researched; no new service connected, installed, purchased, or granted account access.
- Motion, LottieFiles, and Spline capabilities verified from official documentation; their actual tools are not available in this session yet.
- Custom MCP setup depends on the current client's features, account permissions, and successful sign-in. After setup, verify the actual tool list before promising asset editing or exports.
- Never store login tokens in the repository. Store source assets and license/source notes with exported deliverables; keep project visibility private unless the owner requests otherwise.
- Start with the wireframe review. Connect additional tools when their role in the approved design is clear.
