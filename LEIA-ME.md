# Primeiros Passos na Google Play: passo a passo

O app é um site. A ferramenta gratuita PWABuilder (da Microsoft) embrulha esse site num
app Android (TWA). Você não precisa instalar o Android Studio.

## O que tem nesta pasta

| Arquivo | Para quê |
|---|---|
| `index.html` | O app |
| `manifest.webmanifest` | Nome, cores, ícones: o PWABuilder lê daqui |
| `sw.js` | Faz o app abrir sem internet (a Play exige) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ícones (o "maskable" é o que o Android recorta em círculo) |
| `apple-touch-icon.png` | Ícone do iPhone (a mesma pasta serve para os dois) |
| `privacidade.html` | Política de privacidade (a Play exige um link) |
| `.well-known/assetlinks.json` | Prova que o app e o site são seus. Preencher no passo 4 |
| `.nojekyll` | Só para o GitHub Pages não esconder a pasta `.well-known` |
| `play-destaque-1024x500.png` | Imagem de destaque da ficha na Play (não precisa subir no site) |

## 1. Antes de subir

Abra `privacidade.html` e troque as duas ocorrências de `SEU-EMAIL-AQUI` pelo e-mail de contato.

## 2. Hospedar a pasta

Netlify Drop (app.netlify.com/drop) ou GitHub Pages, como na versão do iPhone.
Pode ser o mesmo site: esta pasta já serve para o iPhone também.

Confira no navegador do computador:
- `https://SEU-SITE/` abre o app
- `https://SEU-SITE/privacidade.html` abre a política
- `https://SEU-SITE/.well-known/assetlinks.json` abre o arquivo (mesmo com os textos "TROCAR")

**Atenção:** o app precisa estar na raiz do domínio (`https://nome.netlify.app/`), não numa
subpasta. No GitHub Pages, o endereço `https://usuario.github.io/repositorio/` é subpasta e o
`assetlinks.json` não funciona lá. Use o Netlify, ou um repositório chamado `usuario.github.io`.

## 3. Gerar o app Android no PWABuilder

1. Abra pwabuilder.com, cole o endereço do site e clique em **Start**.
2. Clique em **Package for stores** → **Android** → **Generate Package**.
3. Em **Package ID**, use algo como `com.seunome.primeirospassos`. **Anote: não dá para mudar depois.**
4. Deixe **Signing key** em "New" e preencha os dados. Baixe o .zip.
5. **Guarde o .zip num lugar seguro (Drive, pen drive).** Dentro dele está o arquivo `.keystore`
   e as senhas (`signing-key-info.txt`). Sem eles você nunca mais consegue atualizar o app.

## 4. Ligar o app ao site

No .zip há um `assetlinks.json` já preenchido. Copie o conteúdo dele por cima de
`.well-known/assetlinks.json` desta pasta e suba a pasta de novo.

(Depois do passo 6, a Play Console mostra uma segunda impressão digital em
**Configuração → Integridade do app → Assinatura de apps**. Adicione-a também na lista
`sha256_cert_fingerprints`, separada por vírgula, e suba de novo. Sem isso o app aparece com
uma barra de endereço no topo.)

## 5. Conta de desenvolvedor

play.google.com/console: taxa única de US$ 25, com verificação de identidade.

## 6. Publicar

1. **Criar app** → nome "Primeiros Passos", idioma Português (Brasil), App, Gratuito.
2. Envie o arquivo `.aab` do .zip.
3. Preencha a ficha:
   - Descrição curta: *Mamadas, sono, fraldas, vacinas e marcos do seu bebê, num lugar só.*
   - Ícone 512x512: `icon-512.png`
   - Imagem de destaque: `play-destaque-1024x500.png`
   - Pelo menos 2 capturas de tela do app no celular (tire no próprio Android)
   - Política de privacidade: `https://SEU-SITE/privacidade.html`
4. **Segurança dos dados:** o app não coleta nem compartilha dados (tudo fica no aparelho).
5. **Público-alvo:** adultos (18+). O app é para pais, não para crianças.

**Contas pessoais novas:** a Google exige um **teste fechado com pelo menos 12 pessoas durante
14 dias seguidos** antes de liberar a versão pública. Convide familiares e amigos pelo e-mail
da conta Google deles.

## Atualizar o app depois

Mudanças no app = subir a pasta de novo no site. O app da Play pega sozinho, sem gerar
outro .aab. Antes de subir, troque `primeiros-passos-v1` para `v2` (e assim por diante)
no `sw.js`, para os celulares baixarem a versão nova.
