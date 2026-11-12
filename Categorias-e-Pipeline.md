# Categorias e pipeline

## Pipeline sem travas

`src/pipeline.mjs` roda cinco etapas:

1. **Planejar.** Usa a cadeia de planejamento: Claude Opus, GPT Astra e Gemini Argon.
2. **Gerar.** Usa a cadeia de código. O prompt de sistema manda ousar.
3. **Portões.** `exuberancia`, `css` e `svg` só devolvem sugestões; nenhum bloqueia.
4. **Revisar.** A revisão é feita por outro provedor e responde FORTE ou REFORÇAR.
5. **Reforçar.** Acontece uma vez, quando há sugestão ou pedido de reforço. A peça sempre sai.

```bash
node src/cli.mjs gerar paginas --brief "Lançamento do curso X" --simular
node src/cli.mjs gerar paineis-densos --brief brief.md --teto 1.00 --saida saida/painel
```

## As 15 categorias, por domínio

Cada categoria tem `dominio` e `gatilhos` no `categoria.json`. O comando `plano` usa os gatilhos para escolher a categoria.

| Domínio | Categoria | Formato | Portões |
|---|---|---|---|
| fundamentos | `tokens-tema` | Tokens DTCG e CSS | css |
| fundamentos | `movimento` | CSS ou Motion | css, exuberancia |
| fundamentos | `icones` | SVG e sprite | svg |
| layout | `paginas` | Landing, artigo, curso, captura, vitrine | css, exuberancia |
| layout | `componentes-ui` | Componente React com variantes | css, exuberancia |
| dados | `graficos` | Option do ECharts 6 ou SVG | nenhum |
| dados | `paineis-densos` | Tela com bento, KPIs e gráficos | css, exuberancia |
| diagramas | `diagramas` | Mermaid, D2 ou Graphviz compilado | svg |
| diagramas | `formatos-visuais` | Um dos 18 formatos, em 2.400 px ou mais | svg, exuberancia |
| diagramas | `grafos-rede` | React Flow, Sigma ou cosmos.gl | exuberancia |
| imersivo | `cenas-imersivas` | R3F, drei, rapier e xr | exuberancia |
| midia | `video` | HyperFrames, Remotion ou cena em cinco partes | nenhum |
| midia | `pecas-sociais` | Carrossel, card, capa e miniatura | css, exuberancia |
| midia | `apresentacoes` | Slides em HTML | css |
| midia | `ilustracao-imagem` | Prompt de imagem e composição | nenhum |

As mudanças da reorganização:

- **`paginas`:** junta as antigas `layout-paginas` e `landing-exuberante`, porque landing é um tipo de página.
- **Painel administrativo:** saiu de páginas e ficou com `paineis-densos`.
- **`video`:** é a antiga `video-motion`, renomeada para não se confundir com `movimento`.
- **`pecas-sociais`:** é nova; essas peças tinham algoritmo, mas não tinham categoria.

As regras de fronteira entre categorias vizinhas estão em [Taxonomia](Taxonomia).
