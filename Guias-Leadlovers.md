# Guias de design do leadlovers2026

Esta parte vem dos guias publicados em [brasilgeo.ai/leadlovers2026/design](https://brasilgeo.ai/leadlovers2026/design/). Cada guia foi lido por um especialista, que trouxe só o que o repositório ainda não tinha, além dos blocos de código das oficinas interativas.

| Guia | Orientação | Receitas | Algoritmo |
|---|---|---|---|
| [Navegação](https://brasilgeo.ai/leadlovers2026/design/navegacao/) | `orientacoes/29-navegacao-leadlovers.md` | `receitas/leadlovers/navegacao.md` | `navegacao.mjs` |
| [Diagramas](https://brasilgeo.ai/leadlovers2026/design/diagramas/) | `orientacoes/30-diagramas-leadlovers.md` | `receitas/leadlovers/diagramas.md` | `diagramas.mjs` |
| [Gráficos](https://brasilgeo.ai/leadlovers2026/design/graficos/) | `orientacoes/31-graficos-leadlovers.md` | `receitas/leadlovers/graficos.md` | `graficos-avancados.mjs` |

Skill: `skills/guias-leadlovers/SKILL.md`.

## Navegação

| Função | Regra |
|---|---|
| `navForm` | Barra de 5 a 7 links, lista suspensa de até 8 itens por categoria, mega menu acima de uma dúzia de destinos, mega menu com paleta acima de 50 páginas e barra inferior com 3 a 5 seções no celular |
| `MEGA_MENU_ATRASO_MS` | O painel abre depois de 300 a 500 ms de hover; foco e clique abrem na hora |
| `batchSize` | 100 a 150 itens em catálogo visual, 50 a 100 em lista de especificação e 15 a 30 no celular |
| `commandScore` e `commandSearch` | Nota 3 para prefixo, 2 para "contém" e 1 para subsequência, sem acentos. Até 14 resultados, ou os 5 recentes quando a busca está vazia |
| `validateUrlState` | Ordem `az` ou `za`, página de 1 a 99 e busca de até 80 caracteres; o valor corrigido troca a URL com `replaceState` |
| `longTable` | 12 linhas visíveis, altura máxima de 380 px, cartões abaixo de 600 px e virtualização acima de 300 linhas |
| `readingMinutes`, `scrollSpyPick` e `tourCheck` | Tempo de leitura em palavras divididas por 200. Scroll-spy com limiares de 0,1, 0,35, 0,6 e 0,9. Tour de até 3 passos e menos de 30 s |
| `bezierToLinear` e `navDurationCheck` | Cubic-bezier amostrado em `linear()`, com teste de ultrapassagem e duração entre 100 e 900 ms |

## Diagramas

| Função | Regra |
|---|---|
| `resolveFontPx`, `transformScale` e `effectiveFontPx` | O tamanho na tela soma o valor declarado (pt, rem, em, % ou nome), a cadeia de `scale` e `matrix` e a escala do viewBox |
| `fontFixFactor` e `fixFontSize` | O fator é o teto de 12 dividido pela menor letra (3,9 px dão 3,08); cada letra é multiplicada por ele |
| `wrapLabel` | Caracteres por linha = (largura menos 2 respiros) dividido por (letra vezes 0,55); a altura cresce 1,2 letra por linha |
| `diagramLimitCheck` | Tetos do catálogo de 36 tipos, como 15 caixas no fluxograma e 8 mensagens na sequência |
| `diagramTool` | Editor quando alguém salva ou volta a editar, Mermaid até uma dúzia de elementos, D2 ou Graphviz acima, motor de grafo acima de 100 mil nós |
| `refuseConnection` e `incompletePath` | O editor recusa nó ausente, autoligação, par proibido, duplicata e ciclo, e aponta nós inalcançáveis e sem saída |

## Gráficos

| Função | Regra |
|---|---|
| `deltaEOK` e `paletteNeighbors` | Distância em OKLab entre cores vizinhas, com piso de 0,15 e alerta abaixo de 0,1 |
| `minMaxAggregate` | Primeiro, mínimo, máximo e último ponto de cada bloco de 50; o pico se mantém |
| `marksPerPixel` | Linha com até 1 ponto por pixel, barra com pelo menos 3 px (acima de cerca de 60 barras, vira linha) e dispersão com marcador de 8 px |
| `formBudgetCheck` | Tetos por forma, como 4 séries com legenda, 15 barras, 3 fatias e 5 camadas empilhadas |
| `stackOrMatrix` | A pilha vira matriz acima de 5 camadas, quando as camadas se cruzam, quando um segmento fica abaixo de 2 px ou quando a pergunta é "qual cresceu mais" |
| `rateCell` e `chartState` | Separa ausência, zero e base zero, e classifica o estado: carregando, sem credencial, fonte fora do ar, sem série, sem massa ou dado atrasado |
| `axisCheck` | Barra e área partem de zero; eixo duplo, invertido e tempo irregular são recusados, salvo o Pareto |
| `entryChain` | 60 a 90 ms entre itens, até 12 itens, com teto de 1.600 ms, ou de 800 ms com até 6 itens |
