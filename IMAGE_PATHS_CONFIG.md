# Configuração de Caminhos de Imagem - CHZ PRIV

## 📍 Estrutura de Diretórios

```
panel_pwa/
├── index.html              (página de login)
├── panel.html              (painel principal)
├── manifest.json           (configuração PWA)
├── sw.js                   (service worker)
├── icon.png                (ícone da aplicação)
├── netlify.toml            (configuração Netlify)
├── _redirects              (redirecionamentos)
└── IMAGE_PATHS_CONFIG.md   (este arquivo)
```

---

## 🖼️ Caminhos de Imagem Configurados

### 1. **Ícone da Aplicação**

#### Localização
- **Arquivo:** `icon.png`
- **Caminho relativo:** `./icon.png`
- **Tamanho recomendado:** 512x512 px (mínimo 192x192)

#### Referências no Projeto

**manifest.json:**
```json
"icons": [
  {
    "src": "./icon.png",
    "sizes": "192x192",
    "type": "image/png",
    "purpose": "any"
  },
  {
    "src": "./icon.png",
    "sizes": "512x512",
    "type": "image/png",
    "purpose": "maskable"
  }
]
```

**index.html:**
```html
<link rel="apple-touch-icon" href="icon.png">
```

**panel.html:**
```html
<link rel="apple-touch-icon" href="icon.png">
```

**sw.js:**
```javascript
const ASSETS = [
  'icon.png'  // Cacheado automaticamente
];
```

---

### 2. **Avatar de Autenticação (index.html)**

#### Localização
- **Arquivo:** URL externa
- **URL:** `https://is.gd/w28bGO/image.png`
- **Elemento:** `<img src="https://is.gd/w28bGO/image.png" alt="Avatar" id="authImg">`

#### Notas
- ⚠️ Imagem externa (não cacheada automaticamente)
- Para melhor performance offline, considere fazer download local
- Localização no HTML: `index.html`, linha 44

#### Alternativa Local
Se desejar usar imagem local:
1. Salve a imagem como `avatar.png` no diretório `panel_pwa/`
2. Atualize o HTML:
```html
<img src="avatar.png" alt="Avatar" id="authImg">
```
3. Adicione ao manifest.json:
```json
{
  "src": "./avatar.png",
  "sizes": "90x90",
  "type": "image/png",
  "purpose": "any"
}
```
4. Adicione ao sw.js:
```javascript
const ASSETS = [
  'avatar.png'
];
```

---

## 🔧 Estratégia de Caminhos

### Caminhos Relativos vs Absolutos

| Tipo | Exemplo | Quando Usar | Vantagem |
|------|---------|-------------|----------|
| Relativo | `./icon.png` | Sempre | Funciona em qualquer contexto |
| Relativo simples | `icon.png` | Recomendado | Mais limpo, equivalente a `./` |
| Absoluto | `/icon.png` | Nunca | Quebra em subdomínios |
| URL externa | `https://...` | Apenas CDN | Requer conexão |

### Recomendação
✅ **Use caminhos relativos simples** (`icon.png` em vez de `./icon.png`)

---

## 📱 Suporte a Diferentes Plataformas

### Android
- Lê `icon.png` do manifest
- Tamanho: 192x192 ou 512x512
- Formato: PNG com transparência

### iOS
- Lê `apple-touch-icon` do HTML
- Tamanho: 180x180 recomendado
- Formato: PNG sem transparência (fundo sólido)

### Desktop (Chrome/Edge)
- Lê `icon.png` do manifest
- Tamanho: 192x192 mínimo
- Formato: PNG com transparência

---

## 🎨 Otimização de Imagens

### Tamanhos Recomendados

```
icon.png (ícone principal):
- 192x192 px (para Android home screen)
- 512x512 px (para splash screen)
- Formato: PNG-8 ou PNG-24 com transparência
- Peso: < 50 KB

avatar.png (se usar local):
- 90x90 px (tamanho atual no painel)
- Formato: PNG ou JPEG
- Peso: < 20 KB
```

### Ferramentas Recomendadas
- **ImageOptim** (macOS)
- **TinyPNG** (online)
- **ImageMagick** (CLI)
- **ffmpeg** (CLI para conversão)

---

## 🔄 Fluxo de Cache do Service Worker

```
1. Primeira visita
   └─> Service Worker instala
   └─> Faz cache de: index.html, panel.html, manifest.json, icon.png
   └─> Usuário pode instalar app

2. Visitas subsequentes
   └─> Carrega do cache (rápido)
   └─> Verifica atualizações em background
   └─> Se houver mudança, atualiza cache

3. Offline
   └─> Carrega tudo do cache
   └─> Imagens externas não funcionam
   └─> App funciona normalmente
```

---

## 🚀 Deployment

### Netlify
```toml
# netlify.toml
[build]
  publish = "."

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

**Caminhos funcionam:** ✅ Relativos (recomendado)

### GitHub Pages
```
https://username.github.io/repo/
```

**Caminhos funcionam:** ✅ Relativos (recomendado)

### Servidor Personalizado
```
https://seu-dominio.com/
```

**Caminhos funcionam:** ✅ Relativos (recomendado)

---

## ✅ Checklist de Validação

- [x] icon.png presente no diretório
- [x] Caminhos relativos em manifest.json
- [x] Caminhos relativos em index.html
- [x] Caminhos relativos em panel.html
- [x] Service Worker cacheia imagens
- [x] Apple touch icon configurado
- [x] Tamanhos de ícone corretos
- [x] Formato PNG com transparência

---

## 🔗 Referências

- [Web App Manifest Icons](https://www.w3.org/TR/appmanifest/#icons-member)
- [Apple Web App Icons](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html)
- [Image Optimization Guide](https://web.dev/image-optimization/)

---

**Última atualização:** 16 de Abril de 2026  
**Versão:** 1.0
