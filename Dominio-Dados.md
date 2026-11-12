# Dados e painéis

**Que gráfico responde à pergunta, como desenhar o volume e como mostrar muitos números por tela?**

Domínio `dados`. Entra no plano quando o pedido o aciona. Skill: [`dados-e-paineis`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/dados-e-paineis/SKILL.md). 7 decisões, 4 módulos, 4 guias, 4 receitas.

Gatilhos que acionam o domínio: grafico, painel, dashboard, kpi, indicador, metrica, tabela, planilha, echarts, dados, relatorio de numeros, chart, histograma, rosca, pizza, donut, plot, dash, okr, heatmap, mapa de calor, barras, sparkline, contas a receber, faturamento, cockpit, tempo real, serie temporal, series temporais, serie historica, elemento visual, iconografia, visual em toda secao, cobertura visual.

## Decisões em ordem

1. Dar a cada seção um elemento visual pelo conteúdo dela (fluxo, gráfico, grade de ícones, painel denso, diagrama, linha do tempo ou comparação), sem repetir o tipo em seções vizinhas — `visualPlan`
2. Escolher o gráfico pela pergunta de quem lê — `chartForQuestion` — `node src/cli.mjs decidir --pergunta <texto>`
3. Escolher a técnica pelo volume e reduzir séries longas — `renderTechnique` — `node src/cli.mjs decidir --pontos <n>`
4. Conferir marcas por pixel, orçamento de séries e pilha ou matriz — `formBudgetCheck`
5. Escolher a estratégia da tabela pelo número de linhas — `tableStrategy` — `node src/cli.mjs decidir --linhas <n>`
6. Tratar ausência, zero, base zero e espera — `rate`
7. Aplicar o tema do ECharts a partir da paleta vibrante — `echartsTheme`

## Como a skill conduz

Domínio `dados`. Módulos: `src/algoritmos/dados/graficos.mjs`, `tabelas.mjs` e `estados.mjs`. O bento do painel fica no domínio `layout` (`bentoLayout`, `densityScore`).

### Sequência

0. **Elemento visual em toda seção** (`visualPlan`, guia 45; regra do dono, 12/11/2026). Antes de escolher a forma de cada gráfico, dê a cada seção um elemento pelo conteúdo dela: seis números ou mais viram painel denso, três a cinco viram gráfico, passos viram fluxo, camadas viram diagrama, datas viram linha do tempo, antes e depois viram comparação, listas viram grade de ícones. Vizinhas não repetem o tipo; portal, leitura, painel e aplicativo levam ao menos um painel denso; ícone em todo título, cartão e item de lista. A tela mede a cobertura (`scoreVisualCoverage`): seção só com texto é lacuna de severidade 3.
1. **Gráfico pela pergunta** (`chartForQuestion`; `node src/cli.mjs decidir --pergunta "..."`). Cada tipo de pergunta pede uma forma:

   | Pergunta | Gráfico |
   |---|---|
   | tempo | linha |
   | comparação | barra horizontal ordenada |
   | parte do todo | barra empilhada a 100% |
   | meta | bullet |
   | fluxo | sankey |
   | onde | mapa coroplético por taxa |
   | número | KPI com sparkline |

   Pizza só com até 3 fatias. Velocímetro, 3D decorativo e eixo duplo ficam fora (`axisCheck`, que admite o Pareto).
2. **Técnica pelo volume** (`renderTechnique`): SVG até 2 mil pontos por série, Canvas até 200 mil, e WebGL ou renderização progressiva acima disso. Série longa é reduzida por `lttb`, ou por `minMaxAggregate` quando o pico precisa aparecer.
3. **Limites** (`marksPerPixel`, `formBudgetCheck`, `stackOrMatrix`):
   - linha com até 1 ponto por pixel;
   - barra com pelo menos 3 px, que vira linha acima de 60 barras;
   - até 4 séries com legenda, 15 barras e 5 camadas empilhadas;
   - a pilha vira matriz quando as camadas se cruzam ou passam de 5.
4. **Tabela** (`tableStrategy`; `decidir --linhas <n>`):
   - até 300 linhas: nativa, com corte em 12 visíveis;
   - até 2 mil: nativa;
   - até 100 mil: virtualizada;
   - acima disso: fatias do servidor, ou canvas quando os dados são locais;
   - edição vai para o AG Grid, e pivô para o AntV S2;
   - abaixo de 600 px, a tabela vira cartões.

   Planilha: `ABAS`, `conditionalScale` (três pontos em OKLCH) e `dataBar`.
5. **Estados** (`rate`, `chartState`, `skeletonPolicy`):
   - ausência vira "Sem informação" e base zero vira "Sem base";
   - o rótulo mantém a origem (30/40);
   - o esqueleto entra só entre 1 e 10 s de espera.
6. **Tema** (`echartsTheme`): tema do ECharts a partir de `vividPalette`, com linha de 3 px, área com 18% de opacidade e tooltip de vidro.

### Acabamento de painel

- **KPI-herói:** de 88 a 120 px, com denominador e duas comparações.
- **Contagem:** com `@number-flow/react`, de 400 a 800 ms.
- **Entrada:** `stagger(n, { perfil: 'painel' })`.
- **ECharts:** importado sob demanda, com `dispose` ao sair e `echarts.connect` entre visões do mesmo eixo.
- **Tela:** até 12 visões, com o índice de densidade acima de 0,25.

### Executar

- `graficos`: um gráfico isolado.
- `paineis-densos`: a tela inteira.

### Boa escrita

O título do gráfico é a conclusão ("pedidos no prazo subiram de 11 para 18"). Todo número vem amarrado: contagem ao lado da porcentagem, período e termo de comparação, fonte em nota curta. KPI tem rótulo concreto, número e comparação colados.

### Profundidade

`orientacoes/dados/README.md`. O principal é o 09, com o guia do painel grande em nove passos. Receitas: `receitas/dados/`, com o laboratório de painel denso, as tabelas e os gráficos do leadlovers.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`dados/visuais.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/visuais.mjs) | A visual element in every section (owner's rule, 12/11/2026): flows, charts, icon sets, dense dashboards, diagrams, timelines and comparisons. The type comes from what the section says (numbers, | `TIPOS_VISUAIS`, `visualForSection`, `visualPlan`, `scoreVisualCoverage` |
| [`dados/graficos.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/graficos.mjs) | Charts: form from the question, drawing technique from volume, series reduction (LTTB and min/max), marks per pixel, series budget per form, stack or matrix, axis check and the ECharts theme. | `chartForQuestion`, `LIMITES_DESENHO`, `renderTechnique`, `lttb`, `minMaxAggregate`, `marksPerPixel`, `ORCAMENTO_FORMA`, `formBudgetCheck`, `stackOrMatrix`, `axisCheck`, `echartsTheme` |
| [`dados/tabelas.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/tabelas.mjs) | Tables and spreadsheets: the single table strategy by row count, spreadsheet tab templates, vivid conditional color scale, in-cell data bar and filter debounce. | `tableStrategy`, `CSV_SEPARADOR`, `ABAS`, `conditionalScale`, `dataBar`, `FILTRO_TABELA_MS` |
| [`dados/estados.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/estados.mjs) | Data states: rate with absence, zero and zero base kept apart, chart state classifier and skeleton policy. Chart state classifier (section "Números, datas e estados"). | `chartState`, `skeletonPolicy`, `rate` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`graficos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/graficos/README.md) | Gráficos e painéis de dados | option do ECharts 6 em JSON, ou SVG estático para peças sem interação | nenhum |
| [`paineis-densos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/paineis-densos/README.md) | Painéis densos de dados | Página Next.js 16 ou HTML único com ECharts 6, grade bento de 12 colunas e KPIs animados | css, exuberancia, texto |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Elemento visual em toda seção](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/dados/45-elemento-visual-em-toda-secao.md) | guia de gráficos do leadlovers2026, guia de diagramas do leadlovers2026 e guia de ícones do leadlovers2026, com a vistoria de 12/11/2026 da página frontend2027. |
| principal | [Gráficos e painéis densos, tabelas pesadas e data grids](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/dados/09-graficos-e-paineis-densos.md) | curso Frontends com Vibecoding, capítulos 17 e 18 (revisão de 26/10/2026), mais o laboratório "painel-denso" e os nove pedidos do painel grande (05/11/2026). |
| complementar | [Gráficos do Leadlovers: catálogo de 54 formas, paleta calculada, galeria densa e oficinas](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/dados/31-graficos-leadlovers.md) | guia Gráficos do leadlovers2026, brasilgeo.ai/leadlovers2026/design/graficos/ (2026). |
| complementar | [Planilhas visuais e painéis de dados](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/dados/17-planilhas-visuais-e-paineis-de-dados.md) | curso Claude Sheets, Whiteboards e Data, capítulos 3, 4, 7, 8, 10 e 11 (11/11/2026). |

## Receitas (4)

Índice em [`receitas/dados/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/dados/README.md):

- [`graficos-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/dados/graficos-leadlovers.md)
- [`lab-painel-denso.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/dados/lab-painel-denso.txt)
- [`painel-denso-prompts.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/dados/painel-denso-prompts.txt)
- [`tabelas-data-grids.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/dados/tabelas-data-grids.txt)
