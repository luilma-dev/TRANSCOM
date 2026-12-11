# TRANSCOM — Site Institucional

Site institucional da **Transcom Transportes & Comércio**, especializada no transporte de cargas refrigeradas e congeladas.

🔗 **Publicação:** https://luilma-dev.github.io/TRANSCOM/

---

## Sobre o projeto

Landing page institucional construída com foco em apresentação da empresa, operação logística, serviços, parceiros e canais de contato (`#inicio`, `#sobre`, `#servicos`, `#parceiros` e `#contato`), seguindo as definições visuais registradas em [`DESIGN.md`](DESIGN.md).

### Ecossistema Transcom

Os projetos da Transcom estão divididos por responsabilidade:

- **Site Institucional (`TRANSCOM`)** — este repositório (presença web pública e apresentação da marca).
- **[ERP Transcom (`ERP-TRANSCOM`)](https://github.com/luilma-dev/ERP-TRANSCOM)** — sistema de gestão próprio em desenvolvimento (monorepo com `@transcom/web` e `@transcom/api`).

---

## Stack utilizada

- **Framework:** Next.js 15 (`output: "export"`) + React 19
- **Linguagem:** TypeScript
- **Estilização:** Tailwind CSS + `DM Sans` (`next/font/google`)
- **Ícones:** Lucide React
- **Deploy:** GitHub Actions → GitHub Pages ([`.github/workflows/deploy.yml`](.github/workflows/deploy.yml))

---

## Estrutura do repositório

- [`src/app/`](src/app/) — layout principal, estilos globais e página inicial
- [`src/components/`](src/components/) — componentes de marca, parceiros, animações de rolagem e seções
- [`src/lib/`](src/lib/) — utilitários compartilhados
- [`public/`](public/) — imagens, vídeos e ativos de marca
- [`tests/`](tests/) — testes de layout responsivo e comportamento de rolagem
- [`DESIGN.md`](DESIGN.md) — tokens de cor, tipografia e sistema visual

---

## Executar localmente

```bash
npm ci
npm run dev
```

Acesse `http://localhost:3000`.

### Build e verificação

```bash
npm run lint
npm run build
```

Com `output: "export"`, o build gera os arquivos estáticos em `./out`.