# PCYES — v3

E-commerce da PCYES — hardware, periféricos, computadores e edições
exclusivas. Aplicação SPA (Single Page Application): as páginas são
componentes React renderizados em runtime; o `index.html` é apenas o
ponto de entrada.

## Stack

| Camada      | Tecnologia                                        |
| ----------- | ------------------------------------------------- |
| Build / dev | Vite 6                                            |
| UI          | React 18 + TypeScript                             |
| Roteamento  | React Router 7 (`createBrowserRouter`)            |
| Estilo      | Tailwind CSS 4 + tokens em `src/styles/theme.css` |
| Componentes | Radix UI (primitivos em `src/app/components/ui/`) |
| Animação    | `motion`                                          |
| Ícones      | `lucide-react`                                    |

## Como rodar

### Local

```bash
npm install
npm run dev      # http://localhost:5173
```

### Docker

Alternativa ao setup local — não precisa de Node instalado na máquina.

```bash
docker compose up --build
```

### Scripts

| Script              | Descrição                          |
| ------------------- | ---------------------------------- |
| `npm run dev`       | Servidor de desenvolvimento (Vite) |
| `npm run build`     | Build de produção em `dist/`       |
| `npm run typecheck` | Checagem de tipos (`tsc --noEmit`) |

## Estrutura

```
src/
  main.tsx              Ponto de entrada
  app/
    App.tsx             RouterProvider
    routes.tsx          Definição das rotas
    components/         Componentes e páginas
      ui/               Primitivos de UI (button, dialog, input...)
      media/            Componente de imagem com fallback
      icons/            SVGs de bandeiras de cartão
    pages/              Páginas institucionais
    styles/             CSS global, tema e fontes
public/                 Imagens estáticas
```

## Dados de produto

O catálogo segue uma arquitetura de três camadas:

1. **`src/app/components/productsData.ts`** — fonte única de verdade.
   Interface `Product` tipada e um array com o catálogo (~509 produtos).
   Exporta também `categories`, `allTags` e `brands`.
2. **`productEnhancements.ts`** — valores derivados: desconto, preço no
   PIX, parcelamento e formatação BRL.
3. **`productPresentation.ts`** — apresentação derivada: swatches de
   cor, mídia de hover e links de catálogo.

Os componentes importam `allProducts` dessa fonte única — para alterar
o catálogo, edita-se um único arquivo. O catálogo é estático, sem API.

## Rotas

Definidas em `src/app/routes.tsx`: `/` (home), `/produtos`,
`/produto/:id`, `/carrinho`, `/checkout`, `/pre-venda`, `/perfil` e as
páginas institucionais (`/quem-somos`, `/faq`, `/termos-de-uso`, etc.).

## Deploy

Vercel. As subpastas de `public/` precisam estar listadas em
`prototypePublicRoots` no `vite.config.ts`, caso contrário retornam 404.
