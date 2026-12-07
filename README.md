<p align="center">
  <a href="https://lumantir.com"><img src="https://raw.githubusercontent.com/lumantir/.github/main/assets/olho.gif" width="88" alt="Lumantir"></a>
</p>

<h1 align="center">L U M A N T I R</h1>
<p align="center"><b>Live widget</b><br><sub>The world, live, on any website</sub></p>

<p align="center">
  A dark live card with the world's numbers for any website, blog or dashboard.<br>
  One line of HTML. No key, no sign-up, no build step.
</p>

<p align="center">
  <a href="https://lumantir.com"><img src="https://lumantir.com/badge/world-risk.svg" alt="World risk"></a>
  <a href="https://lumantir.com"><img src="https://lumantir.com/badge/ships-live.svg" alt="Ships live"></a>
  <a href="https://lumantir.com"><img src="https://lumantir.com/badge/conflicts.svg" alt="Countries in conflict"></a>
</p>

<p align="center"><sub><a href="#one-line">One line</a> &nbsp;·&nbsp; <a href="#types">Types</a> &nbsp;·&nbsp; <a href="#plain-iframe">Plain iframe</a> &nbsp;·&nbsp; <a href="https://lumantir.com">lumantir.com</a></sub></p>

---

## Preview

<p align="center"><img src="assets/preview.svg" width="440" alt="Preview of the Lumantir live widget"></p>
<p align="center"><sub>Preview with example numbers. On your page the card shows the live numbers.</sub></p>

## One line

```html
<script src="https://lumantir.com/widget.js" data-type="ships" async></script>
```

The card appears right where the tag is and refreshes by itself every 5 minutes.

## Types

| `data-type` | What it shows |
|---|---|
| `ships` | Ships live at sea, aircraft in the air and ships waiting at Hormuz |
| `risk` | World risk (0 to 10), countries in armed conflict and countries with the internet going down |
| `markets` | Bitcoin, gold and Brent oil, with the change of the day |
| `strait` | One strait or port: ships in the area, ships waiting and tankers. Pick it with `data-id` |

```html
<script src="https://lumantir.com/widget.js" data-type="risk" async></script>
<script src="https://lumantir.com/widget.js" data-type="markets" async></script>
<script src="https://lumantir.com/widget.js" data-type="strait" data-id="malacca" async></script>
```

Strait and port ids: `panama`, `malacca`, `bosphorus`, `rotterdam`, `antwerp`, `piraeus`, `singapore`, `los-angeles`,
`hormuz`, `suez` and every other id listed in [lumantir/badges](https://github.com/lumantir/badges#straits-and-ports).

## Several cards on one page

Load the script once and mark where each card goes:

```html
<div class="lumantir-widget" data-type="ships"></div>
<div class="lumantir-widget" data-type="strait" data-id="rotterdam"></div>
<script src="https://lumantir.com/widget.js" async></script>
```

## Plain iframe

No script allowed (Notion, some site builders, strict CSP)? Use the page directly:

```html
<iframe src="https://lumantir.com/embed/ships" title="Lumantir live" width="420" height="200"
        style="border:0;border-radius:18px" loading="lazy"></iframe>
```

| Page | Suggested height |
|---|---|
| `https://lumantir.com/embed/ships` | 200 px |
| `https://lumantir.com/embed/risk` | 200 px |
| `https://lumantir.com/embed/markets` | 200 px |
| `https://lumantir.com/embed/strait?id=panama` | 200 px |

## Options

| Attribute | Default | |
|---|---|---|
| `data-type` | `ships` | `ships`, `risk`, `markets` or `strait` |
| `data-id` | `panama` | strait or port, for `data-type="strait"` |
| `data-width` | `420` | maximum width in pixels (the card shrinks on small screens) |

## How it behaves

- **Light.** The card is a tiny HTML page with no scripts, no cookies, no trackers and no external fonts.
- **Live.** Numbers are recalculated every 5 minutes. A number that is still refreshing shows `updating…`, never a 0.
- **Branded.** Every card says "Live · Powered by Lumantir" and links to [lumantir.com](https://lumantir.com) in a new tab.

## Examples

Open the files in [`examples/`](examples/) in a browser:

- [`examples/one-line.html`](examples/one-line.html): the one-line script.
- [`examples/all-types.html`](examples/all-types.html): the four types on one page.
- [`examples/iframe.html`](examples/iframe.html): plain iframes, without the script.

## More from Lumantir

- [lumantir/badges](https://github.com/lumantir/badges): the same numbers as README badges.
- [lumantir/weekly-report-action](https://github.com/lumantir/weekly-report-action): a weekly `WORLD-RISK.md` in your repository.

<br>
<p align="center">
  <a href="https://lumantir.com"><img src="https://raw.githubusercontent.com/lumantir/claude-plugin/main/lumantir/.claude-plugin/icon.png" width="36" alt="Lumantir"></a><br>
  <sub><b>L U M A N T I R</b><br>The whole world, live · <a href="https://lumantir.com">lumantir.com</a></sub>
</p>
