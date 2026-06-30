

Três tipos de documentação:
- Storybook **para:** Desenvolvedores e designers
- VitePress (Site de Documentação) **para:** Consumidores do DS, equipes de produto
- API Reference (Automated) **Público:** Desenvolvedores avançados, TypeScript IntelliSense



tela estilo land page
change log completo


TypeDoc integration para rich API docs

Algolia search no VitePress

Playground interativo 

API changelog automático

Video tutorials

i18n


- 🎨 **OKLCH Color Tokens** - Espaço de cor moderno e perceptualmente uniforme
- � ** Multi-tenancy &White-Label Theming** - API completa para temas customizáveis e multi-tenancy
- 🌓 **Theme Support** - Light/dark mode com detecção automática de preferência
- ♿ **Accessibility** - Componentes compatíveis com WCAG 2.1 AA
- 📦 **Tree-shakeable** - Importe apenas o que você precisa
- 🎯 **TypeScript 5.8** - Tipo seguro com IntelliSense completo
- 🎭 **CSS Variables** - Tematização e customização fáceis
- 🧩 **Slot System** - Composição avançada inspirada no FluentUI
- ✅ Biblioteca de componentes básicos pronto para uso
- ✅ **Integrações completas** com frameworks e bibliotecas da stack exempo  `@nextjs`, `@remix`, `@vite`, `@tailwind`...

- Componente com docs completas


- 🎯 **Consumer Guide** para as bibliotecas e frameworks da stack - React, Next.js App/Pages Router, Vite, Remix

- Getting Help com:
	- 📦 **Manual de Instalação** - Guia completo com Azure DevOps
	- 🚀 **Links Rápidos** - Navegação por toda a documentação
	- 🤖 **MCP Server** - Ajuda de AI assistants
	- 🐛 **GitHub Issues** - Report bugs
	- 💬 **Discussions** - Ask questions

- Instruções de instalação e configurações necessárias
- tela de links rápidos para toda documentação
- **Sistema de Feature Flags** inspirado no [Carbon Design System](https://github.com/carbon-design-system/carbon).
- Sessão para Integrações. Exe: Remix, Tailwind CSS, Vite. 
- Sessão para Guia completo de otimização de performance:
	- 📊 Bundle Size
	- 🌳 Tree-Shaking
	- 📦 Build Configuration
	- 🚀 Code Splitting
	- ⚡ Runtime Performance


-  Zero runtime overhead
-  Cache-friendly (arquivos .css estáticos)
-  Temas dinâmicos via CSS Variables


**SCSS + CSS Variables** para performance máxima? 

Virtualization para Listas Longas ?




Otimização Server-Side Rendering (SSR) e Next.js?


Use `Memoization` e `useCallback` para otimizar re-renders?



🔍 Bundle Analysis
- Gerar relatório de bundle $ pnpm vite-bundle-visualizer
- Webpack $ pnpm add -D webpack-bundle-analyzer


📊 Performance Monitoring
- Web Vitals:
	- Cumulative Layout Shift
	- First Input Delay
	- First Contentful Paint
	- Largest Contentful Paint
	- Time to First Byte
- React DevTools Profiler




## 🎯 Performance Checklist

### [](https://happy-sky-0ef42ac0f.6.azurestaticapps.net/iframe.html?id=getting-started-performance-guide--docs&viewMode=docs&globals=&args=#-build-time)✅ Build Time

- [ ] Tree-shaking habilitado (check `package.json` sideEffects)
- [ ] Minificação com Terser ou esbuild
- [ ] Code splitting por rota
- [ ] Lazy loading de componentes pesados (Calendar, DatePicker)
- [ ] Bundle analysis executado (tamanho < 100 KB inicial)

### [](https://happy-sky-0ef42ac0f.6.azurestaticapps.net/iframe.html?id=getting-started-performance-guide--docs&viewMode=docs&globals=&args=#-runtime)✅ Runtime

- [ ] CSS Variables para theming (não CSS-in-JS runtime)
- [ ] Virtualização para listas > 100 itens
- [ ] Memoization com `useMemo/useCallback`
- [ ] Imagens lazy loading
- [ ] Icons SVG inline (não PNG/JPG)

### [](https://happy-sky-0ef42ac0f.6.azurestaticapps.net/iframe.html?id=getting-started-performance-guide--docs&viewMode=docs&globals=&args=#-mobile)✅ Mobile

- [ ] `prefers-reduced-motion` respeitado
- [ ] Touch targets 44×44px mínimo
- [ ] Viewport meta tag configurada
- [ ] Fonts otimizadas (swap ou optional)

### [](https://happy-sky-0ef42ac0f.6.azurestaticapps.net/iframe.html?id=getting-started-performance-guide--docs&viewMode=docs&globals=&args=#-monitoring)✅ Monitoring

- [ ] Web Vitals tracking configurado
- [ ] React Profiler em desenvolvimento
- [ ] Bundle size CI check (< threshold)
- [ ] Lighthouse score > 90


📱 Mobile :
Reduce Motion
Touch Targets
Viewport Meta


Sistema de breakpoints responsivo garantindo layouts consistentes em todos os dispositivos.

Mais Sessões:  
- Design Tokens
    - Docs
    - Colors
    - Spacing
    - Typography
    - Border Radius
    - Shadows
    - Token Export
- Color System
    - 📋 Visão Geral
    - 🎯 Semantic Tokens
    - 🏢 BBTS Institucional
    - 🎨 Primitives - Foundation Layer
    - 💻 Exemplos de Uso
    - ♿ Acessibilidade



**Azure Static Web Apps**

estrutura é muito comum em ferramentas como:
- Docusaurus
- **VitePress**
- VuePress
- MkDocs

#### Glossário
TTL
OKLCH
Tailwind
SCSS
Style Dictionary
Vite
fallback para server
Remix
Cookie-based theme
NextJs
Imperative API
React Provider
prevenção de FOUC
HMR de tokens
Memoization
JSDoc
