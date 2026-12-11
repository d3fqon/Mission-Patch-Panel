<p align="center"><img src="docs/logo.svg" width="160" alt="Logotipo do Mission Patch Panel"></p>

<h1 align="center">Mission Patch Panel</h1>

<p align="center">
  <b>O gerador de emblemas « mission badge » para todas as equipes.</b><br>
  Uma única página HTML autônoma, sem servidor nem conta: abre, personaliza, exporta.<br>
  <i>Mission patch + patch panel: o emblema de missão, e um painel de modelos para todas as equipes.</i>
</p>

<p align="center"><a href="https://d3fqon.github.io/Mission-Patch-Panel/"><b>▶️ Abrir a ferramenta online</b></a></p>

<p align="center">
  <a href="https://d3fqon.github.io/Mission-Patch-Panel/"><img src="https://img.shields.io/badge/%E2%96%B6-GitHub_Pages-1b4fa0?logo=github" alt="GitHub Pages"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/d3fqon/Mission-Patch-Panel?color=blue" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/um_s%C3%B3_arquivo_HTML-%E2%9C%93-informational" alt="um_só_arquivo_HTML">
  <img src="https://img.shields.io/badge/sem_servidor-%E2%9C%93-success" alt="sem_servidor">
  <img src="https://img.shields.io/badge/idiomas-6-success" alt="6 idiomas">
  <img src="https://img.shields.io/badge/%C3%ADcones-~400-c9a227" alt="~400 ícones">
  <a href="https://github.com/d3fqon/Mission-Patch-Panel"><img src="https://img.shields.io/github/stars/d3fqon/Mission-Patch-Panel?style=social" alt="stars"></a>
</p>

<p align="center"><sub><a href="README.md">🇬🇧 English</a> · <a href="README.fr.md">🇫🇷 Français</a> · <a href="README.es.md">🇪🇸 Español</a> · <a href="README.de.md">🇩🇪 Deutsch</a> · <a href="README.it.md">🇮🇹 Italiano</a> · <a href="README.pt-BR.md">🇧🇷 Português</a></sub></p>

<p align="center"><img src="docs/demo.gif" width="360" alt="Demonstração animada"></p>

> 🗣️ Esta página e os textos em português da ferramenta foram traduzidos com ajuda de IA. O autor testa principalmente a versão francesa; correções de falantes nativos são bem-vindas ([abrir uma issue](https://github.com/d3fqon/mission-patch-panel/issues/new)).

## ✨ Funções

- **Textos** editáveis (sigla e nome), com ajuste fino de tamanho e posição para recentralizar à mão.
- **Formas**: redonda, escudo, pentágono, hexágono, octógono. Nas formas não redondas, a janela interna acompanha a forma.
- **Fundo da área central**: estrelado, amanhecer, dia, oceano, montanhas, cidade à noite, deserto, rede, degradê (cores e direção à sua escolha), ou **o seu próprio fundo** (SVG recomendado, ou PNG / JPG / WebP).
- **Três cenas detalhadas** (antena e satélite, Terra ampliada com racks, globo inteiro), ou até três ícones entre quase 400, para todos os ofícios: espaço, TI, indústria, mas também comércio, finanças, saúde, educação, alimentação, transporte, natureza, esporte, escritório ([Phosphor](https://phosphoricons.com), [Material Symbols](https://fonts.google.com/icons)) ou suas próprias imagens. Cada ícone segue a cor comum ou tem a sua, até um degradê de duas cores.
- Molduras em volta do céu (engrenagem, redonda, estrela, hexágono, nenhuma), contorno amarelo opcional, paletas predefinidas ou cores personalizadas, sombras, texturas, estrelas douradas.
- Interface em **francês, inglês, espanhol, alemão, italiano e português (Brasil)**, escolhida conforme o idioma do navegador (pode ser trocada a qualquer momento).
- **Exportações**: SVG (camadas nomeadas, editável no Inkscape ou no Illustrator), PNG de 10 cm a 600 dpi, PNG de 1200 px, PDF de 10 cm, ZIP com tudo. Cada arquivo indica que foi gerado com o Mission Patch Panel e traz uma **marca d'água invisível** (camada oculta no SVG, pixels no PNG), que o botão **Verificar uma imagem** encontra.
- Compartilhamento por código ou arquivo de configuração, predefinições pessoais, desfazer / refazer.

> 🛰️ **Inspiração:** a ideia era retomar um pouco os códigos visuais dos emblemas de missão da NASA e do CNES (insígnia redonda, céu estrelado, letras metálicas). Projeto independente, sem vínculo nem afiliação com esses órgãos; seus logotipos oficiais não são usados nem reproduzidos.

## 🎨 Exemplos

Vinte emblemas feitos com a ferramenta, para equipes espaciais e de TI, mas também comércio, finanças, saúde, formação, cozinha, logística, fazendas e clubes esportivos: formas, molduras, cores, cenas e fundos diferentes. Os SVG editáveis estão em [`docs/examples/`](docs/examples).

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/examples/ops-engrenage.png" width="170" alt="Exemplo OPS"><br><sub>OPS</sub></td>
    <td align="center"><img src="docs/examples/terre-globe.png" width="170" alt="Exemplo SAT"><br><sub>SAT</sub></td>
    <td align="center"><img src="docs/examples/globe-octogone.png" width="170" alt="Exemplo GEO"><br><sub>GEO</sub></td>
    <td align="center"><img src="docs/examples/soc-bouclier.png" width="170" alt="Exemplo SOC"><br><sub>SOC</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/net-hexagone.png" width="170" alt="Exemplo NET"><br><sub>NET</sub></td>
    <td align="center"><img src="docs/examples/dev-pentagone.png" width="170" alt="Exemplo DEV"><br><sub>DEV</sub></td>
    <td align="center"><img src="docs/examples/mnt-etoile.png" width="170" alt="Exemplo MNT"><br><sub>MNT</sub></td>
    <td align="center"><img src="docs/examples/eco-ocean.png" width="170" alt="Exemplo ECO"><br><sub>ECO</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/lab-desert.png" width="170" alt="Exemplo LAB"><br><sub>LAB</sub></td>
    <td align="center"><img src="docs/examples/hr-jour.png" width="170" alt="Exemplo HR"><br><sub>HR</sub></td>
    <td align="center"><img src="docs/examples/cloud-rond.png" width="170" alt="Exemplo CLD"><br><sub>CLD</sub></td>
    <td align="center"><img src="docs/examples/lancement.png" width="170" alt="Exemplo LCH"><br><sub>LCH</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/sales-ville.png" width="170" alt="Exemplo SALES"><br><sub>SALES</sub></td>
    <td align="center"><img src="docs/examples/fin-hexagone.png" width="170" alt="Exemplo FIN"><br><sub>FIN</sub></td>
    <td align="center"><img src="docs/examples/care-jour.png" width="170" alt="Exemplo CARE"><br><sub>CARE</sub></td>
    <td align="center"><img src="docs/examples/edu-bouclier.png" width="170" alt="Exemplo EDU"><br><sub>EDU</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/examples/chef-etoile.png" width="170" alt="Exemplo CHEF"><br><sub>CHEF</sub></td>
    <td align="center"><img src="docs/examples/log-pentagone.png" width="170" alt="Exemplo LOG"><br><sub>LOG</sub></td>
    <td align="center"><img src="docs/examples/agri-montagnes.png" width="170" alt="Exemplo AGRI"><br><sub>AGRI</sub></td>
    <td align="center"><img src="docs/examples/club-octogone.png" width="170" alt="Exemplo CLUB"><br><sub>CLUB</sub></td>
  </tr>
</table>
</div>

## 🚀 Uso

Abra o `index.html` em um navegador recente. Sem instalação, sem rede: as fontes estão embutidas e as configurações ficam no seu navegador.

> Ferramenta fornecida como está, sem garantia: nem todas as funções foram validadas manualmente, e comportamentos inesperados podem ocorrer.

## 🐞 Um bug, uma ideia, uma pergunta?

Os retornos são preciosos: abra uma [issue](https://github.com/d3fqon/mission-patch-panel/issues/new). Uma ⭐ no repositório sempre agrada.

## ☕ Apoiar o projeto

O Mission Patch Panel é gratuito e continuará sendo. Por trás de cada emblema há horas de testes, pixels movidos ao décimo de milímetro e cafés (com moderação). Se a ferramenta foi útil para a sua equipe, um pequeno gesto ajuda a mantê-la viva.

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

Sem moedas no bolso? Uma ⭐ no repositório, um bug relatado ou uma palavra a um colega ajudam do mesmo jeito.

## 🛂 Controle de exportação e criptografia

O Mission Patch Panel é publicado como código aberto, de livre acesso ao público. A ferramenta funciona **inteiramente no navegador**, não envia nenhum dado, **não contém criptografia** e não usa cifragem: desenha imagens vetoriais e as exporta. Pelo que o autor sabe, ela se enquadra portanto nas isenções previstas para software de acesso público, na Europa e nos Estados Unidos ([detalhes em NOTICE](NOTICE)). Nenhuma classificação oficial foi solicitada.

O campo « Aviso de controle de exportação » da ferramenta é um simples **texto livre**, adicionado aos metadados dos arquivos exportados: cada usuário o preenche sob sua responsabilidade e continua sendo o único responsável por respeitar as leis do seu país, as regras internas da sua organização, as sanções e os embargos para os logotipos que divulga. Este aviso é informativo e não constitui aconselhamento jurídico.

## 📜 Licença

- A ferramenta: **GNU GPL v3** ([LICENSE](LICENSE)), com [condições adicionais](NOTICE): um fork mantém a menção do autor, exibe « Baseado no Mission Patch Panel, criado por d3fqon » com o link do projeto, identifica-se como versão modificada e adota outro nome.
- **Seus logotipos e imagens** criados com a ferramenta pertencem a você: a GPL não se aplica às suas criações, inclusive profissionais.
- Fontes: Michroma e Aldrich, SIL OFL 1.1. Ícones: Phosphor Icons (MIT) e Material Symbols (Apache-2.0). Cada um mantém sua própria licença (textos completos: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)).

© 2026 d3fqon, criador do Mission Patch Panel.
