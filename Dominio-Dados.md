# Dados e painéis

**Que gráfico responde à pergunta, como desenhar o volume e como mostrar muitos números por tela?**

Domínio `dados`. Entra no plano quando o pedido o aciona. Skill: [`dados-e-paineis`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/dados-e-paineis/SKILL.md). 9 decisões, 5 módulos, 5 guias, 4 receitas.

Gatilhos que acionam o domínio: grafico, painel, dashboard, kpi, indicador, metrica, tabela, planilha, echarts, dados, relatorio de numeros, chart, histograma, rosca, pizza, donut, plot, dash, okr, heatmap, mapa de calor, barras, sparkline, contas a receber, faturamento, cockpit, tempo real, serie temporal, series temporais, serie historica, elemento visual, iconografia, visual em toda secao, cobertura visual, analytics, estatistica, ciencia de dados, decisao gerencial, coorte, incerteza, numero, receita, margem, meta , gasto, evolucao, fatia, percentual, porcentagem, ranking, vendas por, tempo medio, velocidade media, mais lota, volume de, mais escuro, comparar, crescimento, queda, diretoria, todo dia, quanto cada.

## Decisões em ordem

1. Diagnosticar decisão, contratos de métricas, qualidade e limites estatísticos antes de desenhar o painel — `diagnoseDecisionData`
2. Planejar visuais contextualizados, interações e provas que ligam sinal, explicação e ação do gestor — `planDecisionDashboard` — `node src/cli.mjs dashboard <contexto.json>`
3. Dar a cada seção um elemento visual pelo conteúdo dela (fluxo, gráfico, grade de ícones, painel denso, diagrama, linha do tempo ou comparação), sem repetir o tipo em seções vizinhas — `visualPlan`
4. Escolher o gráfico pela pergunta de quem lê — `chartForQuestion` — `node src/cli.mjs decidir --pergunta <texto>`
5. Escolher a técnica pelo volume e reduzir séries longas — `renderTechnique` — `node src/cli.mjs decidir --pontos <n>`
6. Conferir marcas por pixel, orçamento de séries e pilha ou matriz — `formBudgetCheck`
7. Escolher a estratégia da tabela pelo número de linhas — `tableStrategy` — `node src/cli.mjs decidir --linhas <n>`
8. Tratar ausência, zero, base zero e espera — `rate`
9. Aplicar o tema do ECharts a partir da paleta vibrante — `echartsTheme`

## Como a skill conduz

> **Gosto do dono primeiro.** Antes de desenhar, leia `estilo-aprovado.md`, da skill `direcao-de-arte` (instalado em `~/.claude/skills/direcao-de-arte/estilo-aprovado.md`). Ele guarda o que o Alexandre aprovou e recusou, com imagens de referência: elegância de consultoria, um acento laranja queimado, uma ideia por imagem, pouca coisa na tela e movimento contínuo e fluido. Onde esta skill e o guia divergirem nas peças dele, vale o guia.

Domínio `dados`. Módulos: `src/algoritmos/dados/graficos.mjs`, `tabelas.mjs` e `estados.mjs`. O bento do painel fica no domínio `layout` (`bentoLayout`, `densityScore`).

### Contexto e decisão antes da forma

Use `node src/cli.mjs dashboard <contexto.json>` ou passe `--contexto-dados <contexto.json>` a `waves`, `diagnosticar` e `evoluir`. Leia o [guia de dashboards contextualizados](Dashboards-para-Decisao). `diagnoseDecisionData` separa metadados informados de dados validados; `planDecisionDashboard` propõe estratégia e visuais ligados a pergunta, métrica, base, interação e ação.

Confirme persona, nível executivo/tático/operacional, horizonte, cadência, origem, granularidade, definições e comparações. Taxas precisam de base; dados ausentes e denominador zero não viram zero. Investigue distribuição, heterogeneidade, sazonalidade e incerteza conforme a pergunta. Associação não comprova causa. Cenário explicita premissas; previsão exige validação temporal. Proposta condicional permanece identificada até conferir a origem.

Personalize prioridade e detalhe, preservando semântica e escalas comparáveis. O caminho é sinal → explicação verificável → opções e ação. Filtros coordenados, drilldown, comparação e simulação entram quando servem à decisão; estados vazio/erro/defasado/parcial e retorno preservam contexto. Cada gráfico responde a uma pergunta; não há cota mínima de visuais. Densidade útil é preservada e repetição sem função é consolidada, inclusive no modo de limpeza.

Para cada recorte ativo, gráfico, resumo, tabela e exportação, quando disponível, partem dos mesmos dados filtrados. Ao mudar filtro, período ou cenário, confira se valores, unidades e fonte acompanham a seleção em todas as representações. O resumo explica o resultado atual e a tabela permite conferir os dados sem abrir uma dica ou executar a animação. Quando houver exportação do conjunto completo, identifique o alcance dessa ação no rótulo. Veja o [guia de gráficos](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/dados/31-graficos-leadlovers.md).

### Sequência

0. **Plano de decisão** (`planDecisionDashboard`, guia 50). Escolher as vistas pela tarefa e pelo contrato dos dados. Usar `visualPlan` como repertório opcional de composição; acrescentar visual ou ícone somente se ajudar a leitura ou a ação. Ausência de gráfico em uma seção não prova lacuna analítica.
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
- **Investigação lado a lado:** quando a pessoa compara a lista com o detalhe (fonte, série, resposta), os painéis se ajustam com `react-resizable-panels` 4.27 (layout em `layout-e-navegacao`, item 7).
- **Linha de altura variável em tabela virtualizada:** a altura sai do `@chenglou/pretext` (`layout(preparado, largura, entrelinha).height`) antes de pintar, sem medir o DOM; em piloto desde 01/12/2026.
- **Mapa:** quando a pergunta é "onde", `maplibre-gl` 6.20 com `pmtiles` no R2 e camada de calor do `deck.gl` 9.4, agregado por região; com um endereço só, imagem estática.

### Executar

- `graficos`: um gráfico isolado.
- `paineis-densos`: a tela inteira.

### Boa escrita

O título do gráfico expressa a conclusão validada; sem validação, expressa a pergunta. Exemplo de conclusão: "pedidos no prazo subiram de 11 para 18". Todo número vem amarrado: contagem ao lado da porcentagem, período e termo de comparação, fonte em nota curta. KPI tem rótulo concreto, número e comparação colados.

### Profundidade

`orientacoes/dados/README.md`. O principal é o 09, com o guia do painel grande em nove passos. Receitas: `receitas/dados/`, com o laboratório de painel denso, as tabelas e os gráficos do leadlovers.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`dados/visuais.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/visuais.mjs) | A visual element in every section (owner's rule, 12/11/2026): flows, charts, icon sets, dense dashboards, diagrams, timelines and comparisons. The type comes from what the section says (numbers, | `TIPOS_VISUAIS`, `visualForSection`, `visualPlan`, `scoreVisualCoverage` |
| [`dados/graficos.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/graficos.mjs) | Charts: form from the question, drawing technique from volume, series reduction (LTTB and min/max), marks per pixel, series budget per form, stack or matrix, axis check and the ECharts theme. | `chartForQuestion`, `LIMITES_DESENHO`, `renderTechnique`, `lttb`, `minMaxAggregate`, `marksPerPixel`, `ORCAMENTO_FORMA`, `formBudgetCheck`, `stackOrMatrix`, `axisCheck`, `echartsTheme` |
| [`dados/tabelas.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/tabelas.mjs) | Tables and spreadsheets: the single table strategy by row count, spreadsheet tab templates, vivid conditional color scale, in-cell data bar and filter debounce. | `tableStrategy`, `CSV_SEPARADOR`, `ABAS`, `conditionalScale`, `dataBar`, `FILTRO_TABELA_MS` |
| [`dados/estados.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/estados.mjs) | Data states: rate with absence, zero and zero base kept apart, chart state classifier and skeleton policy. Chart state classifier (section "Números, datas e estados"). | `chartState`, `skeletonPolicy`, `rate` |
| [`dados/diagnostico-decisao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/dados/diagnostico-decisao.mjs) | Decision-first analytics advisor. Briefing metadata is not proof of data correctness. Pure and bounded: no database, raw-row profiling, model, network or new dependency. | `diagnoseDecisionData`, `planDecisionDashboard` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`graficos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/graficos/README.md) | Gráficos e painéis de dados | option do ECharts 6 em JSON, ou SVG estático para peças sem interação | nenhum |
| [`paineis-densos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/paineis-densos/README.md) | Painéis densos de dados | Página Next.js 16 ou HTML único com ECharts 6, grade bento de 12 colunas e KPIs animados | css, exuberancia, texto |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Dashboards densos pela decisão, pelo contexto e pelos dados](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/dados/50-dashboards-decisao-contextual.md) | pesquisa documental de fontes primárias em 17/11/2026, registrada em `pesquisa/dashboards-2026/fontes.json`. |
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
