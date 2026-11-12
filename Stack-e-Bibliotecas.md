# Stack e bibliotecas

## Stack exuberante em 11 camadas

Arquivo: `stacks/exuberante.json`. As versões vêm do curso e foram conferidas no npm em 22/09/2026 e 25/09/2026. Reconfira com `npm view <pacote> version` antes de fixar.

| Camada | Pacotes principais |
|---|---|
| base | next 16.4.1, react 19.3, react-dom 19.3, typescript |
| estilo-e-identidade | tailwindcss 4.3.3, @tailwindcss/postcss, class-variance-authority, tailwind-merge, fonte variável própria |
| componentes | shadcn 4.21.0 sobre @base-ui/react 1.8.0, cmdk 1.1.1, @floating-ui/react, sonner, vaul |
| movimento | motion 13.4.1, gsap 3.15.0, lenis, Rive, Lottie |
| dados-e-paineis | echarts 6.1.0, @number-flow/react 0.6.2, uplot, @observablehq/plot, d3, TanStack Table, Virtual e Query, zustand, nuqs |
| grafos-e-fluxos | @xyflow/react 12.11, sigma 3.0.3, graphology 0.26.0, graphology-layout-forceatlas2 0.10.1, @cosmos.gl/graph 3.4.2 |
| 3d-e-imersao | three 0.184, @react-three/fiber 9.6, @react-three/drei 10.7, @react-three/rapier 2.2, @react-three/xr 6.6, pós-processamento |
| mapas | maplibre-gl, deck.gl, pmtiles |
| formularios | react-hook-form, zod, valibot |
| icones-e-midia | lucide-react 1.47.0, @iconify/react 6.0.2, @phosphor-icons/react, @vidstack/react 1.15.6; sharp 0.35.4 e svgo 4.1.0 em desenvolvimento |
| qualidade | @playwright/test 1.61, vitest, @biomejs/biome, storybook |

```bash
node src/cli.mjs stack                                        # tudo
node src/cli.mjs stack --camadas base,estilo-e-identidade,componentes,movimento
```

### Regras de carregamento

- **Carregam por `import()` só quando chegam na tela:** three, R3F, GSAP, ECharts, Sigma, cosmos.gl, MapLibre, deck.gl e React Flow. Nenhum entra no First Load.
- **Uma assinatura de movimento por página,** no herói.
- **Física e realidade virtual só depois do botão.** A física sozinha tem 1,4 MB de WebAssembly.
- **ECharts:** `dispose` ao sair da tela e `echarts.connect` entre visões com o mesmo eixo de tempo.

## Base por tipo de página

| Página | Base |
|---|---|
| Conteúdo, campanha, relatório estático | Astro, com ilhas React nas peças vivas |
| Login, painel, dado fresco, app | Next.js 16 sobre React 19.3 |
| Relatório offline de duplo clique | HTML único com as bibliotecas embutidas |
| Público e painel juntos | Astro no público, Next.js no painel, mesmo arquivo de tokens |

## Catálogo de 159 bibliotecas

O arquivo `bibliotecas/catalogo.json` traz os 146 recursos do curso mais 13 do guia das dez bibliotecas e do capítulo bônus. Cada recurso vem com id, nome, categoria, URL oficial, pacote npm, versão quando conferida e nível.

| Nível | Quantidade | Significado |
|---|---|---|
| núcleo | 42 | Entra em todo projeto da stack exuberante |
| quando-a-tela-pedir | 45 | Entra quando a peça pede: painel pesado, mapa, cena, editor, offline |
| alternativa | 72 | Equivalente de outra família; escolha de projeto |

O guia `bibliotecas/guia-dez-bibliotecas-20260922.md` traz, para cada uma das dez bibliotecas principais, o que ela faz, por que entra, o comando de instalação e um prompt pronto para colar no agente.

## Receitas de código

As receitas ficam em `receitas/<dominio>/`, com um índice gerado em cada pasta. Os laboratórios maiores:

| Arquivo | Conteúdo |
|---|---|
| `receitas/dados/lab-painel-denso.txt` | Painel grande e denso completo |
| `receitas/imersivo/lab-orquestrador-fluxo.txt` | Orquestrador com harness em React Flow |
| `receitas/imersivo/lab-paralelismo-corrida.txt` | Mil tarefas em Web Workers e a corrida de tokens em GSAP |
| `receitas/imersivo/lab-robo-cena-3d.txt` | Braço robótico com física e VR |
| `receitas/imersivo/lab-agentes-swimlane.txt` | Agentes em raias trocando mensagens |
| `receitas/imersivo/lab-gravar-cena-video.txt` | Medidor de quadros e gravação da cena em vídeo |
| `receitas/imersivo/lab-grafo-conhecimento.txt` | Grafo de conhecimento em Sigma e cosmos.gl |

Os estudos de caso de Stripe e Apple ficam em `receitas/direcao/`, e os de Booking e LATAM, em `receitas/layout/`. A stack é escolhida no domínio [Código e stack](Dominio-Codigo).
