# Taxonomia

Tudo no repositório se organiza em nove domínios. A mesma pasta de domínio aparece em `src/algoritmos/`, `orientacoes/`, `receitas/` e `tests/algoritmos/`; cada domínio tem uma skill e as suas categorias do pipeline.

A fonte única da verdade é [`taxonomia.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/taxonomia.json). O mapa completo, gerado dela por `npm run indices`, é [`TAXONOMIA.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/TAXONOMIA.md).

Ordem: [`direcao`](Dominio-Direcao) > [`fundamentos`](Dominio-Fundamentos) > [`layout`](Dominio-Layout) > [`dados`](Dominio-Dados) > [`diagramas`](Dominio-Diagramas) > [`imersivo`](Dominio-Imersivo) > [`midia`](Dominio-Midia) > [`codigo`](Dominio-Codigo) > [`qualidade`](Dominio-Qualidade). `direcao` abre todo plano, `fundamentos` entra como base visual e `qualidade` fecha.

| Domínio | Pergunta | Skill | Categorias | Decisões | Módulos | Guias |
|---|---|---|---|---|---|---|
| [Direção](Dominio-Direcao) | O que esta peça precisa provocar, para quem, e qual ousadia a torna própria da marca? | `direcao-de-arte` | - | 12 | 6 | 7 |
| [Fundamentos visuais](Dominio-Fundamentos) | Que cor, tipografia, tokens, movimento e ícones dão potência à peça? | `sistema-visual` | `tokens-tema`, `movimento`, `icones` | 18 | 11 | 9 |
| [Layout e navegação](Dominio-Layout) | Como a página se organiza, se navega e se adapta da tela larga ao celular? | `layout-e-navegacao` | `paginas`, `componentes-ui` | 19 | 5 | 7 |
| [Dados e painéis](Dominio-Dados) | Que gráfico responde à pergunta, como desenhar o volume e como mostrar muitos números por tela? | `dados-e-paineis` | `graficos`, `paineis-densos` | 9 | 5 | 5 |
| [Diagramas e formatos visuais](Dominio-Diagramas) | É um diagrama técnico mantido como código, uma peça visual de comunicação ou uma rede de nós? | `diagramas-e-formatos` | `diagramas`, `formatos-visuais`, `grafos-rede` | 11 | 6 | 4 |
| [Cenas imersivas](Dominio-Imersivo) | Que cena 3D ou sistema vivo mostra a máquina trabalhando, com quantos elementos ao mesmo tempo, e roda lisa? | `cenas-da-maquina` | `cenas-imersivas`, `sistemas-vivos` | 11 | 4 | 6 |
| [Mídia: vídeo, imagem e peças](Dominio-Midia) | Em que tamanho, ritmo e série a peça de mídia sai, e o que se deriva dela? | `video-e-pecas` | `video`, `pecas-sociais`, `apresentacoes`, `ilustracao-imagem` | 7 | 4 | 8 |
| [Código e stack](Dominio-Codigo) | Com que stack, onde mora cada estado e como o código fica limpo? | `stack-moderna-2027` | - | 15 | 5 | 4 |
| [Qualidade](Dominio-Qualidade) | A peça ficou potente, sem cara de IA, e o código está limpo? (só sugere, nunca bloqueia) | `frontend-exuberante` | - | 23 | 15 | 7 |

## Como a taxonomia aparece na prática

| Camada | Onde | Lido por |
|---|---|---|
| Decisões | `taxonomia.json` → `dominios.<id>.decisoes` | `plano`, `waves`, `evoluir` (ordem das decisões em cada wave) |
| Funções | `src/algoritmos/<dominio>/*.mjs`, reexportadas por `src/algoritmos/index.mjs` | o agente, na hora de decidir |
| Skills | `skills/<nome>/SKILL.md`, uma por domínio e o orquestrador | o agente, uma por wave |
| Guias | `orientacoes/<dominio>/<nn>-*.md`, principal ou complementar | só quando a decisão pede |
| Receitas | `receitas/<dominio>/` | para copiar código |
| Categorias | `categorias/<nome>/` com `dominio` e `gatilhos` | o pipeline `gerar` |
| Áreas do diagnóstico | `src/evolucao.mjs` → `AREAS`, cada uma com domínio e wave | `diagnosticar` e `evoluir` |

## Fronteiras entre categorias vizinhas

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
| `cenas-imersivas` e `sistemas-vivos` | Cena 3D, física e imersão são cenas-imersivas; sistema em operação com muitos elementos ao mesmo tempo (frota, pacotes, UML que se mexe, logos, roadmap, contadores) é sistemas-vivos. Gêmeo digital em 3D começa em cenas-imersivas e usa a simulação de sistemas-vivos. |
| `diagramas` e `sistemas-vivos` | Diagrama UML mantido como código e visto parado é diagramas; UML que se mexe com os eventos de uma simulação ao vivo é sistemas-vivos. |

## A guarda

O teste `tests/taxonomia.test.mjs` impede a volta da ambiguidade. Ele falha se houver módulo fora do mapa, nome exportado duas vezes, decisão sem função ou comando, categoria sem domínio, skill sobrando, índice desatualizado ou roteamento errado num dos pedidos típicos. `tests/avaliacao-roteador.test.mjs` exige acerto de 0,9 ou mais nos 120 pedidos de avaliação.
