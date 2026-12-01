# Cenas imersivas

**Que cena 3D ou simulação mostra a máquina trabalhando e roda lisa?**

Domínio `imersivo`. Entra no plano quando o pedido o aciona. Skill: [`cenas-da-maquina`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/cenas-da-maquina/SKILL.md). 8 decisões, 3 módulos, 4 guias, 7 receitas.

Gatilhos que acionam o domínio: 3d, three, webgl, cena 3d, imersivo, imersiva, realidade virtual, vr, fisica, robo, orquestrador, agentes, simulacao, particulas, blender, showroom virtual, tour virtual, modelo 3d, orbit, shader, particula, three.js, threejs, cenario 3d.

## Decisões em ordem

1. Preencher a ficha de dez campos antes do código — `validate3dSceneSpec`
2. Escolher o formato 3D e o caminho de imersão pela pergunta — `explore3d`
3. Escolher o tier do canvas e respeitar o orçamento de quadro — `canvasTier`
4. Organizar palco do orquestrador, paralelismo e raias de agentes — `stageLayout`
5. Escolher o backend de renderização (WebGPU com TSL ou WebGL 2) e o pós-processamento dentro de metade do quadro — `chooseRenderBackend`
6. Dimensionar Gaussian Splatting por tier (1, 2, 4 ou 8 milhões de splats) — `gaussianSplatPlan`
7. Comprimir malhas e texturas (Draco ou meshopt, KTX2 ETC1S ou UASTC) e caber no orçamento de VRAM — `gltfBudget`
8. Usar HTML-in-Canvas e o elemento <model> onde o navegador já entrega — `htmlInCanvasPlan`

## Como a skill conduz

Domínio `imersivo`. Módulo: `src/algoritmos/imersivo/cena-3d.mjs`. Grafo de conhecimento em WebGL é do domínio `diagramas` (`graphEngine`).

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

`cenas-imersivas`: `node src/cli.mjs gerar cenas-imersivas --brief ...`.

### Boa escrita

Texto em cena é curto: uma ideia por quadro, resultado na frente, número em destaque. O fecho volta a uma palavra do começo.

### Profundidade

`orientacoes/imersivo/README.md`. O principal é o 15. Receitas: `receitas/imersivo/`, com os laboratórios completos de orquestrador, paralelismo, robô, raias, gravação e grafo.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`imersivo/cena-3d.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/cena-3d.mjs) | Immersive 3D scenes and scenes of the machine at work: ten-field spec, frame budget, orchestrator stage, parallel timing, worker pool, swimlanes, immersion route, canvas tiers and 3D format by question. | `CAMPOS_FICHA_CENA_3D`, `validate3dSceneSpec`, `frameBudget`, `stageLayout`, `parallelTiming`, `workerPool`, `laneLayout`, `immersionRoute`, `canvasTier`, `explore3d` |
| [`imersivo/renderizacao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/renderizacao.mjs) | Decides the render backend (WebGPU or WebGL2), post-processing cut by frame budget, Gaussian splat caps, HTML-in-Canvas support and the linear color target of the WebGPU canvas. | `chooseRenderBackend`, `postProcessingPlan`, `gaussianSplatPlan`, `htmlInCanvasPlan`, `linearColorTarget` |
| [`imersivo/assets-3d.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/imersivo/assets-3d.mjs) | Decides 3D asset delivery: mesh compression, KTX2 texture target, VRAM estimate, glTF budgets and the <model> element plan with fallbacks. | `selectMeshCompression`, `textureTranscodeTarget`, `estimateVramBytes`, `gltfBudget`, `modelElementPlan` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`cenas-imersivas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/cenas-imersivas/README.md) | Cenas imersivas 3D e WebGL | Componente React com @react-three/fiber, drei e, quando pedido, rapier e xr; ou cena Three.js pura em módulo ES | exuberancia |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Cenas da máquina: orquestrador, paralelismo, robô, agentes em raias, medidor de quadros e mídia gerada](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/15-cenas-da-maquina.md) | curso Frontends com Vibecoding, capítulos 33 e 34 (revisão de 26/10/2026). |
| complementar | [Grafo de conhecimento em movimento: layout de força em worker, WebGL com Sigma e modo massivo na GPU](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/16-grafo-de-conhecimento-em-movimento.md) | curso Frontends com Vibecoding, capítulo 35 (revisão de 26/10/2026). |
| complementar | [Astra: movimento, profundidade, 3D, jogo, vídeo, painel e portfólio](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/25-astra-movimento-3d-jogo-video-e-painel.md) | curso Astra Profundo, capítulos 17 a 24, 29 (esteira de geração, reaproveitamento e aprovação visual), 30 e 31 (visual do portfólio e da página no ar) (2026). |
| complementar | [WebGPU, Gaussian Splatting, HTML-in-Canvas e assets 3D](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/imersivo/37-webgpu-splats-e-assets-3d.md) | pesquisa do geo-orchestrator (Perplexity, 12/11/2026) e documentação oficial do Three.js, Khronos e WebKit. |

## Receitas (7)

Índice em [`receitas/imersivo/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/README.md):

- [`ficha-de-cena-da-maquina.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/ficha-de-cena-da-maquina.txt)
- [`lab-agentes-swimlane.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-agentes-swimlane.txt)
- [`lab-grafo-conhecimento.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-grafo-conhecimento.txt)
- [`lab-gravar-cena-video.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-gravar-cena-video.txt)
- [`lab-orquestrador-fluxo.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-orquestrador-fluxo.txt)
- [`lab-paralelismo-corrida.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-paralelismo-corrida.txt)
- [`lab-robo-cena-3d.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/imersivo/lab-robo-cena-3d.txt)
