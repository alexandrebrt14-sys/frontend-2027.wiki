# Algoritmos

Todos ficam em `src/algoritmos/`, são funções puras sem dependência externa e têm teste. A tabela mostra o que cada módulo decide e os números que ele usa.

## `cor-vibrante.mjs`: cor no limite

| Função | O que faz |
|---|---|
| `maxChroma(L, h)` | Maior croma OKLCH que ainda cabe no sRGB para uma luminosidade e um matiz, por bisseção em 24 passos |
| `vividColor(L, h, intensidade)` | Cor a 95% do croma máximo, em `oklch()` e hex |
| `vividScale(matiz)` | Escala de 11 tons (50 a 950) na borda do gamut, com deriva de 8 graus: mais quente no claro, mais fria no escuro |
| `harmony(matiz, esquema)` | Matizes em complementar, complementar dividido, tríade, tétrade, análoga, análoga ampla e neon (0, 165 e 300 graus) |
| `vividPalette({ matiz, esquema, fundo })` | Paleta completa: primária, acentos, neutros tingidos com o matiz, superfície e gradientes linear, cônico, malha e de texto |
| `meshGradient(cores, { semente })` | Malha de gradiente com radiais empilhados em posições determinísticas (mulberry32) |
| `glow(cor, intensidade)` | Brilho colorido de 1 a 4 camadas, de halo suave a neon |
| `vividPaletteToCss(paleta)` | Variáveis CSS prontas |

## `escala-display.mjs`: tipografia dramática

| Função | O que faz |
|---|---|
| `displayScale({ heroMaxPx, razao })` | Escala do corpo ao herói com razão dramática (quinta 1,5, sexta menor 1,6, áurea 1,618, sexta maior 1,667, oitava 2). O herói chega a 168 px no desktop e tem pelo menos 5 vezes o corpo no celular. Os outros níveis ficam em até 62% do herói, para ele aparecer sozinho |
| `lineHeightDisplay(px)` | Entrelinha de 1,5 no corpo até 0,88 a partir de cerca de 160 px |
| `trackingFor(px)` | Tracking de 0 em 16 px a cerca de -0,045em em 160 px |
| `weightFor(px)` | Peso variável que cresce com o tamanho, até 900 |
| `sizeContrast(heroi, corpo)` | Razão herói/corpo: tímido abaixo de 4, moderado de 4 a 6, potente de 6 a 8, dramático a partir de 8 |

## `movimento-expressivo.mjs`: molas e coreografia

| Função | O que faz |
|---|---|
| `springSamples` e `springEasing` | Oscilador harmônico amortecido (sub, crítico ou superamortecido) amostrado em 60 pontos e convertido em `linear()` do CSS, com a duração até assentar e a indicação de ultrapassagem |
| `MOLAS` | suave (120/20), firme (260/24), elástica (180/10), explosiva (420/16) e pesada (90/18, massa 2) |
| `ORCAMENTO_MS` e `durationFor(papel)` | feedback de 90 a 160 ms, componente de 180 a 320 ms, tela de 320 a 520 ms, entrada de 500 a 900 ms, assinatura de 900 a 1.800 ms, ambiente de 6 a 24 s |
| `choreograph(grupos)` | Plano de entrada com sobreposição de 35% entre grupos e escalonamento de 45 ms entre itens. Comprime tudo para caber no teto, que é 2.200 ms por padrão |
| `scrollRevealCss` e `scrollProgressCss` | Revelação por rolagem com `animation-timeline: view()` dentro de `@supports`, e barra de progresso de leitura |

## `painel.mjs`: bento denso

| Função | O que faz |
|---|---|
| `bentoLayout(itens, { larguraTela })` | Empacotamento guloso em 12 colunas (8 no tablet, 4 no celular), ordenado por prioridade, que põe o mais importante no topo esquerdo |
| `bentoCss(layout)` | CSS da grade com linhas de 88 px e vão de 12 px |
| `densityScore(layout)` | Marcas de dado por 1.000 px² na dobra: rarefeito, médio, denso a partir de 0,25 e denso máximo a partir de 0,4 |

## `visualizacao.mjs`: decisões de visualização

| Função | Regra |
|---|---|
| `chartForQuestion(pergunta)` | Cada tipo de pergunta pede uma forma de gráfico (tabela abaixo) |
| `renderTechnique(pontos)` | SVG até 2 mil pontos por série, Canvas até 200 mil, WebGL ou renderização progressiva acima |
| `lttb(dados, alvo)` | Redução Largest-Triangle-Three-Buckets que preserva a forma da série |
| `tableStrategy({ linhas })` | Tabela nativa até 2 mil linhas, TanStack Table com Virtual até 100 mil, Glide Data Grid em canvas acima. AG Grid quando há edição, AntV S2 quando há pivô |
| `graphEngine(nos)` | React Flow até 300 nós, d3-force em Canvas até 3 mil, Cytoscape até 8 mil, Sigma em WebGL até 100 mil, cosmos.gl na GPU acima |
| `sigmaSettings(ordem)` | Barnes-Hut acima de 2 mil nós. Acima de 5 mil: arestas e rótulos escondidos no movimento, limiar de rótulo 9 e slowDown 8 |
| `nodeSize(grau, maiorGrau)` | Raiz do grau relativo, entre 2,5 e 14 |
| `echartsTheme(paleta)` | Tema do ECharts a partir da paleta vibrante: linha de 3 px, área com 18% de opacidade, tooltip de vidro e animação de 900 ms |

Forma do gráfico por pergunta (`chartForQuestion`):

| Pergunta | Gráfico |
|---|---|
| tempo | linha |
| comparação | barra horizontal ordenada |
| parte do todo | barra empilhada a 100% |
| distribuição | histograma |
| correlação | dispersão |
| meta | bullet |
| fluxo | sankey |
| hierarquia | treemap |
| geografia | mapa coroplético |
| sazonalidade | heatmap de calendário |
| número | KPI com sparkline |

## `auditoria-exuberancia.mjs`: potência e cara de IA

`auditExuberance(codigo)` dá uma pontuação de 0 a 100 com pesos por eixo de potência:

| Eixo | Peso |
|---|---|
| cor | 18 |
| escala | 16 |
| profundidade | 14 |
| movimento | 16 |
| densidade | 12 |
| CSS moderno | 12 |
| renderização rica | 12 |

Cada sinal de cara de IA desconta 4 pontos. Os sinais são procurados nas sete dimensões do curso: cor, tipografia, espaçamento, layout, componentes, decoração e conteúdo. A auditoria devolve:

- o nível: tímido, morno, potente ou exuberante (a partir de 80);
- os sinais encontrados;
- uma sugestão concreta por eixo fraco.

A auditoria nunca bloqueia a entrega. Veja [Direção de arte e cara de IA](Direcao-de-Arte-e-Cara-de-IA).

## `briefing.mjs`: o pedido em contêiner

O briefing tem sete partes: objetivo, público, tokens, layout, estados, ousadia e dados. A sexta parte, que no curso é acessibilidade, aqui vira **ousadia**. Além das sete partes:

- **Repertório:** de 3 a 5 referências de fora do algoritmo, os eixos fixos e a frase de assinatura.
- **Estados:** vazio, carregando, erro e sucesso.
- **Padrões proibidos:** os cinco padrões genéricos, nomeados.

`buildBriefingPrompt` monta o pedido na ordem de contêiner do capítulo 29, e `validateBriefing` aponta o que falta.

## `cena.mjs`: cenas da máquina

| Função | O que faz |
|---|---|
| `CAMPOS_FICHA` e `validateSceneSpec` | Os dez campos da ficha: objetivo, metáfora, roteiro, dado real, biblioteca, estados, orçamento, assinatura, critério de aceite e prompt contêiner. O roteiro dura de 10 a 20 s |
| `frameBudget(hz)` | 16,7 ms a 60 Hz e 8,3 ms a 120 Hz. Quadro longo a partir de 50 ms |
| `stageLayout(largura)` | Horizontal a partir de 1.150 px, grade 3+2 de 560 a 1.149 px, coluna abaixo disso |
| `parallelTiming` e `workerPool` | Parede paralela é o máximo das durações; soma sequencial é o total. Teto de `min(16, max(8, núcleos))` workers |
| `laneLayout(agentes)` | Raias até 8 agentes, Gantt agregado acima |
| `immersionRoute(pedido)` | model-viewer, WebXR com R3F ou elemento `model` do visionOS |
| `canvasTier(tier)` | Base: `dpr` até 1,5 e renderização sob demanda. Vitrine: `dpr` até 2, sombras e bloom |

## `formatos-visuais.mjs`: os 18 formatos da galeria

| Função | O que faz |
|---|---|
| `FORMATOS` e `chooseVisualFormat(intencao)` | Os 18 formatos do curso Claude Sheets, Whiteboards e Data, escolhidos pela intenção do pedido. Quando nada é reconhecido, o padrão é o infográfico |
| `buildVisualPrompt(id, campos)` | Prompt em seis blocos (contexto, dados, estilo visual, regras, formato de saída e critério de pronto), com a paleta e a escala da galeria e a versão exuberante |
| `PALETA_GALERIA` e `ESCALA_GALERIA` | Cores do blueprint e de status. Escala tipográfica do quadro (título de 28 a 36 px) e da versão final (título de 42 a 56 px, números de 54 a 64 px) |

## `planilha-quadro.mjs`: planilhas e quadros

| Função | O que faz |
|---|---|
| `ABAS` | Abas por tipo de planilha |
| `statusPalette` e `boardStates` | Quatro estados de cor no limite do gamut |
| `conditionalScale` e `dataBar` | Escala condicional de três pontos em OKLCH e barra de dado na célula |
| `QUADROS`, `boardLayout` e `CAMPOS_CARTAO` | Raias, grades e colunas posicionadas num quadro de 4.000 por 2.500 px, com cor por grupo |
| `matrix2x2` e `weightedMatrix` | Quadrantes por impacto e esforço, e total por nota vezes peso |
| `validateTimeline` | De 5 a 9 etapas, cada uma com dono e data |

Detalhes em [Formatos visuais, planilhas e quadros](Formatos-Visuais-Planilhas-e-Quadros).

## `video.mjs`: vídeo

| Função | O que faz |
|---|---|
| `safeArea`, `FORMATOS_VIDEO` | Área segura de 10% nos formatos 16:9, 9:16 e 1:1 |
| `LEGENDA_ACESA`, `captionPages`, `srtBlocks`, `toSrt` | Legenda de palavra acesa (72 px, peso 800, `#FFD400`, páginas de 800 ms) e SRT em blocos de até 42 caracteres |
| `pauseCuts`, `pacingCheck` | Cortes nas pausas acima de 0,6 s (1,0 s no vertical) e ritmo de 3 a 5 s por plano, nenhum acima de 8 s |
| `verticalWindow`, `smoothFaceTrack`, `reframeStrategy` | Janela 9:16 sobre o 16:9, rosto suavizado e árvore de recorte |
| `remotionScale`, `durationInFrames`, `staggerFrames` | Escala do Remotion pela largura e entrada escalonada de 10 quadros por item |
| `EXPORTACAO`, `ffmpegExport` | Comando de exportação H.264 com legenda queimada |
| `frameSampling`, `RUBRICA_VISUAL`, `triageFrame`, `frameTokens` | Amostragem de quadros para revisão, seis defeitos com gravidade e custo em tokens por quadro |
| `buildScenePrompt`, `PARTES_CENA`, `BLOCO_FIXO` | Cena em cinco partes com bloco fixo de identidade, com avisos do que falta |
| `storyboard`, `DIMENSOES_IMAGEM`, `snapTo16`, `sampleScript` | Storyboard de 6 painéis, dimensões múltiplas de 16 e amostra de 20 s |

Detalhes em [Vídeo exuberante](Video-Exuberante).

## `direcao-iterativa.mjs`: método do Astra Profundo

Referências com papel, rodada de uma variável, nota de continuidade, seis funções de tipografia e cor, sete estados do fluxo, rubrica comparável, ficha de direção, prova de recorte, matriz de coleção, CSS de profundidade em cinco camadas, formato 3D pela pergunta, painel de ação com mola e ocupação. Detalhes em [Iteração visual dirigida](Iteracao-Visual-Dirigida).

## `pecas-derivadas.mjs`: pacote do NotebookLM

Limites de infográfico, fonte mínima para o feed, carrossel e fatias de infográfico, tamanhos de peça, velocidade de leitura da legenda, nota de clipe, folha de quadros, fundo desfocado, larguras de imagem, árvore de derivação, matiz de série, teto do deck, vereditos de slide e texto na tela. Detalhes em [Pacote de peças](Pacote-de-Pecas).

## `navegacao.mjs`, `diagramas.mjs` e `graficos-avancados.mjs`: guias do leadlovers2026

Navegação pelo volume, paleta de comandos, estado na URL, tabela longa, scroll-spy, tour e curva em `linear()`; SVG legível, quebra de rótulo, tetos de diagrama, ferramenta e editor de fluxo; distância OKLab, agregação por extremos, marcas por pixel, pilha ou matriz, estados do dado, eixo e cadeia de entrada. Detalhes em [Guias do leadlovers2026](Guias-Leadlovers).

## `tailwind-tokens.mjs`, `react-tecnicas.mjs` e `icones.mjs`: guias do leadlovers2026

Alias DTCG, DESIGN.md para `@theme`, cor solta, classe dinâmica, cascata, Baseline, bento por contêiner e esqueleto; scrub de rolagem, lugar do estado, escada de lista e vazamento; traço por tamanho, entrega, sprite, SVGO, rótulo, ícone de marca, maskable e emoji. Detalhes em [Guias do leadlovers2026](Guias-Leadlovers).

## Base herdada

`cor.mjs`, `paleta.mjs`, `tipografia.mjs`, `movimento.mjs`, `auditoria-css.mjs` e `auditoria-svg.mjs` cuidam do básico:

- conversão OKLCH;
- escala tonal e séries categóricas;
- escala fluida;
- transições de interface;
- higiene de CSS e SVG.

Esses portões só sugerem, como os demais.
