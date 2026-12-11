<p align="center"><img src="docs/logo.svg" width="160" alt="Logotipo de Mission Patch Panel"></p>

<h1 align="center">Mission Patch Panel</h1>

<p align="center">
  <b>El generador de emblemas « mission badge » para todos los equipos.</b><br>
  Una sola página HTML autónoma, sin servidor ni cuenta: se abre, se personaliza, se exporta.<br>
  <i>Mission patch + patch panel: el emblema de misión, y un panel de plantillas para todos los equipos.</i>
</p>

<p align="center"><a href="https://d3fqon.github.io/Mission-Patch-Panel/"><b>▶️ Abrir la herramienta en línea</b></a></p>

<p align="center">
  <a href="https://d3fqon.github.io/Mission-Patch-Panel/"><img src="https://img.shields.io/badge/%E2%96%B6-GitHub_Pages-1b4fa0?logo=github" alt="GitHub Pages"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/d3fqon/Mission-Patch-Panel?color=blue" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/un_solo_archivo_HTML-%E2%9C%93-informational" alt="un_solo_archivo_HTML">
  <img src="https://img.shields.io/badge/sin_servidor-%E2%9C%93-success" alt="sin_servidor">
  <img src="https://img.shields.io/badge/idiomas-6-success" alt="6 idiomas">
  <img src="https://img.shields.io/badge/iconos-~400-c9a227" alt="~400 iconos">
  <a href="https://github.com/d3fqon/Mission-Patch-Panel"><img src="https://img.shields.io/github/stars/d3fqon/Mission-Patch-Panel?style=social" alt="stars"></a>
</p>

<p align="center"><sub><a href="README.md">🇬🇧 English</a> · <a href="README.fr.md">🇫🇷 Français</a> · <a href="README.es.md">🇪🇸 Español</a> · <a href="README.de.md">🇩🇪 Deutsch</a> · <a href="README.it.md">🇮🇹 Italiano</a> · <a href="README.pt-BR.md">🇧🇷 Português</a></sub></p>

<p align="center"><img src="docs/demo.gif" width="360" alt="Demostración animada"></p>

> 🗣️ Esta página y los textos en español de la herramienta se tradujeron con ayuda de IA. El autor prueba sobre todo la versión francesa; las correcciones de hablantes nativos son bienvenidas ([abrir un issue](https://github.com/d3fqon/mission-patch-panel/issues/new)).

## ✨ Funciones

- **Textos** editables (sigla y nombre), con ajuste fino del tamaño y la posición para recentrar a mano.
- **Formas**: redonda, escudo, pentágono, hexágono, octógono. En las formas no redondas, la ventana interior sigue la forma.
- **Fondo de la zona central**: estrellado, amanecer, día, océano, montañas, ciudad de noche, desierto, red, degradado (colores y dirección a su gusto), o **su propio fondo** (SVG recomendado, o PNG / JPG / WebP).
- **Tres escenas detalladas** (antena y satélite, Tierra ampliada con racks, globo completo), o hasta tres iconos entre casi 400, para todos los oficios: espacio, informática, industria, pero también comercio, finanzas, salud, educación, restauración, transporte, naturaleza, deporte, oficina ([Phosphor](https://phosphoricons.com), [Material Symbols](https://fonts.google.com/icons)) o sus propias imágenes. Cada icono sigue el color común o tiene el suyo, incluso un degradado de dos colores.
- Marcos alrededor del cielo (engranaje, redondo, estrella, hexágono, ninguno), contorno amarillo opcional, paletas predefinidas o colores personalizados, sombras, texturas, estrellas doradas.
- Interfaz en **francés, inglés, español, alemán, italiano y portugués (Brasil)**, elegida según el idioma del navegador (se puede cambiar en cualquier momento).
- **Exportaciones**: SVG (capas con nombre, editable en Inkscape o Illustrator), PNG de 10 cm a 600 ppp, PNG de 1200 px, PDF de 10 cm, ZIP con todo. Cada archivo indica que se generó con Mission Patch Panel y lleva una **marca de agua invisible** (capa oculta en el SVG, píxeles en el PNG), que el botón **Verificar una imagen** encuentra.
- Compartir por código o archivo de configuración, ajustes personales, deshacer / rehacer.

> 🛰️ **Inspiración:** la idea era retomar un poco los códigos visuales de los emblemas de misión de la NASA y del CNES (insignia redonda, cielo estrellado, letras metálicas). Proyecto independiente, sin vínculo ni afiliación con estos organismos; sus logotipos oficiales no se usan ni se reproducen.

## 🎨 Ejemplos

Veinte emblemas hechos con la herramienta, para equipos del espacio y de informática, pero también comercio, finanzas, salud, formación, cocina, logística, granjas y clubes deportivos: formas, marcos, colores, escenas y fondos diferentes. Los SVG editables están en [`docs/examples/`](docs/examples).

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/examples/ops-engrenage.png" width="170" alt="Ejemplo OPS"><br><sub>OPS</sub></td>
    <td align="center"><img src="docs/examples/terre-globe.png" width="170" alt="Ejemplo SAT"><br><sub>SAT</sub></td>
    <td align="center"><img src="docs/examples/globe-octogone.png" width="170" alt="Ejemplo GEO"><br><sub>GEO</sub></td>
    <td align="center"><img src="docs/examples/soc-bouclier.png" width="170" alt="Ejemplo SOC"><br><sub>SOC</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/net-hexagone.png" width="170" alt="Ejemplo NET"><br><sub>NET</sub></td>
    <td align="center"><img src="docs/examples/dev-pentagone.png" width="170" alt="Ejemplo DEV"><br><sub>DEV</sub></td>
    <td align="center"><img src="docs/examples/mnt-etoile.png" width="170" alt="Ejemplo MNT"><br><sub>MNT</sub></td>
    <td align="center"><img src="docs/examples/eco-ocean.png" width="170" alt="Ejemplo ECO"><br><sub>ECO</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/lab-desert.png" width="170" alt="Ejemplo LAB"><br><sub>LAB</sub></td>
    <td align="center"><img src="docs/examples/hr-jour.png" width="170" alt="Ejemplo HR"><br><sub>HR</sub></td>
    <td align="center"><img src="docs/examples/cloud-rond.png" width="170" alt="Ejemplo CLD"><br><sub>CLD</sub></td>
    <td align="center"><img src="docs/examples/lancement.png" width="170" alt="Ejemplo LCH"><br><sub>LCH</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/sales-ville.png" width="170" alt="Ejemplo SALES"><br><sub>SALES</sub></td>
    <td align="center"><img src="docs/examples/fin-hexagone.png" width="170" alt="Ejemplo FIN"><br><sub>FIN</sub></td>
    <td align="center"><img src="docs/examples/care-jour.png" width="170" alt="Ejemplo CARE"><br><sub>CARE</sub></td>
    <td align="center"><img src="docs/examples/edu-bouclier.png" width="170" alt="Ejemplo EDU"><br><sub>EDU</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/chef-etoile.png" width="170" alt="Ejemplo CHEF"><br><sub>CHEF</sub></td>
    <td align="center"><img src="docs/examples/log-pentagone.png" width="170" alt="Ejemplo LOG"><br><sub>LOG</sub></td>
    <td align="center"><img src="docs/examples/agri-montagnes.png" width="170" alt="Ejemplo AGRI"><br><sub>AGRI</sub></td>
    <td align="center"><img src="docs/examples/club-octogone.png" width="170" alt="Ejemplo CLUB"><br><sub>CLUB</sub></td>
  </tr>
</table>
</div>

## 🚀 Uso

Abrir `index.html` en un navegador reciente. Sin instalación ni red: las tipografías están incrustadas y los ajustes se quedan en su navegador.

> Herramienta entregada tal cual, sin garantía: no todas las funciones se han validado a mano y pueden quedar comportamientos imprevistos.

## 🐞 ¿Un error, una idea, una pregunta?

Los comentarios son valiosos: abra un [issue](https://github.com/d3fqon/mission-patch-panel/issues/new). Una ⭐ en el repositorio siempre se agradece.

## ☕ Apoyar el proyecto

Mission Patch Panel es gratuito y lo seguirá siendo. Detrás de cada emblema hay horas de pruebas, píxeles movidos a la décima de milímetro y cafés (con moderación). Si la herramienta le sirvió a su equipo, un pequeño gesto ayuda a mantenerla viva.

<p align="center">
  <a href="https://github.com/sponsors/d3fqon"><b>💖 GitHub Sponsors</b></a> ·
  <a href="https://buymeacoffee.com/defqon"><b>☕ Buy Me a Coffee</b></a> ·
  <a href="https://www.paypal.com/donate/?hosted_button_id=C5ERRN9JH3QXN"><b>💳 PayPal</b></a>
</p>

<div align="center">
<table>
  <tr><th>Bitcoin</th><th>Ethereum</th><th>Litecoin</th></tr>
  <tr>
    <td><img src="docs/qr-bitcoin.svg" alt="Bitcoin código QR" width="150"></td>
    <td><img src="docs/qr-ethereum.svg" alt="Ethereum código QR" width="150"></td>
    <td><img src="docs/qr-litecoin.svg" alt="Litecoin código QR" width="150"></td>
  </tr>
</table>
</div>

- **Bitcoin**: `bc1qx6p8rsvcfa3hp4z0y6qw6vfalyfz0lladenwvw`
- **Ethereum**: `0x557c946aD0995565939f95C7087Ef885205F30a3`
- **Litecoin**: `ltc1qgrkteme9v48c9fsgcrpqnhpcss94pfz4nr34te`

¿Sin monedas en el bolsillo? Una ⭐ en el repositorio, un error señalado o una palabra a un colega ayudan igual.

## 🛂 Control de exportaciones y cifrado

Mission Patch Panel se publica como código abierto, de libre acceso para el público. La herramienta funciona **enteramente en el navegador**, no envía ningún dato, **no contiene criptografía** y no usa cifrado: dibuja imágenes vectoriales y las exporta. Según el conocimiento del autor, entra por tanto en las exenciones previstas para el software de acceso público, en Europa como en Estados Unidos ([detalles en NOTICE](NOTICE)). No se ha solicitado ninguna clasificación oficial.

El campo « Mención de control de exportaciones » de la herramienta es un simple **texto libre**, añadido a los metadatos de los archivos exportados: cada usuario lo rellena bajo su responsabilidad y sigue siendo el único responsable de respetar las leyes de su país, las normas internas de su organización, las sanciones y los embargos para los logotipos que difunde. Esta mención es informativa y no constituye asesoramiento jurídico.

## 📜 Licencia

- La herramienta: **GNU GPL v3** ([LICENSE](LICENSE)), con [condiciones adicionales](NOTICE): un fork conserva la mención del autor, muestra « Basado en Mission Patch Panel, creado por d3fqon » con el enlace del proyecto, se indica como versión modificada y adopta otro nombre.
- **Sus logotipos e imágenes** creados con la herramienta le pertenecen: la GPL no se aplica a sus creaciones, incluidas las profesionales.
- Tipografías: Michroma y Aldrich, SIL OFL 1.1. Iconos: Phosphor Icons (MIT) y Material Symbols (Apache-2.0). Cada una conserva su propia licencia (textos completos: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).

© 2026 d3fqon, creador de Mission Patch Panel.
