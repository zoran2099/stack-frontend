# Visao geral da stack front-end

Este documento inicia a arquitetura de referencia para orientar projetos front-end. A stack deve ser tratada como um conjunto de decisoes, nao como uma lista fixa de ferramentas.

## Objetivo

Definir uma base tecnica para criar, evoluir e governar projetos front-end com consistencia entre equipes, produtos e Design System.

## Principios

- **Padronizar o essencial:** reduzir divergencia em linguagem, estrutura, testes, documentacao e CI.
- **Permitir variacao controlada:** escolher Next.js, Vite ou outra abordagem conforme o tipo de produto.
- **Design System como plataforma:** componentes, tokens, temas, acessibilidade e documentacao devem ser ativos de engenharia.
- **Performance por padrao:** bundle, rendering, imagens, fontes, cache e Web Vitals entram na arquitetura inicial.
- **Acessibilidade como requisito:** componentes e fluxos devem mirar WCAG 2.1 AA ou superior.
- **Governanca leve:** decisoes importantes devem virar ADRs, checklists e criterios de revisao.

## Stack base recomendada

| Camada | Recomendacao inicial | Papel |
| --- | --- | --- |
| Linguagem | TypeScript | Contrato de tipos, seguranca e DX |
| UI | React | Modelo principal de componentes |
| Framework app SSR/hibrido | Next.js | SSR, SSG, rotas, otimizacoes, BFF leve |
| Framework SPA/tooling | Vite | SPAs, ferramentas internas, bibliotecas e prototipos |
| Package manager | pnpm | Monorepo, performance e instalacao deterministica |
| Monorepo | Turborepo ou Nx | Orquestracao de apps, libs e Design System |
| Component docs | Storybook | Desenvolvimento isolado, docs, testes visuais |
| Portal docs | VitePress ou Docusaurus | Guias para consumidores, arquitetura e Design System |
| Design tokens | Style Dictionary ou Tokens Studio pipeline | Fonte de verdade entre design e codigo |
| Estilo | CSS Modules, CSS Variables, PostCSS/Tailwind quando fizer sentido | Estilo performatico e temavel |
| Estado servidor | TanStack Query | Cache, sync e fetch assicrono |
| Estado cliente | Zustand ou Context seletivo | Estado local/global simples |
| Formularios | React Hook Form + Zod | Validacao tipada e ergonomia |
| Testes unitarios | Vitest | Testes rapidos em TS |
| Testes componentes | Testing Library | Comportamento de componentes |
| Testes e2e | Playwright | Fluxos reais no navegador |
| Qualidade | ESLint, Prettier, TypeScript strict | Consistencia e prevencao de regressao |
| CI/CD | GitHub Actions, Azure DevOps ou equivalente | Build, testes, release e publicacao |
| Observabilidade | Web Vitals, logs front-end, Sentry ou equivalente | Monitoramento de UX e erros |

## Tipos de projeto

### Aplicacao com SEO, SSR ou conteudo publico

Usar Next.js quando o produto precisar de SEO, renderizacao server-side, paginas publicas, cache por rota, internacionalizacao forte ou integracao server/client mais proxima.

### Sistema interno ou SPA operacional

Usar Vite + React quando o produto for predominantemente autenticado, operacional, com pouca necessidade de SEO e foco em velocidade de desenvolvimento.

### Biblioteca de componentes ou Design System

Usar Vite para build de pacote, Storybook para desenvolvimento e documentacao tecnica, e portal dedicado para guias de consumo.

### Documentacao

Usar VitePress ou Docusaurus para documentacao estruturada, versionada e pesquisavel. Storybook deve documentar componentes; o portal deve documentar uso, governanca, instalacao, migracoes e guidelines.

## Frentes de arquitetura

1. **Design System:** tokens, temas, componentes, composicao, acessibilidade, versionamento e changelog.
2. **Arquitetura de aplicacao:** rotas, layouts, data fetching, estado, erros, permissoes e configuracao.
3. **Qualidade:** lint, tipos, testes, coverage, testes visuais e gates de CI.
4. **Performance:** bundle budget, code splitting, lazy loading, Web Vitals, imagens, fontes e cache.
5. **Acessibilidade:** teclado, foco, contraste, semantica, leitores de tela e reduced motion.
6. **Governanca:** ADRs, matriz de decisao, revisao tecnica, ownership e ciclo de release.
7. **Documentacao:** guia de instalacao, guia do consumidor, API reference, exemplos e playbooks.

## Proximos documentos sugeridos

- `01-matriz-de-decisao-stack.md`
- `02-arquitetura-design-system.md`
- `03-checklist-performance-front-end.md`
- `04-checklist-acessibilidade.md`
- `05-guia-documentacao-componentes.md`
- `06-playbook-governanca-front-end.md`
- `07-template-adr.md`

