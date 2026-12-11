<p align="center"><img src="docs/logo.svg" width="160" alt="Logo Mission Patch Panel"></p>

<h1 align="center">Mission Patch Panel</h1>

<p align="center">
  <b>The « mission badge » generator for every team.</b><br>
  A single standalone HTML page, no server and no account: open it, customise, export.<br>
  <i>Mission patch + patch panel: a mission patch, and a panel of templates for every team.</i>
</p>

<p align="center"><a href="https://d3fqon.github.io/Mission-Patch-Panel/"><b>▶️ Open the tool online</b></a></p>

<p align="center">
  <a href="https://d3fqon.github.io/Mission-Patch-Panel/"><img src="https://img.shields.io/badge/%E2%96%B6-GitHub_Pages-1b4fa0?logo=github" alt="GitHub Pages"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/d3fqon/Mission-Patch-Panel?color=blue" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/one_HTML_file-%E2%9C%93-informational" alt="one_HTML_file">
  <img src="https://img.shields.io/badge/no_server-%E2%9C%93-success" alt="no_server">
  <img src="https://img.shields.io/badge/languages-6-success" alt="6 languages">
  <img src="https://img.shields.io/badge/icons-~400-c9a227" alt="~400 icons">
  <a href="https://github.com/d3fqon/Mission-Patch-Panel"><img src="https://img.shields.io/github/stars/d3fqon/Mission-Patch-Panel?style=social" alt="stars"></a>
</p>

<p align="center"><sub><a href="README.md">🇬🇧 English</a> · <a href="README.fr.md">🇫🇷 Français</a> · <a href="README.es.md">🇪🇸 Español</a> · <a href="README.de.md">🇩🇪 Deutsch</a> · <a href="README.it.md">🇮🇹 Italiano</a> · <a href="README.pt-BR.md">🇧🇷 Português</a></sub></p>

<p align="center"><img src="docs/demo.gif" width="360" alt="Animated demo"></p>

## ✨ Features

- Editable **texts** (acronym and name), with fine size and position tweaks to re-centre by hand.
- **Shapes**: round, shield, pentagon, hexagon, octagon. In non-round shapes the inner window follows the shape.
- **Background of the central area**: starry, dawn, daytime, ocean, mountains, night city, desert, network, gradient (colours and direction of your choice), or **your own background** (SVG recommended, or PNG / JPG / WebP).
- **Three detailed scenes** (dish and satellite, zoomed Earth with racks, full globe), or up to three icons among nearly 400, for every trade: space, IT, industry, but also retail, finance, health, education, food, transport, nature, sport, office ([Phosphor](https://phosphoricons.com), [Material Symbols](https://fonts.google.com/icons)) or your own images. Each icon can follow the common colour or have its own, even a two-colour gradient.
- Frames around the sky (gear, round, star, hexagon, none), optional yellow outline, preset palettes or custom colours, shadows, textures, golden stars.
- Interface in **French, English, Spanish, German, Italian and Brazilian Portuguese**, picked from the browser's language (switchable at any time).
- **Exports**: SVG (named layers, editable in Inkscape or Illustrator), 10 cm PNG at 600 dpi, 1200 px PNG, 10 cm PDF, ZIP of everything. Each file states it was generated with Mission Patch Panel and carries an **invisible watermark** (hidden layer in the SVG, pixels in the PNG), found again by the **Check an image** button.
- Sharing by code or configuration file, personal presets, undo / redo.

> 🛰️ **Inspiration:** the idea was to borrow a little of the visual codes of NASA and CNES mission patches (round insignia, starry sky, metallic lettering). Independent project, not affiliated with these organisations, and their official logos are neither used nor reproduced.

## 🎨 Examples

Twenty badges made with the tool, for space and IT teams but also shops, finance, healthcare, training, kitchens, logistics, farms and sports clubs: different shapes, frames, colours, scenes and backgrounds. Editable SVGs are in [`docs/examples/`](docs/examples).

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/examples/ops-engrenage.png" width="170" alt="Example OPS"><br><sub>OPS</sub></td>
    <td align="center"><img src="docs/examples/terre-globe.png" width="170" alt="Example SAT"><br><sub>SAT</sub></td>
    <td align="center"><img src="docs/examples/globe-octogone.png" width="170" alt="Example GEO"><br><sub>GEO</sub></td>
    <td align="center"><img src="docs/examples/soc-bouclier.png" width="170" alt="Example SOC"><br><sub>SOC</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/net-hexagone.png" width="170" alt="Example NET"><br><sub>NET</sub></td>
    <td align="center"><img src="docs/examples/dev-pentagone.png" width="170" alt="Example DEV"><br><sub>DEV</sub></td>
    <td align="center"><img src="docs/examples/mnt-etoile.png" width="170" alt="Example MNT"><br><sub>MNT</sub></td>
    <td align="center"><img src="docs/examples/eco-ocean.png" width="170" alt="Example ECO"><br><sub>ECO</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/lab-desert.png" width="170" alt="Example LAB"><br><sub>LAB</sub></td>
    <td align="center"><img src="docs/examples/hr-jour.png" width="170" alt="Example HR"><br><sub>HR</sub></td>
    <td align="center"><img src="docs/examples/cloud-rond.png" width="170" alt="Example CLD"><br><sub>CLD</sub></td>
    <td align="center"><img src="docs/examples/lancement.png" width="170" alt="Example LCH"><br><sub>LCH</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/sales-ville.png" width="170" alt="Example SALES"><br><sub>SALES</sub></td>
    <td align="center"><img src="docs/examples/fin-hexagone.png" width="170" alt="Example FIN"><br><sub>FIN</sub></td>
    <td align="center"><img src="docs/examples/care-jour.png" width="170" alt="Example CARE"><br><sub>CARE</sub></td>
    <td align="center"><img src="docs/examples/edu-bouclier.png" width="170" alt="Example EDU"><br><sub>EDU</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/chef-etoile.png" width="170" alt="Example CHEF"><br><sub>CHEF</sub></td>
    <td align="center"><img src="docs/examples/log-pentagone.png" width="170" alt="Example LOG"><br><sub>LOG</sub></td>
    <td align="center"><img src="docs/examples/agri-montagnes.png" width="170" alt="Example AGRI"><br><sub>AGRI</sub></td>
    <td align="center"><img src="docs/examples/club-octogone.png" width="170" alt="Example CLUB"><br><sub>CLUB</sub></td>
  </tr>
</table>
</div>

> 🗣️ **A word on languages.** The author speaks French and mainly tests the French version. The other languages, in the tool and on this page, were **translated with the help of AI**: some wording may sound odd. Corrections from native speakers are welcome in an [issue](https://github.com/d3fqon/mission-patch-panel/issues/new).

## 🚀 Usage

Open `index.html` in a recent browser. No installation, no network: fonts are embedded and your settings stay in your browser.

> Provided as is, without warranty: not all features have been validated by hand, unexpected behaviour may remain.

## 🐞 A bug, an idea, a question?

Feedback is precious: open an [issue](https://github.com/d3fqon/mission-patch-panel/issues/new). A ⭐ on the repository is always welcome.

## ☕ Support the project

Mission Patch Panel is free and will stay free. Behind every badge are hours of testing, pixels nudged by a tenth of a millimetre and coffees (in moderation). If it served your team, a small gesture helps keep it alive.

> 🧵 A patch coming unstitched, a bug smaller than a 2 € coin? A 2 € coin is exactly what sews it back, even once a month.

<p align="center">
  <a href="https://github.com/sponsors/d3fqon"><b>💖 GitHub Sponsors</b></a> ·
  <a href="https://buymeacoffee.com/defqon"><b>☕ Buy Me a Coffee</b></a> ·
  <a href="https://www.paypal.com/donate/?hosted_button_id=C5ERRN9JH3QXN"><b>💳 PayPal</b></a>
</p>

<div align="center">
<table>
  <tr><th>Bitcoin</th><th>Ethereum</th><th>Litecoin</th></tr>
  <tr>
    <td><img src="docs/qr-bitcoin.svg" alt="Bitcoin QR code" width="150"></td>
    <td><img src="docs/qr-ethereum.svg" alt="Ethereum QR code" width="150"></td>
    <td><img src="docs/qr-litecoin.svg" alt="Litecoin QR code" width="150"></td>
  </tr>
</table>
</div>

- **Bitcoin**: `bc1qx6p8rsvcfa3hp4z0y6qw6vfalyfz0lladenwvw`
- **Ethereum**: `0x557c946aD0995565939f95C7087Ef885205F30a3`
- **Litecoin**: `ltc1qgrkteme9v48c9fsgcrpqnhpcss94pfz4nr34te`

No coins in your pocket? A ⭐ on the repository, a reported bug or a word to a colleague help just as much.

## 🛂 Export control and encryption

Mission Patch Panel is published as open source, freely available to the public. The tool runs **entirely in the browser**, sends no data, **contains no cryptography** and uses no encryption: it draws vector images and exports them. To the author's knowledge it therefore falls under the exemptions for publicly available software, in Europe as in the United States ([details in NOTICE](NOTICE)). No official classification has been requested.

The tool's « Export control notice » field is a plain **free-text field**, added to the exported files' metadata: each user fills it in under their own responsibility and remains solely responsible for complying with their country's laws, their organisation's internal rules, sanctions and embargoes for the logos they distribute. This notice is informational and is not legal advice.

## 📜 Licence

- The tool: **GNU GPL v3** ([LICENSE](LICENSE)), with [additional terms](NOTICE): a fork keeps the author's notice, shows « Based on Mission Patch Panel, created by d3fqon » with the project link, marks itself as a modified version and takes another name.
- **Your logos and images** created with the tool belong to you: the GPL does not apply to your creations, including professional ones.
- Fonts: Michroma and Aldrich, SIL OFL 1.1. Icons: Phosphor Icons (MIT) and Material Symbols (Apache-2.0). Each keeps its own licence (full texts: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).

© 2026 d3fqon, creator of Mission Patch Panel.
