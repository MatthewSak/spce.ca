# spce.ca Static Web Experiment

**Matthew Sakhno · Engineering report**

## Objective

Build a one-page personal site while learning the division between HTML structure, stylesheet rules, and browser-side code. The repository captures an early static project, with presentation dependencies assembled in the page.

## File structure

| File | Role |
|---|---|
| `index.html` | Page structure, links, presentation assets, and script entry points. |
| `style.css` | Layout and visual rules. |
| `resources/jq.js` | Vendored browser library used by the original page. |
| `resources/title.js` | Client-side title behavior. |
| `resources/worker.js` | Client-side presentation logic. |

Markup can be inspected independently of the remote assets. The styling, script order, and dependency paths are useful as a record of how the original layout was assembled.

## Static verification

The two project-authored JavaScript files passed `node --check`. The current checkout contains the main page, its stylesheet, and all three committed browser scripts. The markup also names a local `resources/visualizer.js` path that is absent from the repository. Some optional presentation assets depend on external hosts.

A useful readiness check is to serve the checkout on a local static server with external requests disabled, then list which page elements render and which references fail. Compare that with the full source inventory before restoring a missing optional asset. No live rendering or third-party asset availability test was performed during this documentation pass.

[Project README](../README.md)
