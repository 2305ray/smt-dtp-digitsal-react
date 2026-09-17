[README.md](https://github.com/user-attachments/files/32348034/README.md)
# smt-dtp-digital-react

Tela de login do sistema DTP Digital (Prefeitura), com autenticação via **gov.br**. O fluxo cobre a tela inicial de entrada, escolha do tipo de acesso e páginas de termos de uso/políticas de privacidade. O projeto também traz um catálogo de componentes de UI (botões, inputs, select, dialog, checkbox, radio group, alerts/toast etc.) construídos como base própria de design system.

## 🚀 Tecnologias utilizadas

- React 19 + TypeScript
- Vite
- TanStack Router (roteamento baseado em arquivos, `src/routes`)
- TanStack Query (+ devtools)
- React Hook Form + Zod (`@hookform/resolvers`)
- Radix UI (base para os componentes de UI próprios em `src/components/ui`)
- Tailwind CSS v4 (`@tailwindcss/vite`)
- class-variance-authority (cva) + clsx + tailwind-merge
- cmdk, lucide-react

## 📦 Como rodar o projeto

```bash
# clone o repositório
git clone https://github.com/2305ray/smt-dtp-digital-react.git
cd smt-dtp-digital-react

# instale as dependências
npm install

# rode em modo desenvolvimento
npm run dev

# gerar build de produção
npm run build

# pré-visualizar o build
npm run preview

# rodar o lint
npm run lint
```

## 📁 Estrutura

- `src/routes` — rotas do TanStack Router (tela de login em `index.tsx`, tipo de acesso e termos em `Login/`)
- `src/components/ui` — componentes reutilizáveis (button, input, select, checkbox, radio group, popover, textarea, alerts/toast)
- `src/components/_headless` — variações "headless" dos componentes, usadas como base para os componentes de `ui`
- `src/components/testes` — telas de teste manual dos componentes de UI
- `src/integrations/tanstack-query` — provider e devtools do TanStack Query
