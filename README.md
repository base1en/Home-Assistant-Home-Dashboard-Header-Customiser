[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.9%20%2B-blue.svg)](https://www.home-assistant.io/)

![Home Assistant Home Dashboard with custom header and shortcut icons](screenshot-home-dashboard.png)

# Home Assistant Home Dashboard Header Customiser

This module restores some control over the built-in Home Assistant Home Dashboard header by replacing the displayed "Overview" title with "Home" and adding configurable inline shortcut buttons to your most-used dashboards.

**Why it exists:**

The built-in Home Dashboard is automatically generated and has no normal header customisation options. Its title comes from Home Assistant's frontend localisation rather than a user-configurable dashboard setting. This module provides a small but useful workaround for users who want a cleaner, more functional landing page.

**Not an official Home Assistant feature.**

This project uses internal Home Assistant frontend DOM and shadow-root structures. These are not a supported Home Assistant extension API and may require updates after frontend changes – see [Upgrade risk and architectural trade-offs](#upgrade-risk-and-architectural-trade-offs).

Home Assistant is a trademark of the Home Assistant project; this project is not affiliated with or endorsed by it.

This module works on the author's Home Assistant installation and has been tested against the versions stated below. It does not currently have a formal release or versioning scheme. This may change as the project develops or if future compatibility changes make it necessary.

## Tested on

- Home Assistant Operating System 18.3 → 18.4, Core 2026.9.2 → 2026.12.4, Frontend 20260826.7 → 20261125.4.
- Because it targets internal frontend structure, it is version-sensitive; see [Upgrade risk](#upgrade-risk-and-architectural-trade-offs).

## Known issues

- **Brief original header during startup or reload:** On Home Assistant reload or system boot, the original Overview title may initially appear without the shortcut icons. The module needs the Home Dashboard panel and its frontend elements to exist before it can modify the header. It retries every 200ms, for up to 20 attempts (approximately four seconds). If the original header remains after Home Assistant has finished loading, refresh the page or switch to another view and return to the Home Dashboard – if both fail, close the relevant browser tab and reopen the landing page in a new one. This is a cosmetic startup/reload issue and does not affect the module once attached.

- **Stale browser cache:** After editing the JavaScript file, the browser may continue executing an older cached copy even when the file on the Home Assistant server has been updated. A normal browser hard-refresh may not resolve this. If it occurs, append or change a cache-busting query parameter on the module URL in `frontend.extra_module_url`, then restart Home Assistant. For example, change `/local/overview-title.js` to `/local/overview-title.js?v=20261216`. The version number is arbitrary; change it whenever you need to force the browser to request a fresh copy.

## What problem it solves

The built-in Home Dashboard (also known as "Overview", `/home`) has no normal user-editable dashboard configuration. Its header text comes from the frontend's `panel.home` locale string, which is why it reads "Overview" in English. It cannot be renamed through the normal dashboard editor, Home Assistant Builder (HAB) or YAML.

At the same time, the Home Dashboard is automatically configured and has no card slots. As far as I can determine, a `button-card` or similar cannot be placed into its header through Lovelace.

This module solves both problems by directly augmenting the native header: it visually replaces the title and injects native shortcut controls into the existing toolbar. No navbar-card, no card-mod, no Global Mod and no HACS dependency.

[Home Assistant Builder (HAB)](https://github.com/balloob/home-assistant-build-cli) is a CLI utility purpose-built for AI agents to manage Home Assistant configurations, built by Paulus Schoutsen.

## What it does

- Displays **"Home"** instead of "Overview" in the built-in Home Dashboard header. The underlying Home Assistant title and localisation are not changed. This can be localised for your language or changed to something else to suit your preference via the configuration block in the script. 
- Adds a row of **shortcut icon buttons** immediately to the right of the title, rendered as native `ha-icon-button` controls with `ha-icon` elements inside them.
- Shortcuts navigate using Home Assistant's own router semantics, so browser Back/Forward navigation continues to work without a page reload.
- The module is scoped **only** to the built-in Home Dashboard routes: `/`, `/home` and `/home/overview`. Home Dashboard sub-views and all other dashboards are left untouched.
- No absolute or fixed positioning is used. Home Assistant's existing header action items are left alone.

## Installation

1. Copy `overview-title.js` into your Home Assistant configuration's `www` folder: `config/www/overview-title.js`.

2. Load it app-wide via `frontend.extra_module_url` in `configuration.yaml`:

   ```yaml
   frontend:
     extra_module_url:
       - /local/overview-title.js
   ```

3. **Restart Home Assistant.** A restart is required because you are changing `frontend.extra_module_url`.

   After that, ordinary edits to the JavaScript normally need only a **browser hard-refresh** (Ctrl+F5 / Ctrl+Shift+R), not a Home Assistant restart. If the browser continues loading an older cached copy, use the cache-busting procedure described in [Known issues](#known-issues).

4. Navigate to `/home`: the header should display "Home" with your shortcut icons to its right.

> `extra_module_url` injects the script on every page, but the module only does anything on the Home Dashboard routes, so other dashboards are unaffected.

## Configuration

Open `overview-title.js` and edit the configuration block near the top. This is the only section you should normally need to change. The inline comments above the block explain the available settings.

```javascript
const HOME_TITLE = "Home";

const SHORTCUTS = [
  {
    icon: "mdi:power-plug",
    label: "Smart Plugs",
    path: "/smart-plugs",
  },
  {
    icon: "mdi:router-network",
    label: "Network Cupboard",
    path: "/network-cupboard",
  },
  {
    icon: "mdi:cctv",
    label: "Cameras",
    path: "/cameras-dash",
  },
];
```

**HOME_TITLE** – the dashboard title displayed in the header. Choose your own wording or language. Localised examples of "Home" are included in the inline comments.

The title is inserted directly into a CSS content property. Avoid quotation marks, backslashes and unusual Unicode characters. Standard accented characters are fine.

**icon** – an MDI icon name (see below).

**label** – short text used for the button's tooltip and `aria-label`.

**path** – the URL to navigate to (e.g. `/energy-meter`).

Home Assistant Builder (HAB) requires a hyphen in dashboard URL paths created through its dashboard-path workflow. Paths without one may be rejected as `invalid_format`. This is a HAB validation requirement, not a universal rule for all Home Assistant URLs.

The three entries above are example dashboards from the author's setup; replace them with your own paths. Add or remove entries freely – the button row grows to fit.

After editing, refresh the browser. A Home Assistant restart is not normally required for ordinary code changes. If the browser continues using an older copy, see [Known issues](#known-issues).

## Choosing MDI icons

Icons use [Material Design Icons](https://pictogrammers.com/library/mdi/) names in the form `mdi:<name>`:

- `mdi:cctv`, `mdi:power-plug`, `mdi:router-network`, `mdi:map`, `mdi:lightbulb`, ...

The name must exist in MDI or the icon renders blank. Verify a name in the Home Assistant icon picker or on the MDI site. Any MDI icon name supported by Home Assistant's `ha-icon` component should work here, as the buttons use the same component for icon rendering.

## How navigation works

The shortcut buttons use the same navigation sequence as Home Assistant's own frontend router:

1. `history.pushState(..., path)` – adds a browser history entry without reloading the document.
2. A `location-changed` event is dispatched – Home Assistant's router then swaps panels.

Because this is real `pushState` navigation rather than `location.href = ...`, the browser's Back/Forward buttons work and the page is not reloaded.

The module listens for `location-changed` and `popstate` events, so the override is reapplied or removed whenever the route changes.

## Route scope – important

The module's `SCOPED` gate allows **only**:

- `/` (bare root)
- `/home`
- `/home/overview`

Everything else – including Home Dashboard sub-views (`/home/areas-*`, `/home/media-players`, `/home/other-devices`, which render their own headers) – is intentionally left alone.

When you leave these routes, the module removes its injected CSS and shortcut container and disconnects its observer.

**Do not add `/lovelace*` routes to the scope.** On HA 2026.9+ `/lovelace/*` is a dead route; dashboards are top-level panels at their own URLs (e.g. `/smart-plugs`). The example shortcut paths above are direct dashboard URLs, not `/lovelace/...` URLs.

## How it works

The module locates the Home Dashboard panel through the current internal component structure, walking into open shadow roots and light DOM rather than depending on fixed intermediate nesting:

```text
document -> home-assistant -> partial-panel-resolver -> ha-panel-home
         -> hui-root -> hui-root shadowRoot
```

Inside the `hui-root` shadow root it:

- Hides the native `.main-title` text using `font-size: 0` and renders the configured title via `::before` on `.main-title`. `::before` is deliberate: the shortcut container is a real child of `.main-title`, and `::before` renders before its children. Using `::after` would place the icons before the displayed title.
- Appends an inline-flex shortcuts container into `.main-title`, so the buttons sit inline in the native toolbar between the title and existing action items. If `.main-title` cannot be found, it falls back to inserting the container before `.action-items` in the toolbar.
- Creates native `ha-icon-button` elements with `ha-icon` children. The `label` property supplies both the accessibility label and native tooltip.
- Arms a **scoped `MutationObserver` on the `hui-root` shadow root** (`childList` and `subtree`). If Home Assistant or Lit re-renders and removes the shortcut container, the observer attempts to restore it. The container is only populated when empty, preventing duplicate buttons.
- Detects when `hui-root` is recreated and moves its observer to the new shadow root.

The module uses a short polling mechanism to allow the Home Dashboard panel to mount before attempting to modify its header. It checks every 200 milliseconds, for a maximum of 20 attempts (approximately four seconds). If `hui-root` is not found, polling stops and a diagnostic message is written to the browser console.

It also retries following Home Assistant's `location-changed` event, browser `popstate` events and when the `ha-panel-home` custom element becomes available.

The module fails quietly: it does not throw user-facing errors or display notifications. Diagnostic information is logged using `console.debug`.

Icons are created as `ha-icon` elements inside `ha-icon-button`. In HA 2026.9.x, `ha-icon-button` exposes no `icon` property, so assigning an icon directly produces an empty button. The icon is therefore supplied as a child element instead.

## Upgrade risk and architectural trade-offs

- **`frontend.extra_module_url` is a supported configuration option for loading frontend modules.** This module uses that loading mechanism without modifying Home Assistant's installed frontend files.
- **Everything the module touches inside that hook is an internal implementation detail** – the `ha-panel-home` and `hui-root` components, their shadow roots, the `.toolbar`, `.main-title` and `.action-items` classes, and Lit's rendering behaviour.
- The MutationObserver protects against **runtime re-renders** (Lit updating the header and similar changes). It does **not** make the module immune to **future frontend restructuring**. If Home Assistant renames components, changes the shadow-root hierarchy, rewrites the header markup or changes how the title is rendered, the module may stop working and need updating.
- Re-verify after every Home Assistant frontend update.

## After a Home Assistant frontend update

1. Hard-refresh the browser on `/home` (Ctrl+F5 / Ctrl+Shift+R).
2. If the title or shortcuts are still missing, open the browser developer console.

   - **No `[home-dashboard-header] module loaded` message** – the script itself may not be loading. Check `extra_module_url` and the browser's network requests for the JavaScript file.
   - **`toolbar not found`** – the module found `hui-root`, but could not find the expected toolbar.
   - **`hui-root not found after 20 tries`** – the module could not locate the expected frontend component within its retry period.
   - **`injected ... buttons: 3` but nothing visible** – the module has attached the controls, but the frontend styling or markup may have changed.
3. Check the Home Assistant release notes for relevant frontend changes, bearing in mind that internal DOM changes may not be explicitly documented.

If the browser appears to be loading an older version of the module, use the cache-busting procedure in [Known issues](#known-issues).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Title not changed | Module not loaded, or route not in scope | Hard-refresh; verify URL in `extra_module_url`; confirm you are on `/home` |
| Shortcuts missing, title fine | Toolbar not found or shortcut container removed | Check browser console; refresh the page |
| Blank icon | MDI name does not exist | Correct the `icon` value |
| Brief "Overview" flash on load | Style applied slightly after first paint | Cosmetic; allow loading to finish |
| Nothing on other dashboards | By design | Route scope excludes everything but the Home Dashboard |
| Old version still appears after editing | Browser cache | Change the cache-busting query parameter and restart Home Assistant |

## Development

This project was developed with AI assistance on a live system, including documentation, code, code review, debugging and research into Home Assistant's frontend implementation.

The resulting code was developed and tested against the author's live Home Assistant installation using the [Home Assistant OpenCode integration](https://github.com/magnusoverli/opencode) and the MCP access it provides. The module does not require the use of any AI-related tooling or integrations to use.

Getting the DOM traversal and re-render handling working reliably took several hours and multiple iterations against the author's live Home Assistant installation.

The code was reviewed and tested by the author, and sanity-checked with a third-party LLM. OpenCode and its MCP access are **not required** to use this module.

AI assistance does not imply that the code is officially supported by, affiliated with or endorsed by Home Assistant.

## Works on my installation

This module works on the author's Home Assistant installation and is tested against the versions stated above. There is no guarantee it will work on other installations or future Home Assistant releases.

If it doesn't quite fit your setup, feel free to modify and adapt it under the terms of the MIT licence.

## Files

- `overview-title.js` – the module (self-contained, no dependencies)
- `README.md` – this file
- `CHANGELOG.md` – change log
- `screenshot-home-dashboard.png` – screenshot of header
- `LICENSE` – MIT

## Licence

MIT.
