# Sleepzios — site + validação de keys online

Site estático (PWA) com a tela de key em `index.html` e o painel em `painel.html`.
A validação da key **não é mais local**: `index.html` envia a key para a API publicada na
Manus e só libera o painel quando o servidor responde que ela é válida.

## O que mudou

| Antes | Agora |
| --- | --- |
| Uma key fixa (`ACCESS_KEY`) dentro do `index.html` | Nenhuma key no código. A validação é feita pela API. |
| Qualquer pessoa que abrisse o código-fonte via a senha | A key só existe no banco de dados do servidor |
| Sem controle de expiração | A API recusa keys expiradas e desativadas |

O layout, as cores, a animação de chuva e todos os textos originais foram mantidos.
Nenhum botão, link ou tela de "pegar key" foi adicionado.

## Onde fica a URL da API

No `index.html`, dentro do `<script>`, existe uma única linha para configurar:

```js
const API_URL = "https://SEU-BACKEND-AQUI/api/validate-key";
```

Ela já vem preenchida com a URL do painel publicado na Manus. Se você publicar o backend em
outro domínio no futuro, troque apenas essa linha.

## Como publicar na Vercel

O projeto não tem build: são arquivos estáticos na raiz. Qualquer um dos caminhos abaixo
funciona.

### Opção 1 — Enviar a pasta (mais rápido)

1. Acesse https://vercel.com/new
2. Escolha a aba de upload e arraste a pasta descompactada (a que contém `index.html`).
3. Framework Preset: **Other**. Build Command: vazio. Output Directory: vazio.
4. Clique em **Deploy**.

### Opção 2 — GitHub

1. Crie um repositório e envie estes arquivos para a raiz dele.
2. Na Vercel, **Add New -> Project -> Import** o repositório.
3. Framework Preset: **Other**, sem build command.
4. **Deploy**.

### Opção 3 — Vercel CLI

```bash
npm i -g vercel
cd sleepzios
vercel --prod
```

## Estrutura

```
index.html        tela da key (chama a API)
painel.html       painel liberado após a validação
manifest.json     PWA (start_url aponta para index.html, para a key ser sempre pedida)
sw.js             service worker
icon.png          ícone do PWA
A1.png A3.png P2.png   imagens usadas pelo painel
vercel.json       cabeçalhos de cache/content-type
```

## Observações

- O `start_url` do `manifest.json` foi alterado para `./index.html`. Antes ele abria
  `painel.html` direto, o que pulava a tela da key quando o site era instalado como app.
- O `vercel.json` evita cache agressivo de HTML, `manifest.json` e `sw.js`, para que
  atualizações cheguem aos usuários assim que você publicar.
- A API responde com CORS liberado, então não é necessário nenhum proxy na Vercel.
- Se a API estiver fora do ar, a tela mostra `ERRO DE CONEXÃO. TENTE NOVAMENTE.`
  (a key não é aceita em nenhuma hipótese sem resposta do servidor).
