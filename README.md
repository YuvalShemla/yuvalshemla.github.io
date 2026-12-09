# yuvalshemla.github.io

Personal site of Yuval Shemla. Plain HTML and CSS, served by GitHub Pages from the `main` branch. There is no build step: what is in this repository is what is served.

## Files

| Address | File | What it is |
| --- | --- | --- |
| `/` | `index.html` | Home page: research paragraph and papers |
| `/rapid` | `rapid/index.html` | Forwards to the RAPID paper |
| `/rapid/rapid.pdf` | `rapid/rapid.pdf` | The paper |
| | `style.css` | All styling; the colors are the four lines at the top |

## Rules

- **`/rapid` is a permanent address.** Other documents link to it. Never rename or delete the `rapid/` folder or its `index.html`.
- Link to `/rapid`, never to the PDF file. To publish a new version of the paper, replace `rapid/rapid.pdf` and keep the file name.

## Where `/rapid` leads

`rapid/index.html` forwards every visitor to the paper. The line that does it is the one after the `<!-- FORWARD:` comment:

```html
  <meta http-equiv="refresh" content="0; url=/rapid/rapid.pdf">
```

To forward to arXiv instead, change the address in that line to `https://arxiv.org/abs/NUMBER`.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.
