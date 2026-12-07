# Primeiros Passos

App (PWA) para acompanhar mamadas, sono, fraldas, vacinas e marcos do bebê.
Tudo fica salvo no próprio aparelho.

Publicado pelo GitHub Pages em **https://dttorres-creator.github.io/** (raiz do domínio,
necessário para o `/.well-known/assetlinks.json` do app Android/TWA).

| Arquivo | Para quê |
|---|---|
| `index.html` | O app |
| `manifest.webmanifest` | Nome, cores e ícones do PWA |
| `sw.js` | Cache offline. Ao mudar o app, suba a versão `primeiros-passos-vN` |
| `icon-*.png`, `apple-touch-icon.png` | Ícones (Android, iPhone, maskable) |
| `privacidade.html` | Política de privacidade (link exigido pela Play) |
| `.well-known/assetlinks.json` | Liga o app Android ao site (preencher após gerar o pacote) |
| `.nojekyll` | Faz o Pages servir a pasta `.well-known` |
| `loja/` | Imagens da ficha da Play Store (não fazem parte do app) |

Passo a passo da Play Store: [LEIA-ME.md](LEIA-ME.md).
