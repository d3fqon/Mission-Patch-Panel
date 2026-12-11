<p align="center"><img src="docs/logo.svg" width="160" alt="Logo Mission Patch Panel"></p>

<h1 align="center">Mission Patch Panel</h1>

<p align="center">
  <b>Le générateur d'écussons « mission badge » pour toutes les équipes.</b><br>
  Une seule page HTML autonome, sans serveur ni compte : on l'ouvre, on personnalise, on exporte.<br>
  <i>Mission patch + patch panel : le patch de mission, et un panel de modèles pour toutes les équipes.</i>
</p>

<p align="center"><a href="https://d3fqon.github.io/Mission-Patch-Panel/"><b>▶️ Ouvrir l'outil en ligne</b></a></p>

<p align="center">
  <a href="https://d3fqon.github.io/Mission-Patch-Panel/"><img src="https://img.shields.io/badge/%E2%96%B6-GitHub_Pages-1b4fa0?logo=github" alt="GitHub Pages"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/d3fqon/Mission-Patch-Panel?color=blue" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/un_seul_fichier_HTML-%E2%9C%93-informational" alt="un_seul_fichier_HTML">
  <img src="https://img.shields.io/badge/sans_serveur-%E2%9C%93-success" alt="sans_serveur">
  <img src="https://img.shields.io/badge/langues-6-success" alt="6 langues">
  <img src="https://img.shields.io/badge/ic%C3%B4nes-~400-c9a227" alt="~400 icônes">
  <a href="https://github.com/d3fqon/Mission-Patch-Panel"><img src="https://img.shields.io/github/stars/d3fqon/Mission-Patch-Panel?style=social" alt="stars"></a>
</p>

<p align="center"><sub><a href="README.md">🇬🇧 English</a> · <a href="README.fr.md">🇫🇷 Français</a> · <a href="README.es.md">🇪🇸 Español</a> · <a href="README.de.md">🇩🇪 Deutsch</a> · <a href="README.it.md">🇮🇹 Italiano</a> · <a href="README.pt-BR.md">🇧🇷 Português</a></sub></p>

<p align="center"><img src="docs/demo.gif" width="360" alt="Démonstration animée"></p>

## ✨ Fonctionnalités

- **Textes** modifiables (sigle et nom), avec réglage fin de la taille et de la position pour recentrer à la main.
- **Formes** : rond, bouclier, pentagone, hexagone, octogone. Dans les formes non rondes, la fenêtre intérieure épouse la forme.
- **Fond de la zone centrale** au choix (étoilé, aube, jour, océan, montagnes, ville de nuit, désert, réseau, dégradé aux couleurs et au sens de votre choix) ou **votre propre fond** (SVG recommandé, ou PNG / JPG / WebP).
- **Trois scènes détaillées** (antenne et satellite, terre zoomée avec baies, globe complet), ou jusqu'à trois icônes parmi près de 400, pour tous les métiers : spatial, informatique, industrie, mais aussi commerce, finance, santé, éducation, restauration, transport, nature, sport, bureau ([Phosphor](https://phosphoricons.com), [Material Symbols](https://fonts.google.com/icons)) ou vos propres images. Chaque icône suit la couleur commune ou prend la sienne, jusqu'à un dégradé de deux couleurs.
- Cadres autour du ciel (engrenage, rond, étoile, hexagone, aucun), contour jaune optionnel, palettes prédéfinies ou couleurs personnalisées, ombres, textures, étoiles dorées.
- Interface en **français, anglais, espagnol, allemand, italien et portugais du Brésil**, choisie selon la langue du navigateur (traductions automatiques, à relire).
- **Exports** : SVG (calques nommés, éditable sous Inkscape ou Illustrator), PNG 10 cm à 600 dpi, PNG 1200 px, PDF 10 cm, ZIP de l'ensemble. Chaque fichier indique qu'il a été généré avec Mission Patch Panel et porte un **filigrane invisible** (calque masqué dans le SVG, pixels dans le PNG), que le bouton **Vérifier une image** retrouve.
- Partage par code ou fichier de configuration, préréglages personnels, annuler / rétablir.

> 🛰️ **Inspiration :** l'idée était de reprendre un peu les codes visuels des écussons de mission de la NASA et du CNES (insigne rond, ciel étoilé, lettrage métallique). Projet indépendant, sans lien ni affiliation avec ces organismes, dont les logos officiels ne sont ni utilisés ni reproduits.

## 🎨 Exemples

Vingt écussons faits avec l'outil, pour des équipes spatiales et informatiques mais aussi un commerce, la finance, la santé, la formation, une cuisine, la logistique, une ferme ou un club de sport : formes, cadres, couleurs, scènes et fonds différents. Les SVG éditables sont dans [`docs/examples/`](docs/examples).

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/examples/ops-engrenage.png" width="170" alt="Exemple OPS"><br><sub>OPS</sub></td>
    <td align="center"><img src="docs/examples/terre-globe.png" width="170" alt="Exemple SAT"><br><sub>SAT</sub></td>
    <td align="center"><img src="docs/examples/globe-octogone.png" width="170" alt="Exemple GEO"><br><sub>GEO</sub></td>
    <td align="center"><img src="docs/examples/soc-bouclier.png" width="170" alt="Exemple SOC"><br><sub>SOC</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/net-hexagone.png" width="170" alt="Exemple NET"><br><sub>NET</sub></td>
    <td align="center"><img src="docs/examples/dev-pentagone.png" width="170" alt="Exemple DEV"><br><sub>DEV</sub></td>
    <td align="center"><img src="docs/examples/mnt-etoile.png" width="170" alt="Exemple MNT"><br><sub>MNT</sub></td>
    <td align="center"><img src="docs/examples/eco-ocean.png" width="170" alt="Exemple ECO"><br><sub>ECO</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/lab-desert.png" width="170" alt="Exemple LAB"><br><sub>LAB</sub></td>
    <td align="center"><img src="docs/examples/hr-jour.png" width="170" alt="Exemple HR"><br><sub>HR</sub></td>
    <td align="center"><img src="docs/examples/cloud-rond.png" width="170" alt="Exemple CLD"><br><sub>CLD</sub></td>
    <td align="center"><img src="docs/examples/lancement.png" width="170" alt="Exemple LCH"><br><sub>LCH</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/sales-ville.png" width="170" alt="Exemple SALES"><br><sub>SALES</sub></td>
    <td align="center"><img src="docs/examples/fin-hexagone.png" width="170" alt="Exemple FIN"><br><sub>FIN</sub></td>
    <td align="center"><img src="docs/examples/care-jour.png" width="170" alt="Exemple CARE"><br><sub>CARE</sub></td>
    <td align="center"><img src="docs/examples/edu-bouclier.png" width="170" alt="Exemple EDU"><br><sub>EDU</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/chef-etoile.png" width="170" alt="Exemple CHEF"><br><sub>CHEF</sub></td>
    <td align="center"><img src="docs/examples/log-pentagone.png" width="170" alt="Exemple LOG"><br><sub>LOG</sub></td>
    <td align="center"><img src="docs/examples/agri-montagnes.png" width="170" alt="Exemple AGRI"><br><sub>AGRI</sub></td>
    <td align="center"><img src="docs/examples/club-octogone.png" width="170" alt="Exemple CLUB"><br><sub>CLUB</sub></td>
  </tr>
</table>
</div>

## 🚀 Utilisation

Ouvrir `index.html` dans un navigateur récent. Aucune installation, aucun réseau : les polices sont intégrées et les réglages restent dans votre navigateur.

> Outil fourni en l'état, sans garantie : toutes les fonctionnalités n'ont pas été validées à la main, des comportements imprévus restent possibles.

## 🐞 Un bug, une idée, une question ?

Les retours sont précieux : ouvrez une [issue](https://github.com/d3fqon/mission-patch-panel/issues/new). Une ⭐ sur le dépôt fait toujours plaisir.

## ☕ Soutenir le projet

Mission Patch Panel est gratuit et le restera. Derrière chaque écusson, il y a des heures d'essais, de pixels déplacés au dixième de millimètre et de cafés (avec modération). Si l'outil a servi à votre équipe, un petit geste aide à le faire vivre.

> 🧵 Un patch qui se décolle, un bug plus petit qu'une pièce de 2 € ? C'est justement avec une pièce de 2 € qu'on le recoud, même une fois par mois.

<p align="center">
  <a href="https://github.com/sponsors/d3fqon"><b>💖 GitHub Sponsors</b></a> ·
  <a href="https://buymeacoffee.com/defqon"><b>☕ Buy Me a Coffee</b></a> ·
  <a href="https://www.paypal.com/donate/?hosted_button_id=C5ERRN9JH3QXN"><b>💳 PayPal</b></a>
</p>

<div align="center">
<table>
  <tr><th>Bitcoin</th><th>Ethereum</th><th>Litecoin</th></tr>
  <tr>
    <td><img src="docs/qr-bitcoin.svg" alt="QR code Bitcoin" width="150"></td>
    <td><img src="docs/qr-ethereum.svg" alt="QR code Ethereum" width="150"></td>
    <td><img src="docs/qr-litecoin.svg" alt="QR code Litecoin" width="150"></td>
  </tr>
</table>
</div>

- **Bitcoin** : `bc1qx6p8rsvcfa3hp4z0y6qw6vfalyfz0lladenwvw`
- **Ethereum** : `0x557c946aD0995565939f95C7087Ef885205F30a3`
- **Litecoin** : `ltc1qgrkteme9v48c9fsgcrpqnhpcss94pfz4nr34te`

Pas de monnaie sonnante ? Une ⭐ sur le dépôt, un bug signalé ou un mot à un collègue aident tout autant.

## 🛂 Contrôle des exportations et chiffrement

Mission Patch Panel est publié en source ouverte, librement accessible au public. L'outil s'exécute **entièrement dans le navigateur**, n'envoie aucune donnée, **ne contient aucune cryptographie** et n'utilise aucun chiffrement : il dessine des images vectorielles et les exporte. À la connaissance de l'auteur, il relève donc des exemptions prévues pour les logiciels accessibles au public, en Europe comme aux États-Unis ([détails dans NOTICE](NOTICE)). Aucune classification officielle n'a été demandée.

Le champ « Mention de contrôle des exportations » de l'outil est un simple **texte libre**, ajouté aux métadonnées des fichiers exportés : chaque utilisateur le renseigne sous sa responsabilité et reste seul responsable du respect des lois de son pays, des règles internes de son organisation, des sanctions et des embargos pour les logos qu'il diffuse. Cette mention est informative et ne constitue pas un avis juridique.

## 📜 Licence

- L'outil : **GNU GPL v3** ([LICENSE](LICENSE)), avec des [conditions additionnelles](NOTICE) : un fork conserve la mention de l'auteur, affiche « Basé sur Mission Patch Panel, créé par d3fqon » avec le lien du projet, se signale comme version modifiée et prend un autre nom.
- **Vos logos et images** créés avec l'outil vous appartiennent : la GPL ne s'applique pas à vos créations, y compris professionnelles.
- Polices : Michroma et Aldrich, SIL OFL 1.1. Icônes : Phosphor Icons (MIT) et Material Symbols (Apache-2.0). Chacune garde sa propre licence (textes complets : [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).

© 2026 d3fqon, créateur de Mission Patch Panel.
