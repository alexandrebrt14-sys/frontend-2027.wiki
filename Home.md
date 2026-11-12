# frontend-2027

**Exuberância e profundidade tecnológica em visual, layout e design.**

O frontend-2027 alimenta agentes de IA (Claude Code, Codex e um pipeline com vários LLMs) com decisões prontas, algoritmos, guias e receitas para construir telas e peças que impressionam. Tudo se organiza numa [taxonomia de nove domínios](Taxonomia), sem ambiguidade nem duplicação.

| O que há | Quanto |
|---|---|
| Algoritmos | 44 módulos e 377 funções puras, sem dependência |
| Decisões mapeadas | 100, cada uma com a função que a responde |
| Skills | 9: o orquestrador e uma por domínio |
| Guias | 47, de seis cursos, oito guias de design e pesquisas de 2026 |
| Receitas | 60 arquivos de código e prompts prontos |
| Categorias do pipeline | 15 |
| Bibliotecas catalogadas | 159 |
| Testes | 208, sem rede |

> Acessibilidade e privacidade não são função deste repositório. Ele nunca é burocrático e nunca enche o caminho de travas: os portões só sugerem. Veja [Missão](Missao).

## Três portas de entrada

| Porta | Quando | Comando | Página |
|---|---|---|---|
| **Link** | Você tem a URL de uma página ou portal e quer evoluir o que existe | `node src/cli.mjs evoluir <url> --repo <código>` | [Evoluir um site pelo link](Fluxo-Evoluir-por-Link) |
| **Pedido** | Você vai criar ou ajustar algo e tem o pedido em texto | `node src/cli.mjs waves "<pedido>"` | [Trabalhar por waves](Fluxo-Waves-por-Pedido) |
| **Peça** | Você quer uma peça gerada pelos LLMs do orquestrador | `node src/cli.mjs gerar <categoria> --brief <arquivo>` | [Gerar uma peça pelo pipeline](Fluxo-Gerar-pelo-Pipeline) |

Em qualquer porta, o agente segue o [Protocolo do agente](Protocolo-do-Agente) e carrega só a skill do domínio da vez.

## Mapa da Wiki

- **Começar aqui:** [Missão](Missao), [Começar](Comecar), [Protocolo do agente](Protocolo-do-Agente).
- **Fluxos de trabalho:** [Evoluir por link](Fluxo-Evoluir-por-Link), [Waves por pedido](Fluxo-Waves-por-Pedido), [Gerar pelo pipeline](Fluxo-Gerar-pelo-Pipeline).
- **Domínios (a taxonomia):** [Direção](Dominio-Direcao), [Fundamentos visuais](Dominio-Fundamentos), [Layout e navegação](Dominio-Layout), [Dados e painéis](Dominio-Dados), [Diagramas e formatos visuais](Dominio-Diagramas), [Cenas imersivas](Dominio-Imersivo), [Mídia: vídeo, imagem e peças](Dominio-Midia), [Código e stack](Dominio-Codigo), [Qualidade](Dominio-Qualidade).
- **Referência:** [Taxonomia](Taxonomia), [Comandos](Comandos), [Categorias e portões](Categorias-e-Pipeline), [Skills](Skills), [Stack e bibliotecas](Stack-e-Bibliotecas), [Boa escrita](Boa-Escrita), [Orquestrador de LLMs](Orquestrador).
- **Manter:** [Fontes](Fontes), [Contribuir](Contribuir).
- **Página pública:** o repositório explicado em 24 capítulos, com exemplos gerados pelas próprias funções, é o décimo material do hub de design do leadlovers2026: [brasilgeo.ai/leadlovers2026/design/frontend2027](https://brasilgeo.ai/leadlovers2026/design/frontend2027/).

Gerada do repositório em 12/11/2026.
