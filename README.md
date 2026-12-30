# spce.ca web experiment

[Engineering portfolio](https://github.com/MatthewSak/engineering-portfolio)

An early one-page site I built while learning HTML, CSS, and JavaScript. It brings markup, page styling, and browser-side code together in a small static project.

| File | Role |
|---|---|
| [`index.html`](index.html) | Page markup and script entry point |
| [`style.css`](style.css) | Page styling |
| [`resources/`](resources/) | Supporting browser-side scripts |

Read [`index.html`](index.html) alongside [`style.css`](style.css) to see how the original layout and interactions were assembled. The project is preserved as an early web experiment. Some presentation assets reference external hosts.

## Page structure

```mermaid
flowchart LR
    Browser["Browser"] --> HTML["index.html"]
    HTML --> Content["Page sections and links"]
    HTML --> CSS["style.css"]
    HTML --> Scripts["Supporting scripts and assets"]
    Content --> Page["Rendered page"]
    CSS --> Page
    Scripts --> Page
```

The project uses a single static HTML entry point. The stylesheet and browser-side files supply the layout and interactions.

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [Report source (Markdown)](docs/engineering-report.md)
