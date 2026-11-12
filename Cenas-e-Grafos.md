# Cenas e grafos

Este é o lado mais exuberante do repositório. São as cenas que mostram a máquina trabalhando, dos capítulos bônus 33 a 35 do curso. Os guias completos ficam em `orientacoes/15-cenas-da-maquina.md` e `orientacoes/16-grafo-de-conhecimento-em-movimento.md`, e os laboratórios em `receitas/curso/lab-*.txt`.

## Ficha de cena

Toda cena começa por uma ficha de dez campos:

1. objetivo didático
2. metáfora
3. roteiro de 10 a 20 s, em quadros de 3 a 8 s
4. dado real, com fonte e data, ou o rótulo "cenário ilustrativo"
5. biblioteca
6. estados: sem WebGL e celular fraco
7. orçamento
8. assinatura, a ousadia visual da cena
9. critério de aceite
10. prompt contêiner

`validateSceneSpec` aponta o que falta.

## As cenas do curso

| Cena | Técnica | Números |
|---|---|---|
| Orquestrador com harness | React Flow 12.11, arestas animadas por etapa | 9 nós, `fitView` 0,08, zoom de 0,6 a 1, layout horizontal, 3+2 ou coluna |
| Paralelismo | Web Workers por Blob URL | 1.024 tarefas e varredura de 1 a 16 workers. A medição de referência deu parede paralela de 221 s contra soma sequencial de 360 s |
| Corrida de tokens | GSAP 3.15, linha do tempo pausada | 300 tokens a 5, 480 e 1.700 tokens/s, comprimidos em 12 s |
| Braço robótico | Three.js 0.184, R3F, Rapier, XR | Ciclo de 7 fases, 4 cubos, gravidade 9,81. O peso é 0 kB antes do clique e cerca de 2,5 MB depois |
| Agentes em raias | Motion, mola 260/26 | Um agente por raia, mínimo de 4, Gantt agregado acima de 8 |
| Medidor e gravação | `captureStream(30)`, `MediaRecorder` | 6 s a 4 Mbps, testando AV1, VP9, VP8 e H.264 nessa ordem; partículas em 120, 400, 1.500 e 5.000 |
| Mídia gerada | Veo e imagem por API | WebP de 1.280 px até 90 kB; vídeo de 8 s em 720p entre 1 e 2 MB |

## Orçamento e tiers

- **Quadro:** 16,7 ms a 60 Hz e 8,3 ms a 120 Hz. Nenhum quadro longo (acima de 50 ms) durante a interação.
- **Tier base:** `dpr` até 1,5 e `frameloop="demand"`.
- **Tier vitrine:** `dpr` até 2, sombras e bloom, ligado quando o medidor passa de 55 fps no desktop.

## Grafo de conhecimento

| Nós | Motor |
|---|---|
| até 300 | React Flow |
| até 3 mil | d3-force em Canvas 2D |
| até 8 mil | Cytoscape ou vis-network |
| até 100 mil | Sigma 3 com Graphology em WebGL (testado a 20 mil) |
| acima de 100 mil | cosmos.gl na GPU, até 1 milhão (testado a 200 mil) |

- **Layout:** ForceAtlas2 roda em Web Worker e para por convergência.
- **Tamanho do nó:** raiz do grau relativo, entre 2,5 e 14.
- **Configuração do Sigma:** varia com o número de nós (`sigmaSettings`).
- **Busca:** acha a entidade em até 5 s.
- **Visual:** cor por comunidade vinda da paleta vibrante, brilho nos nós centrais e destaque dos vizinhos.

## Caminhos de imersão

| Pedido | Caminho |
|---|---|
| Objeto pronto com realidade aumentada | model-viewer 4.3.1 |
| Cena própria com física ou realidade virtual | WebXR com R3F, cerca de 2,5 MB carregados sob demanda |
| Ambiente em volta da página | Elemento `model` com USDZ no Safari do visionOS |

Vídeo em 360 graus não conta como imersão.
