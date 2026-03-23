# HumanAI — Humanizador de Textos com IA

Site completo para humanizar textos gerados por inteligência artificial, powered by Claude AI.

## 🚀 Deploy no Netlify

### Opção 1 — Drag & Drop (mais rápido)
1. Acesse [app.netlify.com](https://app.netlify.com)
2. Faça login (ou crie uma conta gratuita)
3. Na página inicial, arraste a **pasta inteira** `humanizer-netlify/` para a área de deploy
4. Aguarde ~10 segundos — seu site estará online!

### Opção 2 — Via GitHub
1. Crie um repositório no GitHub e faça push desta pasta
2. No Netlify: **Add new site → Import an existing project → GitHub**
3. Selecione o repositório
4. Configurações:
   - **Publish directory:** `.` (ponto)
5. Clique em **Deploy site**

### Opção 3 — Netlify CLI
```bash
npm install -g netlify-cli
netlify login
cd humanizer-netlify
netlify deploy --prod --dir .
```

---

## 🔑 Como usar o site

1. Acesse o site publicado
2. Insira sua **chave da API Anthropic** (obtenha em [console.anthropic.com](https://console.anthropic.com))
3. Cole o texto gerado por IA no painel esquerdo
4. Escolha tom, nível de humanização e idioma
5. Clique em **Humanizar Texto**

> **Nota de segurança:** A chave API é armazenada apenas na sessão do navegador (`sessionStorage`) — nunca é enviada para servidores externos além da API da Anthropic.

---

## 📁 Estrutura do projeto

```
humanizer-netlify/
├── index.html      # Aplicação completa (single-file)
├── netlify.toml    # Configurações de deploy e headers de segurança
└── README.md       # Este arquivo
```

## ✨ Funcionalidades

- 🧬 **Humanização inteligente** via Claude Sonnet
- 🎭 **6 tons de escrita** (natural, formal, casual, acadêmico, criativo, jornalístico)
- ⚖️ **3 níveis de intensidade** (leve, moderado, intenso)
- 🌍 **3 idiomas** (Português, Inglês, Espanhol)
- 📊 **Estatísticas** de palavras e variação
- 📋 **Copiar com um clique**
- 🔒 **100% client-side** — nenhum dado armazenado em servidor
