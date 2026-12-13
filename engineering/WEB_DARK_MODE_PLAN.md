# Tailpoint web dark mode

Draft · 2026-12-13

**Feasible.** A theme switch is straightforward. The main effort is migrating screens that use fixed colors and verifying the canvas, editors, charts, and overlays. Estimate **17–29 engineering days** for one engineer, including QA.

**Scope and assumptions.** The web app includes responsive layouts, workspace routes, account settings, sign-in, and public pages. Assume “per user” means the preference follows the signed-in account across devices. Signed-out visitors default to **System**. The audit used the local `track-a-project` working tree based on `0c36c58`. Backend files were inspected for account settings and email only.

## 1. Styling audit

- **Foundation.** Tailwind uses class-based dark mode. `app/styles/globals.css` defines 24 `.dark` variable overrides, including foreground, surface, input, focus, and chart colors. `tailwind.config.js` exposes them as semantic utilities and also defines a fixed palette. Radix wrappers under `components/ui/` use the tokens most consistently. Some CSS variables, including `--card-background` and `--border2`, have light definitions only.
- **Feature screens.** Tailwind utilities and arbitrary colors dominate. `app/styles/globals.css`, `app/styles/navbar.css`, and feature stylesheets also contain literals. `app/styles/Error.module.css` is a CSS module. `DocumentEditorWorkspace.tsx` embeds CSS in a `<style>` block. Chart options and note colors use JS objects and inline styles. Web uses Tailwind rather than NativeWind.
- **Theme plumbing.** `next-themes` is installed and referenced by `components/ui/sonner.tsx`. `app/layout.tsx` and `app/Providers.tsx` currently mount the default Chakra theme and separate Sonner and react-hot-toast instances. The audit found zero `dark:` utilities, an app-wide theme provider is absent, and the existing Account Settings Preferences tab serves notifications.

Counts are approximate occurrences across 475 tracked JS, TS, JSX, TSX, and CSS files under `app/` and `components/`. They count hex and numeric RGB/HSL literals, fixed Tailwind classes, and semantic color utilities or CSS variable reads. They exclude central palette declarations, assets, generated code, and runtime data.

| Location in `track-a-project` | Literals | Fixed classes | Token refs |
| --- | ---: | ---: | ---: |
| Web source total | 3,560 | 4,440 | 220 |
| `components/ui/` | 0 | 8 | 142 |
| `app/styles/globals.css` | 82 | 0 | 3 |
| `app/[orgSlug]/(dashboard)/projects/[slug]/redesign/` | 980 | 430 | 0 |
| `app/[orgSlug]/(dashboard)/chat/page.tsx` | 53 | 213 | 0 |
| `app/[orgSlug]/(dashboard)/documents/_components/DocumentEditorWorkspace.tsx` | 31 | 107 | 0 |
| `app/[orgSlug]/(dashboard)/notes/NotesClient.tsx` | 30 | 111 | 1 |
| `app/components/LandingPageLayout/LandingPageSections.tsx` | 179 | 63 | 0 |

## 2. Feasibility by web surface

| Surface | Rating | Evidence and risk |
| --- | --- | --- |
| Shared controls and account settings | Easy | Tokenized buttons, inputs, and popovers already exist. `app/components/account/AccountSettingsView.tsx` provides a place for Appearance. Account persistence needs a backend field and authenticated update. |
| Dashboard, projects, board, chat, and reports | Hard | Fixed surfaces, gradients, borders, and statuses appear throughout the routes. Migrate the shell first, then Board/List and Project Messages. Keep user-defined status colors readable with safe containers and labels. |
| Charts | Moderate | `app/components/Charts/ProjectActivityChart.tsx` hardcodes `foreColor`, series, and axis colors. The project `ActivityTrendChart.tsx` and dashboard heatmap use fixed colors in their markup. Adapt axes, grids, legends, tooltips, and series. |
| Whiteboards | Hard | `app/components/Whiteboard/CollaborativeWhiteboard.tsx` forces Excalidraw light mode and reads or persists scene backgrounds. Give the widget the resolved theme while preserving scene data, collaborators’ views, thumbnails, and exports. |
| Documents, notes, and composers | Hard | Tiptap/ProseMirror uses fixed placeholder, quote, and code colors. `NotesClient.tsx` persists note colors. Theme the chrome, editing, and read views while preserving authored colors and content. |
| Public pages, auth, logos, and images | Moderate | The landing page uses its own fixed palette. `public/images/logo.svg` has dark fills and `logo-white.svg` contains a mix of fills. Test approved variants on both backgrounds and keep brand assets, illustrations, and user uploads faithful. |
| Third-party and portaled UI | Moderate | Chakra, MUI dialogs, React Select, emoji pickers, toasts, and Radix overlays use different defaults or explicit themes. Feed them the same resolved mode and test open overlays during a switch. |

Email clients control their own dark rendering. Backend `src/utils/mailing/mailing.service.ts` styles account and notification emails inline. `src/ai/meeting-recap-email.service.ts` builds plain HTML and text. Spot-check client auto-darkening independently of the web rollout.

## 3. Approach and constraints

1. **Start with semantic tokens.** Keep existing light roles, add missing dark roles for raised surfaces, status fills and text, focus, overlays, and charts. Reuse the shared controls. Preserve logo artwork and confirm the web brand anchors before changing interaction colors. The existing web teal `#008080` and project green `#0B6E4F` are observed values. The mobile palette is a design reference pending web approval. [Mobile palette](../product/mobile/MOBILE_APP_PRD.md#initial-design-tokens)
2. **Use one account preference.** Store `light`, `dark`, or `system` on the authenticated user and return it in the existing profile/bootstrap path. Add an **Appearance** control to Account Settings. Use `next-themes` to resolve System live and set the document class and `color-scheme`. Treat browser storage as an account-scoped first-paint cache. Reconcile with the server and reset the cache on logout or account change. Workspace switches keep the account preference.
3. **Resolve before the first paint.** Apply a cached mode before paint and seed it through authenticated bootstrap. On an uncached sign-in, hold the workspace in a neutral loading state until its preference is known. Scope request-specific cookie reads to dynamic account routes to preserve static public rendering. Use hydration-safe markup and verify the initializer under the deployed CSP if configured. [Next.js caching](https://nextjs.org/docs/15/app/guides/caching) · [next-themes App Router guidance](https://github.com/pacocoursey/next-themes/blob/main/next-themes/README.md#with-app)
4. **Check contrast in both palettes.** Target WCAG AA at 4.5:1 for normal text and 3:1 for large text and required UI indicators. The board’s `#829AB1` empty-lane text against white is about 2.9:1. Check blended colors, focus, chart legends, and status labels. [Text contrast](https://www.w3.org/TR/WCAG22/#contrast-minimum) · [Non-text contrast](https://www.w3.org/TR/WCAG22/#non-text-contrast)

## 4. Delivery and verification

| Phase | Effort | Deliverable |
| --- | ---: | --- |
| 1. Foundation | 3–5 days | Approve tokens, add preference and first-paint handling, prove Chakra/Radix adapters, and spike Excalidraw and Tiptap. |
| 2. Core workspace | 5–8 days | Migrate the shell, dashboard, common overlays, and Project Board/List/Messages. Use these for the first internal pilot. |
| 3. Complex and remaining routes | 6–10 days | Migrate whiteboards, editors, notes, charts, chat, reports, and remaining account, auth, and public routes. Validate assets and third-party widgets. |
| 4. Regression and rollout | 3–6 days | Add both-theme visual baselines and accessibility checks, fix remaining route issues, then expose the setting to all users. |

- **Theme behavior.** Exercise all three modes on production builds, slow reloads, fresh sign-in on another browser, live OS changes, account switching, and failed saves. Inspect the first frame and hydration logs.
- **Visual and accessibility.** Capture desktop and mobile screenshots in both themes across key routes, open dialogs and menus, loading and error states. Run axe and manually check contrast on gradients and canvases, focus rings, keyboard operation, and status cues.
- **Feature QA.** Verify Board drag and scroll, meeting dialogs and toasts, chart hover and legends, canvas collaboration and export, rich-text editing and published views, saved note colors, and logo/attachment readability.
