# Taxonomia

Tudo no repositório se organiza em nove domínios. A mesma pasta de domínio aparece em `src/algoritmos/`, `orientacoes/`, `receitas/` e `tests/algoritmos/`; cada domínio tem uma skill e as suas categorias do pipeline.

A fonte única da verdade é [`taxonomia.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/taxonomia.json). O mapa completo, gerado dela por `npm run indices`, é [`TAXONOMIA.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/TAXONOMIA.md).

Ordem: [`direcao`](Dominio-Direcao) > [`fundamentos`](Dominio-Fundamentos) > [`layout`](Dominio-Layout) > [`dados`](Dominio-Dados) > [`diagramas`](Dominio-Diagramas) > [`imersivo`](Dominio-Imersivo) > [`midia`](Dominio-Midia) > [`codigo`](Dominio-Codigo) > [`qualidade`](Dominio-Qualidade).

| Domínio | Pergunta | Skill | Categorias | Módulos |
|---|---|---|---|---|
| [Direção](Dominio-Direcao) | O que esta peça precisa provocar, para quem, e qual ousadia a torna própria da marca? | `direcao-de-arte` | - | 3 |
| [Fundamentos visuais](Dominio-Fundamentos) | Que cor, tipografia, tokens, movimento e ícones dão potência à peça? | `sistema-visual` | `tokens-tema`, `movimento`, `icones` | 7 |
| [Layout e navegação](Dominio-Layout) | Como a página se organiza, se navega e se adapta da tela larga ao celular? | `layout-e-navegacao` | `paginas`, `componentes-ui` | 2 |
| [Dados e painéis](Dominio-Dados) | Que gráfico responde à pergunta, como desenhar o volume e como mostrar muitos números por tela? | `dados-e-paineis` | `graficos`, `paineis-densos` | 3 |
| [Diagramas e formatos visuais](Dominio-Diagramas) | É um diagrama técnico mantido como código, uma peça visual de comunicação ou uma rede de nós? | `diagramas-e-formatos` | `diagramas`, `formatos-visuais`, `grafos-rede` | 5 |
| [Cenas imersivas](Dominio-Imersivo) | Que cena 3D ou simulação mostra a máquina trabalhando e roda lisa? | `cenas-da-maquina` | `cenas-imersivas` | 1 |
| [Mídia: vídeo, imagem e peças](Dominio-Midia) | Em que tamanho, ritmo e série a peça de mídia sai, e o que se deriva dela? | `video-e-pecas` | `video`, `pecas-sociais`, `apresentacoes`, `ilustracao-imagem` | 4 |
| [Código e stack](Dominio-Codigo) | Com que stack, onde mora cada estado e como o código fica limpo? | `stack-moderna-2027` | - | 1 |
| [Qualidade](Dominio-Qualidade) | A peça ficou potente, sem cara de IA, e o código está limpo? (só sugere, nunca bloqueia) | `frontend-exuberante` | - | 3 |

## Fronteiras entre categorias vizinhas

Quando duas categorias parecem servir ao mesmo pedido, a regra abaixo decide.

| Entre | Regra |
|---|---|
| `diagramas` e `formatos-visuais` | Diagrama técnico mantido como código (arquitetura, C4, sequência, ER, estados, fluxo que vai ser editado) vai para diagramas; peça de comunicação desenhada para ser vista (infográfico, roadmap, funil, matriz, canvas, linha do tempo, fluxograma de apresentação) vai para formatos-visuais. |
| `diagramas` e `grafos-rede` | Até 300 nós com posição pensada é diagrama; rede com layout de força, busca e exploração (de centenas a milhões de nós) é grafos-rede, com o motor dado por graphEngine. |
| `graficos` e `paineis-densos` | Um gráfico isolado (option do ECharts ou SVG) é graficos; uma tela com vários números, KPIs e gráficos em grade é paineis-densos. |
| `paginas` e `paineis-densos` | Página para ler e converter (landing, artigo, curso, captura) é paginas; tela de operação e decisão com muitos números é paineis-densos. |
| `paginas` e `componentes-ui` | Uma página inteira é paginas; uma peça reutilizável (botão, campo, cartão, modal) com variantes é componentes-ui. |
| `movimento` e `video` | Micro-interação e animação de interface em CSS ou Motion é movimento; peça audiovisual com cenas, ritmo e exportação é video. |
| `pecas-sociais` e `apresentacoes` | Carrossel, card, capa e miniatura são pecas-sociais; deck de slides é apresentacoes. |
| `ilustracao-imagem` e `pecas-sociais` | Imagem gerada ou ilustração isolada é ilustracao-imagem; a peça montada com texto, grade e tamanho de canal é pecas-sociais. |
| `cenas-imersivas` e `grafos-rede` | Cena 3D, física e simulação são cenas-imersivas; grafo de conhecimento em WebGL é grafos-rede. |

## O que a reorganização desfez

Antes, os módulos tinham o nome da fonte de onde vieram, e a mesma regra aparecia em vários lugares. Ficou assim:

| Antes | Agora |
|---|---|
| `tableStrategy`, `longTable` e `listLadder`, que discordavam (virtualizar acima de 300 ou de 2.000 linhas) | `tableStrategy` único: nativa com corte até 300 linhas, nativa até 2.000, virtualizada até 100 mil, depois servidor ou canvas |
| `staggerDelays`, `entryChain` e outros escalonamentos | `stagger(n, { perfil })` com os perfis interface e painel; `staggerFrames` só para quadros do Remotion |
| `rateCell` e `occupancy` | `rate`, que separa ausência, zero e base zero e mantém o rótulo 30/40 |
| `tipografia.mjs` e `escala-display.mjs` com duas entrelinhas e duas tabelas de razões | `fundamentos/tipografia.mjs`, com uma tabela `RAZOES`, um `fluidClamp` e um `lineHeightFor` |
| Cinco tabelas de tamanhos, com a miniatura definida duas vezes | `TAMANHOS` único; tamanhos de geração com o sufixo `-geracao` |
| Dois verificadores de cor solta e dois leitores de letra em SVG | `auditCss` sobre `looseColors`; `auditSvg` sobre `resolveFontPx` |
| "cena" para vídeo e para 3D; "formato" para peça e para proporção | `PARTES_CENA_VIDEO`, `CAMPOS_FICHA_CENA_3D`, `FORMATOS_VISUAIS`, `PROPORCOES` |
| Três ordens de briefing | Um briefing em sete partes, com `referenceRoles` para as referências |
| 15 categorias com `landing-exuberante` repetindo `layout-paginas` | 15 categorias com domínio e gatilhos: `paginas` une as duas, `video-motion` vira `video`, entra `pecas-sociais` |
| 10 skills, uma delas atravessando seis assuntos | 9 skills, o orquestrador e uma por domínio |

O teste `tests/taxonomia.test.mjs` impede a volta da ambiguidade. Ele falha se houver:

- módulo fora do mapa;
- nome exportado duas vezes;
- decisão sem função;
- categoria sem domínio;
- skill sobrando;
- índice desatualizado;
- roteamento errado num dos nove pedidos típicos.
