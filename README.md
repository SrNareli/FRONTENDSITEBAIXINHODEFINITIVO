# baixinho-precos-frontend

Frontend do MVP Baixinho — React + Vite + Tailwind. Pronto para deploy no Netlify.

Backend esperado (SITEBAIXINHOBACK) em:
https://baixinho-api.onrender.com

## Como usar localmente

1. Instalar dependências:
   npm install

2. Rodar em desenvolvimento:
   npm run dev

3. Criar build:
   npm run build

## Deploy no Netlify

1. Crie repositório no GitHub e envie o código:
   git init
   git add .
   git commit -m "frontend baixinho-precos-frontend"
   git branch -M main
   git remote add origin https://github.com/<SEU_USUARIO>/baixinho-precos-frontend.git
   git push -u origin main

2. No Netlify:
   - Import from GitHub
   - Build command: npm run build
   - Publish directory: dist
   - Site name: baixinho-precos-frontend (ou outro disponível)

Se precisar que eu altere a URL da API apontada em src/App.jsx, diga a nova URL.
