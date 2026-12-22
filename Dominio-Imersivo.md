# Cenas imersivas

**Que cena 3D ou sistema vivo mostra a máquina trabalhando, com quantos elementos ao mesmo tempo, e roda lisa?**

Domínio `imersivo`. Entra no plano quando o pedido o aciona. Skill: [`cenas-da-maquina`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/cenas-da-maquina/SKILL.md). 13 decisões, 6 módulos, 6 guias, 11 receitas.

Gatilhos que acionam o domínio: 3d, three, webgl, cena 3d, imersivo, imersiva, realidade virtual, vr, fisica, robo, orquestrador, agentes, simulacao, particulas, blender, showroom virtual, tour virtual, modelo 3d, orbit, shader, particula, three.js, threejs, cenario 3d, sistema funcionando, sistema vivo, frota, keynote, demonstracao de plataforma, ao mesmo tempo, simultane, trabalho continuo, agentic, fluxo de agente, fluxos de agente, fluxo animado de agente, fluxos animados de agente, replay de agentes, passagem entre agentes, passagem de trabalho entre agentes, sala de controle, gemeo digital, pacotes, logos de integra, andar , caminhar, passear, navegavel, 360, maquete, por dentro, robozinho, simul, sem parar, circulando, rodando, publico virtual, recalculando, milhares de, drones, entregadores, bonequinhos, acontecendo, trabalhando, chegando, andando pel, em tres dimensoes, ambiente.

## Decisões em ordem

1. Preencher a ficha de dez campos antes do código — `validate3dSceneSpec`
2. Escolher o formato 3D e o caminho de imersão pela pergunta — `explore3d`
3. Escolher o tier do canvas e respeitar o orçamento de quadro — `canvasTier`
4. Organizar palco do orquestrador, paralelismo e raias de agentes — `stageLayout`
5. Escolher o backend de renderização (WebGPU com TSL ou WebGL 2) e o pós-processamento dentro de metade do quadro — `chooseRenderBackend`
6. Dimensionar Gaussian Splatting por tier (1, 2, 4 ou 8 milhões de splats) — `gaussianSplatPlan`
7. Comprimir malhas e texturas (Draco ou meshopt, KTX2 ETC1S ou UASTC) e caber no orçamento de VRAM — `gltfBudget`
8. Usar HTML-in-Canvas e o elemento <model> onde o navegador já entrega — `htmlInCanvasPlan`
9. Planejar o sistema vivo: padrões de keynote, contagem de elementos, simulação contínua da frota (stepWork), laços sem uníssono (liveLoopPlan), pacotes pela Lei de Little, zoom semântico, logos em órbita e cinco atos (keynoteActs) — `livingSystemPlan` — `node src/cli.mjs sistema-vivo "<pedido>"`
10. Reproduzir o fluxo de trabalho agêntico com dependências, etapas em paralelo, falhas, novas tentativas e entrega de cada agente — `agentFlowTimeline` — `node src/cli.mjs fluxo-agentico --espec <arquivo.json> --html <arquivo.html>`
11. Dirigir a cena do fluxo agêntico pela topologia e montar um roteiro navegável dos acontecimentos da execução — `agentFlowStoryboard` — `node src/cli.mjs fluxo-agentico --espec <arquivo.json> --roteiro --json`
12. Escolher a camada de desenho de cada grupo pela contagem medida em 02/12/2026 (HTML 300, Canvas 2D 3.000, PixiJS 100 mil, WebGL2 1 milhão), com a carga somada abaixo de 1 — `liveSceneRenderer`
13. Gerar a página única e offline da cena viva a partir de um JSON — `node src/cli.mjs sistema-vivo --espec <json> --html <arquivo>`

## Como a skill conduz

> **Gosto do dono primeiro.** Antes de desenhar, leia `estilo-aprovado.md`, da skill `direcao-de-arte` (instalado em `~/.claude/skills/direcao-de-arte/estilo-aprovado.md`). Ele guarda o que o Alexandre aprovou e recusou, com imagens de referência: elegância de consultoria, um acento laranja queimado, uma ideia por imagem, pouca coisa na tela e movimento contínuo e fluido. Onde esta skill e o guia divergirem nas peças dele, vale o guia.

Domínio `imersivo`. Os módulos `cena-3d`, `renderizacao`, `assets-3d`, `sistema-vivo`, `fluxo-agentico` e `direcao-de-fluxo` ficam em `src/algoritmos/imersivo/`. Grafo de conhecimento em WebGL é do domínio `diagramas` (`graphEngine`).

Para mostrar uma execução entre agentes, use `node src/cli.mjs fluxo-agentico --html saida/fluxo.html`. Personalize `receitas/imersivo/fluxo-agentico.json` e passe `--espec` para mostrar os agentes e as entregas do projeto. O módulo `imersivo/fluxo-agentico.mjs` calcula a cronologia por dependência (`agentFlowTimeline`) e reconstrói qualquer instante (`agentFlowFrame`). Em um registro real, informe os horários de início e fim das tentativas. Confira a passagem em que duas entregas liberam a próxima etapa e volte ao instante de uma falha. [Guia 55](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/55-sistemas-vivos-em-escala.md#reproduzir-uma-execução-entre-agentes)

Para dirigir o trabalho de agentes, use `--roteiro` para localizar uma passagem pelos horários reais da especificação. O circuito mostra a sequência de dependências e a órbita destaca o agente que concentra mais conexões. As duas vistas permitem inspecionar uma entrega e voltar à mesma posição na cronologia. Experimente a exposição de três frentes com `--espec receitas/imersivo/fluxo-curadoria.json`. `--cena` escolhe a composição inicial e `--semente` repete a direção visual.

### Sistema vivo: muitos elementos trabalhando ao mesmo tempo

Quando o pedido é mostrar uma plataforma funcionando (frota de agentes ou robôs, pacotes, UML que se mexe, logos de integrações, roadmap, contadores), comece por `node src/cli.mjs sistema-vivo "<pedido>"` (`livingSystemPlan`) e gere a página de referência com `--espec <json> --html <arquivo>`. Categoria do pipeline: `sistemas-vivos`. Guia principal: 55.

1. **Camada pela contagem** (`liveSceneRenderer`, medida em 02/12/2026 no Chromium com placa de vídeo): HTML e SVG seguram cerca de 300 elementos se movendo, Canvas 2D 3.000, PixiJS 8.23 100 mil, WebGL2 com a posição no shader 1 milhão. Cada grupo ocupa no máximo metade da camada; a carga somada fica abaixo de 1. Texto e botões no HTML, robôs e pacotes no Canvas 2D, fluxo de dados no WebGL2; vídeo gravado pede tudo o que se move em canvas.
2. **Uma simulação move tudo** (`initWork`, `stepWork`, `workMetrics`): fila por ordem de chegada, rodízio entre agentes livres, etapas com duração sorteada, reprovação que volta ao planejamento, ferramenta lenta. Semente fixa repete a demonstração; número na tela com rótulo "cenário ilustrativo". A Lei de Little confere a contagem.
3. **Frota** (`fleetGrid`, `semanticZoom`): ponto, glifo, ícone, cartão ou robô completo pelo tamanho na tela; frota grande numa camada fora da tela, redesenhada só na célula que mudou.
4. **Pacotes e fluxo** (`packetFlowPlan`): pacotes por aresta pela Lei de Little, cor pelo assunto (entrada, chamada, resposta, verificação, reprovação, entrega) e legenda quando cada ponto vale várias mensagens.
5. **Coreografia** (`liveLoopPlan`, `keynoteActs`): fases pela razão áurea, nenhum par em uníssono, laço mestre sem salto; cinco atos (monta, liga, escala, falha, prova com número) e depois operação contínua.
6. **Logos** (`orbitLayout`, `logoNormalize`, `iconAtlasPlan`): anéis em volta do núcleo, tamanho óptico igual pela área, monocromáticos a partir de seis; kit da marca, Simple Icons ou monograma.
7. **UML vivo** (`sequenceFromWork` com `sequenceTimeline` e `stateMachineCheck`, domínio diagramas): a sequência nasce dos eventos de uma tarefa real e a máquina de estados conta os agentes por estado.

8. **Narrativa com visual fixo**: os cinco atos em blocos de texto rolam ao lado de um monitor preso que espelha a cena ao vivo; o bloco no meio da tela leva a demonstração ao ato dele. Troca de ato com View Transitions só na narração (`:root { view-transition-name: none }`), para os canvas não congelarem.

9. **Gêmeo digital** (pergunta espacial): a mesma simulação num armazém em Three.js 0.187 com robôs, visores e caixas em três `InstancedMesh`; Three.js só depois do botão, por import map com SRI (remapeando `three.core.js` para o mínimo), pôster isométrico em SVG antes; sombras só no tier vitrine.

10. **App React**: `sistema-vivo --modulo <arquivo.mjs>` gera o módulo (marcação, CSS em `@scope (.sistema-vivo)` e `montarSistemaVivo(raiz, { espec, pixi, three })` com `destruir()`); o componente pronto está em `receitas/imersivo/SistemaVivo.tsx`. Com `pixi` e mais de 3.000 robôs, a frota vai para PixiJS (9.000 robôs a 60 quadros por segundo no teste).

11. **Editor da cena**: a página traz um formulário que vira o JSON da cena (`especDoEditor`, com limites e avisos) e remonta a demonstração com o sistema editado; no artefato do Claude, vídeo e JSON saem pela capacidade `downloads`.

Prova: medidor de quadros dentro da cena (55 ou mais com a frota no tamanho mostrado), capturas de topo, meio e fim em 390 e 1440 px e o vídeo de 10 s do botão "Gravar".

12. **Momentos da execução** (guia 57): para animar o que um agente faz em cada momento (orquestrador e frota, raciocínio, chamada de ferramenta, espera, erro e retentativa, entrega, volume e pessoa no meio), abra o catálogo do guia 57 antes de desenhar: cada momento traz o movimento, a técnica, um exemplo de mercado com data e a versão no gosto do Alexandre, além da gravação quadro a quadro para as redes.

### Sequência

1. **Ficha de dez campos** (`validate3dSceneSpec`, `CAMPOS_FICHA_CENA_3D`). Os campos são:
   - objetivo e metáfora;
   - roteiro de 10 a 20 s, em quadros de 3 a 8 s;
   - dado real com fonte e data, ou "cenário ilustrativo";
   - biblioteca, estados e orçamento;
   - assinatura, a ousadia visual da cena;
   - critério de aceite e prompt contêiner.
2. **Formato e imersão:**
   - o formato 3D sai da pergunta do visitante (`explore3d`): aparência vira imagem, frente e verso vira sequência de vistas, espaço vira cena interativa a 1,6 m de altura, e alteração vira modelo editável;
   - o caminho de imersão sai de `immersionRoute`: model-viewer, WebXR com R3F ou elemento `model` do visionOS.
3. **Tier e orçamento:**
   - o tier do canvas sai de `canvasTier`: o base tem `dpr` até 1,5 e renderiza sob demanda; o vitrine tem `dpr` até 2, sombras e bloom, quando passa de 55 fps;
   - o orçamento de quadro sai de `frameBudget`: 16,7 ms a 60 Hz e 8,3 ms a 120 Hz, sem quadro longo na interação.
4. **Palco e agentes:**
   - palco do orquestrador (`stageLayout`): horizontal a partir de 1.150 px, grade 3+2 de 560 a 1.149 px e coluna abaixo disso;
   - paralelismo (`parallelTiming`, `workerPool`): parede paralela igual ao máximo das durações, com teto de `min(16, max(8, núcleos))` workers;
   - raias (`laneLayout`): uma por agente, Gantt agregado acima de 8;
   - orquestrador com etapas que se reorganizam quando a pessoa troca o tipo de tarefa: React Flow com posições do ELK (`flowLayout`, domínio diagramas), em Web Worker quando refaz a cada troca.
5. **Peças vivas sem 3D:** quando a cena pede personagem ou ícone que muda de estado pelo dado (agente lendo, pensando, esperando resposta), Rive com view model (`useViewModelInstanceNumber`, `useViewModelInstanceTrigger`) no lugar de spinner; superfície de fundo com função em Paper Shaders (`LiquidMetal`, `MeshGradient`), sem escrever GLSL.

### Regras de peso

- **Carregamento:** física (1,4 MB de WebAssembly) e VR só depois do botão. Three.js, R3F e GSAP sob demanda.
- **Assinatura:** uma por página, no herói, escolhida por `signaturePlan` (fundamentos, guia 44) entre cena WebGL fixa, Rive, vídeo, narrativa fixa, tema por rolagem e tipografia brutal; a cena 3D desta skill é a execução da primeira, com poster de reserva.
- **Visual:** cor saturada por pista (`vividPalette`), brilho nos nós centrais, contadores gigantes e malha de gradiente ao fundo.
- **Medição:** medidor de quadros na própria cena e gravação com `captureStream(30)` e `MediaRecorder`.

### Executar

- `cenas-imersivas`: `node src/cli.mjs gerar cenas-imersivas --brief ...`.
- `sistemas-vivos`: `node src/cli.mjs sistema-vivo --espec <json> --html <arquivo>` ou `node src/cli.mjs gerar sistemas-vivos --brief ...`.

### Boa escrita

Texto em cena é curto: uma ideia por quadro, resultado na frente, número em destaque. O fecho volta a uma palavra do começo.

### Profundidade

`orientacoes/imersivo/README.md`. Os principais são o 15 (cenas da máquina) e o 55 (sistemas vivos em escala). Receitas: `receitas/imersivo/`, com os laboratórios completos de orquestrador, paralelismo, robô, raias, gravação, grafo e sistema vivo (com o benchmark das camadas de desenho).

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`imersivo/cena-3d.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/cena-3d.mjs) | Immersive 3D scenes and scenes of the machine at work: ten-field spec, frame budget, orchestrator stage, parallel timing, worker pool, swimlanes, immersion route, canvas tiers and 3D format by question. | `CAMPOS_FICHA_CENA_3D`, `validate3dSceneSpec`, `frameBudget`, `stageLayout`, `parallelTiming`, `workerPool`, `laneLayout`, `immersionRoute`, `canvasTier`, `explore3d` |
| [`imersivo/renderizacao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/renderizacao.mjs) | Decides the render backend (WebGPU or WebGL2), post-processing cut by frame budget, Gaussian splat caps, HTML-in-Canvas support and the linear color target of the WebGPU canvas. | `chooseRenderBackend`, `postProcessingPlan`, `gaussianSplatPlan`, `htmlInCanvasPlan`, `linearColorTarget` |
| [`imersivo/assets-3d.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/assets-3d.mjs) | Decides 3D asset delivery: mesh compression, KTX2 texture target, VRAM estimate, glTF budgets and the <model> element plan with fallbacks. | `selectMeshCompression`, `textureTranscodeTarget`, `estimateVramBytes`, `gltfBudget`, `modelElementPlan` |
| [`imersivo/sistema-vivo.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/sistema-vivo.mjs) | Living systems at scale: platform demos with many elements working at once (agents, robots, packets, logos, UML). Picks the draw layer by animated element count (capacities measured in Chromium on | `MEDICAO_CAMADAS`, `CAMADAS_DE_DESENHO`, `phoneCapacities`, `liveSceneRenderer`, `ESTADOS_DE_TRABALHO`, `TRANSICOES_DE_TRABALHO`, `FERRAMENTAS_PADRAO`, `initWork`, `stepWork`, `workMetrics`, `continuousWork`, `sequenceFromWork`, `liveLoopPlan`, `packetFlowPlan`, `semanticZoom`, `fleetGrid`, `orbitLayout`, `logoNormalize`, `iconAtlasPlan`, `keynoteActs`, `GRAMATICA_DE_DEMO`, `isAgentFlowRequest`, `livingSystemPlan` |
| [`imersivo/fluxo-agentico.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/fluxo-agentico.mjs) | Compile once in dependency order. The same timeline drives the CLI, the chart and the inspector. Self-contained so the generated offline page only ships the seek operation, not the compiler. | `agentFlowTimeline`, `agentFlowFrame` |
| [`imersivo/direcao-de-fluxo.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/direcao-de-fluxo.mjs) | Keep the first example of each narrative beat. A failure and its retry stay paired. Events with the same timestamp share one stop, including a run completed at time zero. | `CENAS_DE_FLUXO`, `agentFlowStoryboard`, `agentFlowMap`, `agentFlowRoute` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`cenas-imersivas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/cenas-imersivas/README.md) | Cenas imersivas 3D e WebGL | Componente React com @react-three/fiber, drei e, quando pedido, rapier e xr; ou cena Three.js pura em módulo ES | exuberancia |
| [`sistemas-vivos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/sistemas-vivos/README.md) | Sistemas vivos em escala | HTML offline de uma execução com `fluxo-agentico`, página da frota com `sistema-vivo` ou componente React da frota | exuberancia |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Cenas da máquina: orquestrador, paralelismo, robô, agentes em raias, medidor de quadros e mídia gerada](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/15-cenas-da-maquina.md) | curso Frontends com Vibecoding, capítulos 33 e 34 (revisão de 26/10/2026). |
| complementar | [Grafo de conhecimento em movimento: layout de força em worker, WebGL com Sigma e modo massivo na GPU](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/16-grafo-de-conhecimento-em-movimento.md) | curso Frontends com Vibecoding, capítulo 35 (revisão de 26/10/2026). |
| complementar | [Astra: movimento, profundidade, 3D, jogo, vídeo, painel e portfólio](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/25-astra-movimento-3d-jogo-video-e-painel.md) | curso Astra Profundo, capítulos 17 a 24, 29 (esteira de geração, reaproveitamento e aprovação visual), 30 e 31 (visual do portfólio e da página no ar) (2026). |
| complementar | [WebGPU, Gaussian Splatting, HTML-in-Canvas e assets 3D](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/37-webgpu-splats-e-assets-3d.md) | pesquisa do geo-orchestrator (Perplexity, 12/11/2026) e documentação oficial do Three.js, Khronos e WebKit. |
| principal | [Sistemas vivos em escala: frota, pacotes, UML que se mexe, logos e roadmap na mesma cena](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/55-sistemas-vivos-em-escala.md) | pesquisa documental e medição própria no Chromium em 02/12/2026 (laboratório frontend-2027-lab), com as versões conferidas no registro npm na mesma data. |
| complementar | [Animações de agentes em execução: os oito momentos de uma tarefa e como cada um se move](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/57-animacoes-de-agentes-em-execucao.md) | pesquisa documental em 16/12/2026, filtrada pelo gosto do dono em `estilo-aprovado.md`. |

## Receitas (11)

Índice em [`receitas/imersivo/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/README.md):

- [`ficha-de-cena-da-maquina.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/ficha-de-cena-da-maquina.txt)
- [`fluxo-agentico.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/fluxo-agentico.json)
- [`fluxo-curadoria.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/fluxo-curadoria.json)
- [`lab-agentes-swimlane.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-agentes-swimlane.txt)
- [`lab-grafo-conhecimento.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-grafo-conhecimento.txt)
- [`lab-gravar-cena-video.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-gravar-cena-video.txt)
- [`lab-orquestrador-fluxo.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-orquestrador-fluxo.txt)
- [`lab-paralelismo-corrida.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-paralelismo-corrida.txt)
- [`lab-robo-cena-3d.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-robo-cena-3d.txt)
- [`lab-sistema-vivo.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-sistema-vivo.md)
- [`SistemaVivo.tsx`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/SistemaVivo.tsx)
