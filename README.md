# NexusThe

Plataforma web para gestão de micro e pequenas empresas, oferecendo landing pages personalizadas por categoria (salão de beleza, oficina mecânica, clínica dental, pet shop, restaurante, advocacia) e painel administrativo completo.

## Stack

- React 19 + Vite 8
- React Router DOM 7
- Chart.js 4
- TypeScript / JavaScript
- Deploy automático via Vercel

## Desenvolvimento local

```bash
npm install
npm run dev
```

O app sobe em `http://localhost:5173`.

## Build de produção

```bash
npm run build
npm run preview
```

A saída fica em `dist/`, pronta para deploy estático.

## Estrutura do projeto

```
src/
├── assets/          # Imagens e ícones versionados
├── client/          # Painel administrativo
│   ├── components/  # UI compartilhada (Sidebar, Toast, StatCard...)
│   ├── layouts/     # DashboardLayout
│   └── pages/       # Dashboard, PerfilEmpresa, Relatórios, Financeiro...
├── components/      # Componentes da landing page (CookieBanner, SEOHead...)
├── hooks/           # useScrollReveal, useTheme
├── pages/           # LandingPage
├── App.jsx          # Rotas principais
└── main.jsx         # Entry point
public/              # Assets estáticos servidos diretamente
```

## Deploy

O repositório está conectado ao Vercel. Cada push na branch principal dispara build e deploy automaticamente. A configuração vive em `vercel.json` na raiz.

## Licença

Proprietário — todos os direitos reservados.