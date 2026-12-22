# Diagramas e formatos visuais

**É um diagrama técnico mantido como código, uma peça visual de comunicação ou uma rede de nós?**

Domínio `diagramas`. Entra no plano quando o pedido o aciona. Skill: [`diagramas-e-formatos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/diagramas-e-formatos/SKILL.md). 11 decisões, 6 módulos, 4 guias, 5 receitas.

Gatilhos que acionam o domínio: diagrama, fluxograma, fluxo, arquitetura, c4, mermaid, d2, infografico, roadmap, funil, matriz, canvas, linha do tempo, mapa mental, iceberg, quadro, whiteboard, grafo, rede, raias, organograma, sequencia, er , implantacao, uml, entidade, relacionamento, conexoes, network, cluster, citacoes, layout de forca, mapa de conexoes, swimlane, blueprint, uml animado, diagrama de sequencia, maquina de estados, diagrama de estados, quadrante, priorizac, swot, cronograma, gantt, plantuml, topologia, nos ligados, mil nos, modelo de negocio, bloquinhos, caminho de, passo a passo, esquema, quem fala com, nos e arestas.

## Decisões em ordem

1. Separar: diagrama técnico mantido como código (diagramTool) ou peça de comunicação (chooseVisualFormat) — `diagramTool`
2. Escolher o formato visual pela intenção entre os 18 da galeria — `chooseVisualFormat` — `node src/cli.mjs formato --intencao <texto>`
3. Respeitar os tetos do tipo de diagrama — `diagramLimitCheck`
4. Montar o prompt visual em seis blocos — `buildVisualPrompt` — `node src/cli.mjs formato --id <formato>`
5. Distribuir quadros e matrizes — `boardLayout`
6. Escolher o motor de grafo pelo número de nós — `graphEngine` — `node src/cli.mjs decidir --nos <n>`
7. Organizar o editor de fluxo: posição da pessoa, dagre para árvore ou ELK em camadas, em Web Worker quando pesa — `flowLayout`
8. Garantir letra legível no SVG — `effectiveFontPx`
9. Escolher o tipo UML pela pergunta de quem assiste, entre os 14 da UML 2.5, com o jeito de cada um se mover — `umlForQuestion`
10. Montar a linha do tempo da sequência com ativações aninhadas e acusar retorno sem chamada — `sequenceTimeline`
11. Conferir a máquina de estados: inalcançável, sem saída e evento ambíguo — `stateMachineCheck`

## Como a skill conduz

> **Gosto do dono primeiro.** Antes de desenhar, leia `estilo-aprovado.md`, da skill `direcao-de-arte` (instalado em `~/.claude/skills/direcao-de-arte/estilo-aprovado.md`). Ele guarda o que o Alexandre aprovou e recusou, com imagens de referência: elegância de consultoria, um acento laranja queimado, uma ideia por imagem, pouca coisa na tela e movimento contínuo e fluido. Onde esta skill e o guia divergirem nas peças dele, vale o guia.

Domínio `diagramas`. Módulos em `src/algoritmos/diagramas/`: `diagramas`, `formatos`, `quadros`, `grafos`, `svg-legivel` e `uml`.

### Sequência

0. **Toda seção ganha um visual** (`visualPlan` do domínio dados, guia 45): quando o plano pede fluxo, diagrama ou linha do tempo, esta skill desenha, em SVG inline com o tema da paleta e empilhado no celular.
1. **Separar a peça.** Há três caminhos:
   - diagrama técnico mantido como código: `diagramTool`. Se alguém salva ou volta a editar, vai para um editor; até uma dúzia de elementos, Mermaid; acima disso, D2 ou Graphviz;
   - peça de comunicação: `chooseVisualFormat`;
   - rede com mais de 300 nós: `graphEngine`.
2. **Formato visual** (`chooseVisualFormat`; `node src/cli.mjs formato --intencao "..."`). A intenção escolhe um dos 18 formatos de `FORMATOS_VISUAIS`, por exemplo:

   | Intenção | Formato |
   |---|---|
   | causa escondida | iceberg |
   | entregas por mês | roadmap |
   | perda por etapa | funil |
   | passagem entre áreas | raias |
3. **Tetos** (`diagramLimitCheck`):
   - fluxograma: 15 caixas;
   - sequência: 8 mensagens;
   - raias: 5;
   - organograma: 4 níveis;
   - ER: 15 tabelas;
   - Venn: 3 conjuntos;
   - grafo de força: pelo menos 20 nós.
4. **Prompt visual** (`buildVisualPrompt`; `formato --id <formato>`). São seis blocos: contexto, dados, estilo visual, regras, formato de saída e critério de pronto.
   - Escala da galeria (`ESCALA_GALERIA`): título de 42 a 56 px, números de 54 a 64 px e notas de 14 a 18 px.
   - Rótulos dentro de forma têm até 6 palavras.
   - A peça tem 2.400 px ou mais.
   - A paleta da galeria é `PALETA_GALERIA`.
5. **Quadros e matrizes:**
   - `boardLayout` monta o calendário editorial em 5 raias, a retrospectiva em 6 grupos de 3 colunas e o quadro de GEO em 6 colunas;
   - `CAMPOS_CARTAO` dá os campos de cada cartão;
   - `matrix2x2` põe esforço no eixo X e impacto no eixo Y, de 1 a 5 (ganho rápido quando o impacto é 4 ou mais e o esforço até 3);
   - `weightedMatrix` soma nota vezes peso;
   - `validateTimeline` confere de 5 a 9 marcos.
6. **Grafo** (`graphEngine`, `sigmaSettings`, `nodeSize`):
   - React Flow até 300 nós;
   - d3-force em Canvas até 3 mil;
   - Cytoscape até 8 mil;
   - Sigma em WebGL até 100 mil;
   - cosmos.gl na GPU acima disso.

   O layout de força roda em Web Worker.

   **Layout do editor de fluxo** (`flowLayout`). Para fluxos em camadas, o ELK (`elkjs` 0.12.2) calcula posições e arestas ortogonais (`elk.algorithm: layered`, `INCLUDE_CHILDREN` para grupos aninhados). O React Flow pode desenhar e editar o resultado. Árvore sem grupos vai para o dagre, e posição arrumada pela pessoa vence o automático. O ELK levou 30 ms com 60 nós e 56 ms com 120 num desktop em 01/12/2026.

   - **Cenários conhecidos de antemão.** Calcule posições e arestas no build e incorpore o SVG ou as coordenadas ao HTML. O seletor troca entre resultados já calculados.
   - **Grafo alterado por entradas novas.** Use `elkjs/lib/elk-api.js` com `elk-worker.min.js` em um Web Worker. Se o portal precisar calcular mais de 60 nós no navegador, use o Worker também. Hospede o script do Worker na mesma origem quando a política de segurança permitir. No piloto de HTML único, o script do Worker fica no próprio arquivo e vira uma URL de `Blob`. O bundle da página entra como script clássico. Se o Worker estiver indisponível, mostre uma lista interativa das etapas.

   Registre no PR a versão, a origem e a licença do ELK (`EPL-2.0 OR GPL-3.0-or-later`). Inclua os avisos de licença do pacote no arquivo distribuído.
7. **SVG legível** (`effectiveFontPx`, `fontFixFactor`, `wrapLabel`): letra efetiva de pelo menos 12 px na tela. O fator de correção é o teto de 12 dividido pela menor letra.

Editor de fluxo: `refuseConnection` recusa ciclo, duplicata e par proibido, e `incompletePath` aponta os nós soltos.

8. **UML pela pergunta** (`umlForQuestion`, `UML_DIAGRAMAS`): os 14 tipos da UML 2.5 em três famílias, cada um com a pergunta que responde, o jeito de se mover com o sistema rodando, a ferramenta estática (Mermaid, D2, PlantUML) e a viva.
   - sequência: quem chama quem e em que ordem; a mensagem percorre a seta e a barra de ativação cresce até o retorno (`sequenceTimeline` calcula ativações aninhadas, assíncronas e retornos, e acusa retorno sem chamada);
   - máquina de estados: em que etapa algo está; com frota, conta quantos estão em cada estado (`stateMachineCheck` acusa estado inalcançável, sem saída e evento ambíguo);
   - atividade, componentes e implantação: fichas e pacotes correm pelos passos e conectores.

   UML que se mexe com os eventos de uma simulação ao vivo é da categoria `sistemas-vivos` (skill `cenas-da-maquina`, guia 55 de imersivo); UML mantido como código e visto parado fica aqui.

9. **Fluxo de agentes animado:** quando o fluxograma ou a sequência mostra agentes trabalhando (cartão que sai do orquestrador, chamada de ferramenta, reprovação que volta, entrega), siga o catálogo de momentos do guia 57 de imersivo, `orientacoes/imersivo/57-animacoes-de-agentes-em-execucao.md`: só a etapa ativa no acento, pacotes apenas pelas ligações reais e o erro como marca de revisão laranja.

### Executar

- `diagramas`: técnico.
- `formatos-visuais`: peça.
- `grafos-rede`: rede.

### Boa escrita

O formato nasce da dificuldade do leitor: parágrafo para causa, lista para itens, tabela para comparar, passos para sequência. A legenda do diagrama abre pela conclusão e cada rótulo de nó é substantivo ou verbo concreto.

### Profundidade

`orientacoes/diagramas/README.md`. Os principais são o 19 (galeria de 18 formatos) e o 30 (diagramas). Receitas: `receitas/diagramas/`, com os 54 prompts da galeria, `formatos.json`, os diagramas do leadlovers e os mapas.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`diagramas/diagramas.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/diagramas/diagramas.mjs) | Technical diagrams: catalog limits per type, tool choice by the boundary test, and a flow editor that refuses invalid connections and reports incomplete paths. | `LIMITES_DIAGRAMA`, `diagramLimitCheck`, `diagramTool`, `refuseConnection`, `incompletePath` |
| [`diagramas/formatos.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/diagramas/formatos.mjs) | The 18 visual formats of the gallery: choice by intent, gallery type scale and the six-block visual prompt. Scores each format by matched terms; ties keep catalog order. Returns the best and two runners-up. | `FORMATOS_VISUAIS`, `chooseVisualFormat`, `visualFormat`, `ESCALA_GALERIA`, `BLOCOS_PROMPT_VISUAL`, `buildVisualPrompt` |
| [`diagramas/quadros.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/diagramas/quadros.mjs) | Boards and matrices: board states, board layouts with lanes, grids and columns, card fields, 2x2 and weighted matrices and the timeline check. | `boardStates`, `QUADROS`, `CAMPOS_CARTAO`, `boardLayout`, `matrix2x2`, `weightedMatrix`, `validateTimeline` |
| [`diagramas/grafos.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/diagramas/grafos.mjs) | Graphs and networks: engine by node count, Sigma and ForceAtlas2 settings, node size by degree. Graph engine by node count (chapters 19 and 35). | `graphEngine`, `ELK_WORKER_ACIMA_DE_NOS`, `flowLayout`, `sigmaSettings`, `nodeSize` |
| [`diagramas/svg-legivel.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/diagramas/svg-legivel.mjs) | Legible SVG: declared size to px, transform scale, effective size on screen, font fix factor and label wrapping. Declared size to px: pt * 4/3, rem * 16, em and % by the inherited size, named sizes, default 16. | `fontFixFactor`, `fixFontSize`, `resolveFontPx`, `transformScale`, `effectiveFontPx`, `wrapLabel` |
| [`diagramas/uml.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/diagramas/uml.mjs) | UML that moves: the 14 diagram types of UML 2.5 with the question each answers, how each one animates when the system is running, the static tool and the live stack; sequence timeline with nested | `UML_DIAGRAMAS`, `umlForQuestion`, `sequenceTimeline`, `stateMachineCheck` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`diagramas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/diagramas/README.md) | Diagramas de fluxo, arquitetura e processo | SVG inline compilado a partir de Mermaid, D2 ou Graphviz | svg |
| [`formatos-visuais`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/formatos-visuais/README.md) | Formatos visuais: quadros, infográficos e diagramas de negócio | SVG ou HTML com 2.400 px ou mais de largura, 16:9 quando for slide, em um dos 18 formatos da galeria | svg, exuberancia |
| [`grafos-rede`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/grafos-rede/README.md) | Grafos, redes e fluxos vivos | Componente React com @xyflow/react, sigma com graphology ou @cosmos.gl/graph, conforme o número de nós | exuberancia |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Galeria de 18 formatos visuais](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/diagramas/19-galeria-de-18-formatos-visuais.md) | curso Claude Sheets, Whiteboards e Data, capítulo 12 (11/11/2026). |
| principal | [Diagramas do leadlovers2026: escolha da ferramenta, SVG legível, tema e densidade](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/diagramas/30-diagramas-leadlovers.md) | guia Diagramas do leadlovers2026, brasilgeo.ai/leadlovers2026/design/diagramas/ (2026). |
| complementar | [Mapas, diagramas, grafos e cenas espaciais](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/diagramas/10-mapas-diagramas-e-cenas-espaciais.md) | curso Frontends com Vibecoding, capítulo 19 (revisão de 26/10/2026), mais o guia de bibliotecas (22/09/2026) e os capítulos bônus de cenas 3D e grafos. |
| complementar | [Quadros, whiteboards e mapas visuais](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/diagramas/18-quadros-whiteboards-e-mapas-visuais.md) | curso Claude Sheets, Whiteboards e Data, capítulos 1, 2, 5, 6 e 9 (11/11/2026). |

## Receitas (5)

Índice em [`receitas/diagramas/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/diagramas/README.md):

- [`diagramas-canvas-grafos.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/diagramas/diagramas-canvas-grafos.txt)
- [`diagramas-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/diagramas/diagramas-leadlovers.md)
- [`formatos-prompts-galeria.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/diagramas/formatos-prompts-galeria.md)
- [`formatos.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/diagramas/formatos.json)
- [`mapas-geoespacial.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/diagramas/mapas-geoespacial.txt)
