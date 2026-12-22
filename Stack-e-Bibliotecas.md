# Stack e bibliotecas

## Stack exuberante em 13 camadas

[`stacks/exuberante.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/stacks/exuberante.json), Node >=22. `node src/cli.mjs stack --camadas base,movimento` devolve os comandos npm.

| Camada | Pacotes | Papel |
|---|---|---|
| `base` | next 16.4.6, react 19.3.1, react-dom 19.3.1, typescript, babel-plugin-react-compiler 1.0.0 (dev) | Framework de aplicação, React Server Components, View Transitions nativas do React 19.3; React Compiler ligado com reactCompiler: true no next.config, que memoiza sem useMemo à mão |
| `estilo-e-identidade` | tailwindcss 4.3.5, @tailwindcss/postcss 4.3.5, class-variance-authority, tailwind-merge, @fontsource-variable/inter, colorjs.io 0.7.1 (dev) | Tokens em @theme, OKLCH, container queries, @layer; variantes por cva; fonte variável própria (troque Inter por uma display com personalidade); Color.js só no build, para levar a paleta P3 a sRGB com toGamut e registrar a razão de cada par de cor |
| `componentes` | shadcn 4.23.1, @base-ui/react 1.9.0, cmdk 1.1.1, @floating-ui/react, sonner, vaul, react-resizable-panels 4.27.0 | Registro shadcn sobre Base UI, paleta de comandos, popovers, toasts, gavetas e painéis redimensionáveis (Group, Panel e Separator na 4.x; lista, visualização e detalhe que a pessoa ajusta, com abas no celular) |
| `movimento` | motion 14.14.0, gsap 3.15.1, lenis, @rive-app/react-canvas 4.41.0, @lottiefiles/dotlottie-react 0.22.3, @paper-design/shaders-react 0.0.83 | Escada: CSS e nativo, depois Motion (mola, gesto, pinça, presença), depois GSAP com ScrollTrigger, SplitText, Flip, MorphSVG e DrawSVG (todos no pacote gsap); Rive com view model para animação dirigida por dado; dotLottie para loop sem interação; Paper Shaders em versão exata (0.0.x) para superfície da marca com função, com StaticMeshGradient de reserva |
| `dados-e-paineis` | echarts 6.1.0, @number-flow/react 0.6.2, uplot, @observablehq/plot, d3, @tanstack/react-table, @tanstack/react-virtual, @tanstack/react-query, zustand, nuqs | Gráficos pela pergunta, KPI animado, série ao vivo, tabela virtualizada, dado de servidor, estado compartilhado e estado na URL |
| `grafos-e-fluxos` | @xyflow/react 12.12, elkjs 0.12.2, sigma 4.0.6, graphology 0.26.0, graphology-layout-forceatlas2 0.10.1, @cosmos.gl/graph 3.6.1 | Orquestrador com harness, editor de fluxo organizado em camadas pelo ELK em Web Worker (flowLayout; licença EPL-2.0 ou GPL-3.0), grafo de conhecimento em WebGL e modo massivo na GPU |
| `3d-e-imersao` | three 0.187, @react-three/fiber 9.8, @react-three/drei 10.7, @react-three/rapier 2.2, @react-three/xr 6.6, @react-three/postprocessing | Herói 3D, vitrine, física e realidade virtual, sempre sob demanda |
| `fluxos-agenticos` |  | O Node extrai capítulos da execução e escolhe a composição pelo grafo. Circuito e órbita desenham as entregas em Canvas 2D com etapas inspecionáveis em HTML. A cronologia em SVG e CSS mostra todas as tentativas. As três vistas compartilham o relógio de reprodução offline. |
| `sistemas-vivos` | pixi.js 8.23.0, simple-icons 16.39.0 (dev) | Sistema em operação com muitos elementos ao mesmo tempo: Canvas 2D e WebGL2 nativos cobrem até 3.000 sprites e 1 milhão de pontos sem biblioteca (medido em 02/12/2026); PixiJS entra acima de 3.000 sprites com clique por elemento, com @pixi/react 9.0 num produto React; simple-icons só no build, para logos de marca. Plano e página de referência em node src/cli.mjs sistema-vivo |
| `mapas` | maplibre-gl 6.20.0, deck.gl 9.4.2, pmtiles 4.5.0 | Mapa vetorial sem chave com PMTiles no R2 (maplibregl.addProtocol com o Protocol do pmtiles) ou tiles do OpenFreeMap, e camadas de centenas de milhares de pontos no deck.gl |
| `formularios` | react-hook-form, zod, valibot | Regra do campo escrita uma vez para navegador e servidor |
| `icones-e-midia` | lucide-react 1.85.0, @iconify/react 6.0.4, @phosphor-icons/react, @vidstack/react 1.15.7, sharp 0.35.6 (dev), svgo 4.1.0 (dev) | Uma família de ícones por projeto, Iconify para o que falta, vídeo com player próprio, esteira AVIF e SVG otimizado |
| `qualidade` | @playwright/test 1.65 (dev), vitest (dev), @biomejs/biome (dev), storybook 10.6.10 (dev) | Captura em 390 e 1440 px, testes de peça e catálogo visual (Storybook na 10.6 enquanto a 11, de 01/12/2026, fica em observação; o mesmo catálogo de componentes serve de repertório para tela montada pelo agente) |

### Regras de carregamento

- Tudo o que é pesado entra por import() ao chegar na tela, nunca no First Load.
- Uma assinatura de movimento por página, no herói.
- Física e realidade virtual só depois do botão.
- ECharts com dispose ao sair da tela; echarts.connect entre visões com o mesmo eixo de tempo.
- Patches e minors sem quebra sobem juntos num PR; cada major sobe sozinha, com a nota de migração lida antes.
- Major com menos de 30 dias fica em observação; em 0.x, cada minor conta como major.

Carregam por `import()` só quando chegam na tela: three, @react-three/fiber, @react-three/drei, @react-three/rapier, @react-three/xr, gsap, echarts, sigma, @cosmos.gl/graph, maplibre-gl, deck.gl, pmtiles, @xyflow/react, elkjs, @rive-app/react-canvas, @lottiefiles/dotlottie-react, @paper-design/shaders-react, pixi.js.

## Catálogo de 175 bibliotecas

[`bibliotecas/catalogo.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/bibliotecas/catalogo.json): id, nome, categoria, URL oficial, pacote npm, versão quando conferida e nível.

| Nível | Quantidade | Significado |
|---|---|---|
| núcleo | 44 | Entra em todo projeto da stack exuberante |
| quando-a-tela-pedir | 59 | Entra quando a peça pede: painel pesado, mapa, cena, editor, offline |
| alternativa | 72 | Equivalente de outra família; escolha de projeto |

O guia [`bibliotecas/guia-dez-bibliotecas-20260922.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/bibliotecas/guia-dez-bibliotecas-20260922.md) traz, para cada uma das dez bibliotecas principais, o que faz, por que entra, o comando de instalação e um prompt pronto.

## TypeScript 6 e 7

O domínio [Código e stack](Dominio-Codigo) traz `tsconfigFor` (seis cenários, catorze chaves de rigor), `deprecatedOptions` (o que o 7.0 removeu), `runStrategy` (`node arquivo.ts` ou tsx), `tokensToTypes`, `variantPropsType`, `buttonStateMachine`, `agentTypeLoop` e `preDeployChecks`. Guia 40 e receita `typescript-interface-exuberante.md`.
