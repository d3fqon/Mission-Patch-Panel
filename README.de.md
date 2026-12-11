<p align="center"><img src="docs/logo.svg" width="160" alt="Logo von Mission Patch Panel"></p>

<h1 align="center">Mission Patch Panel</h1>

<p align="center">
  <b>Der Generator für « Mission Badges », für jedes Team.</b><br>
  Eine einzige, eigenständige HTML-Seite, ohne Server und ohne Konto: öffnen, anpassen, exportieren.<br>
  <i>Mission patch + patch panel: das Missionsabzeichen und ein Panel von Vorlagen für jedes Team.</i>
</p>

<p align="center"><a href="https://d3fqon.github.io/Mission-Patch-Panel/"><b>▶️ Das Tool online öffnen</b></a></p>

<p align="center">
  <a href="https://d3fqon.github.io/Mission-Patch-Panel/"><img src="https://img.shields.io/badge/%E2%96%B6-GitHub_Pages-1b4fa0?logo=github" alt="GitHub Pages"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/d3fqon/Mission-Patch-Panel?color=blue" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/eine_HTML--Datei-%E2%9C%93-informational" alt="eine_HTML--Datei">
  <img src="https://img.shields.io/badge/ohne_Server-%E2%9C%93-success" alt="ohne_Server">
  <img src="https://img.shields.io/badge/Sprachen-6-success" alt="6 Sprachen">
  <img src="https://img.shields.io/badge/Symbole-~400-c9a227" alt="~400 Symbole">
  <a href="https://github.com/d3fqon/Mission-Patch-Panel"><img src="https://img.shields.io/github/stars/d3fqon/Mission-Patch-Panel?style=social" alt="stars"></a>
</p>

<p align="center"><sub><a href="README.md">🇬🇧 English</a> · <a href="README.fr.md">🇫🇷 Français</a> · <a href="README.es.md">🇪🇸 Español</a> · <a href="README.de.md">🇩🇪 Deutsch</a> · <a href="README.it.md">🇮🇹 Italiano</a> · <a href="README.pt-BR.md">🇧🇷 Português</a></sub></p>

<p align="center"><img src="docs/demo.gif" width="360" alt="Animierte Vorführung"></p>

> 🗣️ Diese Seite und die deutschen Texte des Tools wurden mit Hilfe von KI übersetzt. Der Autor testet vor allem die französische Version; Verbesserungen von Muttersprachlern sind willkommen ([Issue eröffnen](https://github.com/d3fqon/mission-patch-panel/issues/new)).

## ✨ Funktionen

- Bearbeitbare **Texte** (Kürzel und Name), mit Feineinstellung von Größe und Position, um von Hand nachzuzentrieren.
- **Formen**: rund, Wappen, Fünfeck, Sechseck, Achteck. Bei nicht runden Formen folgt das innere Fenster der Form.
- **Hintergrund des Mittelfelds**: Sternenhimmel, Morgendämmerung, Tag, Ozean, Berge, Stadt bei Nacht, Wüste, Netzwerk, Verlauf (Farben und Richtung frei wählbar) oder **ein eigener Hintergrund** (SVG empfohlen, oder PNG / JPG / WebP).
- **Drei detaillierte Szenen** (Antenne und Satellit, vergrößerte Erde mit Racks, ganzer Globus) oder bis zu drei Symbole aus fast 400, für alle Berufe: Raumfahrt, IT, Industrie, aber auch Handel, Finanzen, Gesundheit, Bildung, Gastronomie, Transport, Natur, Sport, Büro ([Phosphor](https://phosphoricons.com), [Material Symbols](https://fonts.google.com/icons)) oder eigene Bilder. Jedes Symbol folgt der gemeinsamen Farbe oder bekommt eine eigene, bis hin zu einem Verlauf aus zwei Farben.
- Rahmen um den Himmel (Zahnrad, rund, Stern, Sechseck, keiner), optionaler gelber Rand, vordefinierte Paletten oder eigene Farben, Schatten, Texturen, goldene Sterne.
- Oberfläche auf **Französisch, Englisch, Spanisch, Deutsch, Italienisch und brasilianischem Portugiesisch**, je nach Sprache des Browsers (jederzeit umschaltbar).
- **Exporte**: SVG (benannte Ebenen, in Inkscape oder Illustrator bearbeitbar), PNG 10 cm mit 600 dpi, PNG 1200 px, PDF 10 cm, ZIP mit allem. Jede Datei nennt Mission Patch Panel als Ursprung und trägt ein **unsichtbares Wasserzeichen** (versteckte Ebene im SVG, Pixel im PNG), das die Schaltfläche **Bild prüfen** wiederfindet.
- Teilen per Code oder Konfigurationsdatei, eigene Voreinstellungen, Rückgängig / Wiederholen.

> 🛰️ **Inspiration:** Die Idee war, ein wenig die Bildsprache der Missionsabzeichen von NASA und CNES aufzugreifen (rundes Abzeichen, Sternenhimmel, metallische Schrift). Unabhängiges Projekt, ohne Verbindung zu diesen Organisationen; ihre offiziellen Logos werden weder verwendet noch nachgebildet.

## 🎨 Beispiele

Zwanzig mit dem Tool erstellte Abzeichen, für Raumfahrt- und IT-Teams, aber auch Handel, Finanzen, Gesundheit, Ausbildung, Küche, Logistik, Landwirtschaft und Sportvereine: verschiedene Formen, Rahmen, Farben, Szenen und Hintergründe. Die bearbeitbaren SVG-Dateien liegen in [`docs/examples/`](docs/examples).

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/examples/ops-engrenage.png" width="170" alt="Beispiel OPS"><br><sub>OPS</sub></td>
    <td align="center"><img src="docs/examples/terre-globe.png" width="170" alt="Beispiel SAT"><br><sub>SAT</sub></td>
    <td align="center"><img src="docs/examples/globe-octogone.png" width="170" alt="Beispiel GEO"><br><sub>GEO</sub></td>
    <td align="center"><img src="docs/examples/soc-bouclier.png" width="170" alt="Beispiel SOC"><br><sub>SOC</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/net-hexagone.png" width="170" alt="Beispiel NET"><br><sub>NET</sub></td>
    <td align="center"><img src="docs/examples/dev-pentagone.png" width="170" alt="Beispiel DEV"><br><sub>DEV</sub></td>
    <td align="center"><img src="docs/examples/mnt-etoile.png" width="170" alt="Beispiel MNT"><br><sub>MNT</sub></td>
    <td align="center"><img src="docs/examples/eco-ocean.png" width="170" alt="Beispiel ECO"><br><sub>ECO</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/lab-desert.png" width="170" alt="Beispiel LAB"><br><sub>LAB</sub></td>
    <td align="center"><img src="docs/examples/hr-jour.png" width="170" alt="Beispiel HR"><br><sub>HR</sub></td>
    <td align="center"><img src="docs/examples/cloud-rond.png" width="170" alt="Beispiel CLD"><br><sub>CLD</sub></td>
    <td align="center"><img src="docs/examples/lancement.png" width="170" alt="Beispiel LCH"><br><sub>LCH</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/sales-ville.png" width="170" alt="Beispiel SALES"><br><sub>SALES</sub></td>
    <td align="center"><img src="docs/examples/fin-hexagone.png" width="170" alt="Beispiel FIN"><br><sub>FIN</sub></td>
    <td align="center"><img src="docs/examples/care-jour.png" width="170" alt="Beispiel CARE"><br><sub>CARE</sub></td>
    <td align="center"><img src="docs/examples/edu-bouclier.png" width="170" alt="Beispiel EDU"><br><sub>EDU</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/chef-etoile.png" width="170" alt="Beispiel CHEF"><br><sub>CHEF</sub></td>
    <td align="center"><img src="docs/examples/log-pentagone.png" width="170" alt="Beispiel LOG"><br><sub>LOG</sub></td>
    <td align="center"><img src="docs/examples/agri-montagnes.png" width="170" alt="Beispiel AGRI"><br><sub>AGRI</sub></td>
    <td align="center"><img src="docs/examples/club-octogone.png" width="170" alt="Beispiel CLUB"><br><sub>CLUB</sub></td>
  </tr>
</table>
</div>

## 🚀 Verwendung

`index.html` in einem aktuellen Browser öffnen. Keine Installation, kein Netzwerk: Die Schriften sind eingebettet, die Einstellungen bleiben im Browser.

> Bereitgestellt wie besehen, ohne Gewähr: Nicht alle Funktionen wurden von Hand geprüft, unerwartetes Verhalten ist möglich.

## 🐞 Ein Fehler, eine Idee, eine Frage?

Rückmeldungen sind wertvoll: ein [Issue](https://github.com/d3fqon/mission-patch-panel/issues/new) eröffnen. Ein ⭐ für das Repository freut immer.

## ☕ Das Projekt unterstützen

Mission Patch Panel ist kostenlos und bleibt es. Hinter jedem Abzeichen stecken Stunden an Tests, um Zehntelmillimeter verschobene Pixel und Kaffee (in Maßen). Wenn das Tool Ihrem Team gedient hat, hilft eine kleine Geste, es am Leben zu halten.

<p align="center">
  <a href="https://github.com/sponsors/d3fqon"><b>💖 GitHub Sponsors</b></a> ·
  <a href="https://buymeacoffee.com/defqon"><b>☕ Buy Me a Coffee</b></a> ·
  <a href="https://www.paypal.com/donate/?hosted_button_id=C5ERRN9JH3QXN"><b>💳 PayPal</b></a>
</p>

<div align="center">
<table>
  <tr><th>Bitcoin</th><th>Ethereum</th><th>Litecoin</th></tr>
  <tr>
    <td><img src="docs/qr-bitcoin.svg" alt="Bitcoin QR-Code" width="150"></td>
    <td><img src="docs/qr-ethereum.svg" alt="Ethereum QR-Code" width="150"></td>
    <td><img src="docs/qr-litecoin.svg" alt="Litecoin QR-Code" width="150"></td>
  </tr>
</table>
</div>

- **Bitcoin**: `bc1qx6p8rsvcfa3hp4z0y6qw6vfalyfz0lladenwvw`
- **Ethereum**: `0x557c946aD0995565939f95C7087Ef885205F30a3`
- **Litecoin**: `ltc1qgrkteme9v48c9fsgcrpqnhpcss94pfz4nr34te`

Kein Kleingeld zur Hand? Ein ⭐ für das Repository, ein gemeldeter Fehler oder ein Wort an Kollegen helfen genauso.

## 🛂 Exportkontrolle und Verschlüsselung

Mission Patch Panel wird als Open Source veröffentlicht und ist frei öffentlich zugänglich. Das Tool läuft **vollständig im Browser**, sendet keine Daten, **enthält keine Kryptografie** und verwendet keine Verschlüsselung: Es zeichnet Vektorbilder und exportiert sie. Nach Kenntnis des Autors fällt es daher unter die Ausnahmen für öffentlich zugängliche Software, in Europa wie in den USA ([Einzelheiten in NOTICE](NOTICE)). Eine offizielle Einstufung wurde nicht beantragt.

Das Feld « Exportkontrollvermerk » des Tools ist ein einfaches **Freitextfeld**, das den Metadaten der exportierten Dateien hinzugefügt wird: Jede Nutzerin und jeder Nutzer füllt es in eigener Verantwortung aus und bleibt allein verantwortlich für die Einhaltung der Gesetze des eigenen Landes, der internen Regeln der eigenen Organisation sowie von Sanktionen und Embargos für die verbreiteten Logos. Dieser Vermerk dient nur der Information und ist keine Rechtsberatung.

## 📜 Lizenz

- Das Tool: **GNU GPL v3** ([LICENSE](LICENSE)), mit [zusätzlichen Bedingungen](NOTICE): Ein Fork behält den Vermerk des Autors, zeigt « Basierend auf Mission Patch Panel, erstellt von d3fqon » mit dem Link zum Projekt an, kennzeichnet sich als geänderte Version und trägt einen anderen Namen.
- **Ihre Logos und Bilder**, die mit dem Tool erstellt wurden, gehören Ihnen: Die GPL gilt nicht für Ihre Werke, auch nicht für berufliche.
- Schriften: Michroma und Aldrich, SIL OFL 1.1. Symbole: Phosphor Icons (MIT) und Material Symbols (Apache-2.0). Jede behält ihre eigene Lizenz (vollständige Texte: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).

© 2026 d3fqon, Schöpfer von Mission Patch Panel.
