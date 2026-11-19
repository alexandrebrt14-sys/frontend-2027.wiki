# Stack e bibliotecas

## Stack exuberante em 11 camadas

[`stacks/exuberante.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/stacks/exuberante.json), Node >=22. `node src/cli.mjs stack --camadas base,movimento` devolve os comandos npm.

| Camada | Pacotes | Papel |
|---|---|---|
| `base` | next 16.4.6, react 19.3.1, react-dom 19.3.1, typescript | Framework de aplicação, React Server Components, View Transitions nativas do React 19.3 |
| `estilo-e-identidade` | tailwindcss 4.3.5, @tailwindcss/postcss 4.3.5, class-variance-authority, tailwind-merge, @fontsource-variable/inter | Tokens em @theme, OKLCH, container queries, @layer; variantes por cva; fonte variável própria (troque Inter por uma display com personalidade) |
| `componentes` | shadcn 4.23.0, @base-ui/react 1.9.0, cmdk 1.1.1, @floating-ui/react, sonner, vaul | Registro shadcn sobre Base UI, paleta de comandos, popovers, toasts e gavetas |
| `movimento` | motion 14.14.0, gsap 3.15.1, lenis, @rive-app/react-canvas, lottie-web | Escada: CSS e nativo, depois Motion (mola, gesto, pinça, presença), depois GSAP com ScrollTrigger (cinco ou mais peças amarradas à rolagem) |
| `dados-e-paineis` | echarts 6.1.0, @number-flow/react 0.6.2, uplot, @observablehq/plot, d3, @tanstack/react-table, @tanstack/react-virtual, @tanstack/react-query, zustand, nuqs | Gráficos pela pergunta, KPI animado, série ao vivo, tabela virtualizada, dado de servidor, estado compartilhado e estado na URL |
| `grafos-e-fluxos` | @xyflow/react 12.12, sigma 4.0.6, graphology 0.26.0, graphology-layout-forceatlas2 0.10.1, @cosmos.gl/graph 3.6.0 | Orquestrador com harness, grafo de conhecimento em WebGL e modo massivo na GPU |
| `3d-e-imersao` | three 0.187, @react-three/fiber 9.8, @react-three/drei 10.7, @react-three/rapier 2.2, @react-three/xr 6.6, @react-three/postprocessing | Herói 3D, vitrine, física e realidade virtual, sempre sob demanda |
| `mapas` | maplibre-gl, deck.gl, pmtiles | Mapa vetorial com PMTiles e camadas de centenas de milhares de pontos |
| `formularios` | react-hook-form, zod, valibot | Regra do campo escrita uma vez para navegador e servidor |
| `icones-e-midia` | lucide-react 1.76.0, @iconify/react 6.0.4, @phosphor-icons/react, @vidstack/react 1.15.7, sharp 0.35.5 (dev), svgo 4.1.0 (dev) | Uma família de ícones por projeto, Iconify para o que falta, vídeo com player próprio, esteira AVIF e SVG otimizado |
| `qualidade` | @playwright/test 1.65 (dev), vitest (dev), @biomejs/biome (dev), storybook (dev) | Captura em 390 e 1440 px, testes de peça e catálogo visual |

### Regras de carregamento

- Tudo o que é pesado entra por import() ao chegar na tela, nunca no First Load.
- Uma assinatura de movimento por página, no herói.
- Física e realidade virtual só depois do botão.
- ECharts com dispose ao sair da tela; echarts.connect entre visões com o mesmo eixo de tempo.
- Patches e minors sem quebra sobem juntos num PR; cada major sobe sozinha, com a nota de migração lida antes.
- Major com menos de 30 dias fica em observação; em 0.x, cada minor conta como major.

Carregam por `import()` só quando chegam na tela: three, @react-three/fiber, @react-three/drei, @react-three/rapier, @react-three/xr, gsap, echarts, sigma, @cosmos.gl/graph, maplibre-gl, deck.gl, @xyflow/react.

## Catálogo de 159 bibliotecas

[`bibliotecas/catalogo.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/bibliotecas/catalogo.json): id, nome, categoria, URL oficial, pacote npm, versão quando conferida e nível.

| Nível | Quantidade | Significado |
|---|---|---|
| núcleo | 42 | Entra em todo projeto da stack exuberante |
| quando-a-tela-pedir | 45 | Entra quando a peça pede: painel pesado, mapa, cena, editor, offline |
| alternativa | 72 | Equivalente de outra família; escolha de projeto |

O guia [`bibliotecas/guia-dez-bibliotecas-20260922.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/bibliotecas/guia-dez-bibliotecas-20260922.md) traz, para cada uma das dez bibliotecas principais, o que faz, por que entra, o comando de instalação e um prompt pronto.

## TypeScript 6 e 7

O domínio [Código e stack](Dominio-Codigo) traz `tsconfigFor` (seis cenários, catorze chaves de rigor), `deprecatedOptions` (o que o 7.0 removeu), `runStrategy` (`node arquivo.ts` ou tsx), `tokensToTypes`, `variantPropsType`, `buttonStateMachine`, `agentTypeLoop` e `preDeployChecks`. Guia 40 e receita `typescript-interface-exuberante.md`.
