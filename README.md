# FBT Downloader – Anúncios

Lista de anúncios lida pelo FBT Downloader (1.06 ou mais novo) a cada vez que o programa abre.

- `anuncios.json`: a lista em uso. Edite este arquivo para trocar os anúncios, sem precisar gerar instalador novo.
- `anuncios_exemplo.json`: modelo com todos os campos.

Campos de cada anúncio: `imagem` (PNG/JPG/GIF, de preferência 600x340), `link` (opcional), `peso` (opcional, padrão 1) e `tags` (opcional).
Tags: `youtube`, `tiktok`, `instagram`, `facebook`, `video`, `audio`, `vertical`. Anúncio sem tags aparece em qualquer download.

As imagens podem ficar numa pasta `imagens/` deste repositório e ser usadas pelo link raw:
`https://raw.githubusercontent.com/FabetaGames/FBT-Downloader-An-ncios/main/imagens/NOME.png`
