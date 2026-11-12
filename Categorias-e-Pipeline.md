# Categorias e pipeline

## Pipeline sem travas

`src/pipeline.mjs` executa:

1. **Planejar.** Cadeia de planejamento: Claude Opus, GPT Astra e Gemini Argon.
2. **Gerar.** Cadeia de código: Claude Sonnet, GPT Sol e Gemini Flash. O prompt de sistema manda ousar: cor no limite do gamut, escala dramática, profundidade, movimento com assinatura, painéis densos e stack completa.
3. **Portões.** `exuberancia`, `css` e `svg` devolvem sugestões e nenhum bloqueia.
4. **Revisar com outro provedor.** A primeira linha da resposta é FORTE ou REFORÇAR, seguida de como deixar a peça mais potente.
5. **Reforçar uma vez** quando há sugestão dos portões ou pedido de reforço. A peça sempre sai.

O roteador faz fallback entre provedores e para quando o teto de custo (`--teto`) é atingido. Modelos e preços ficam em `config/modelos.json`.

```bash
node src/cli.mjs gerar landing-exuberante --brief "Lançamento do curso X" --simular
node src/cli.mjs gerar cenas-imersivas --brief brief.md --teto 1.00 --saida saida/cena
```

A saída fica em `saida/<categoria>-<data>/artefato.<ext>` e `relatorio.json`. O relatório traz plano, revisão, sugestões, custo e chamadas.

## As 15 categorias

| Categoria | Formato | Portões |
|---|---|---|
| `landing-exuberante` | Next.js 16 ou HTML com CSS moderno | css, exuberancia |
| `paineis-densos` | Next.js 16 ou HTML com ECharts 6 e bento | css, exuberancia |
| `cenas-imersivas` | React com R3F, drei, rapier e xr | exuberancia |
| `grafos-rede` | React Flow, Sigma ou cosmos.gl | exuberancia |
| `formatos-visuais` | SVG ou HTML com 2.400 px ou mais, num dos 18 formatos | svg, exuberancia |
| `layout-paginas` | HTML com CSS em camadas ou Next.js 16 | css, exuberancia |
| `componentes-ui` | Componente React com Tailwind 4 | css, exuberancia |
| `movimento` | CSS ou Motion | css, exuberancia |
| `tokens-tema` | Tokens DTCG e CSS | css |
| `graficos` | option do ECharts 6 ou SVG | nenhum |
| `diagramas` | SVG compilado de Mermaid, D2 ou Graphviz | svg |
| `icones` | SVG e sprite | svg |
| `ilustracao-imagem` | Prompt de imagem e composição | nenhum |
| `video-motion` | HyperFrames, Remotion ou cena em cinco partes, com storyboard | nenhum |
| `apresentacoes` | Slides em HTML | css |

Cada categoria tem `README.md` (método, critérios, ferramentas), `categoria.json` e três prompts em `prompts/` (planejar, gerar, revisar).
