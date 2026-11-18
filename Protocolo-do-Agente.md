# Protocolo do agente

O repositório foi preparado para que um agente leia em camadas e gaste contexto só onde a decisão pede. O arquivo que o agente lê primeiro é [`AGENTS.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/AGENTS.md) (o `CLAUDE.md` o importa).

| Camada | Arquivo | Quando ler |
|---|---|---|
| 1. Porta de entrada | `AGENTS.md` | Sempre, uma vez |
| 2. Rota | `evoluir <url>`, `waves "<pedido>"` ou `gerar <categoria>` | Sempre, no início |
| 3. Skill | `skills/<nome>/SKILL.md` | Só a do domínio da wave da vez |
| 4. Índice do domínio | `orientacoes/<dominio>/README.md` | Quando uma decisão pede mais do que a skill traz |
| 5. Guia | `orientacoes/<dominio>/<nn>-*.md` | O principal primeiro; os complementares só se preciso |
| 6. Receita | `receitas/<dominio>/` | Para copiar código pronto |

## Diagnóstico e modos de refinamento

- [Diagnóstico profundo](Diagnostico-Profundo): cobertura, 18 investigações, dados não medidos e comparação de amostras equivalentes.
- [Vistoria e continuidade](Vistoria-e-Continuidade): comparação final da entrega e prompt com cinco waves dinâmicas.
- [Limpeza e visão sistêmica](Limpeza-e-Visao-Sistemica): `--modo limpeza` ou `--pedido "reduzir excessos"`; preserve funções e densidade útil.
- [Dashboards para decisão](Dashboards-para-Decisao): `dashboard contexto.json` ou `--contexto-dados contexto.json`; conecta persona, métricas, visuais, interações e ação às cinco waves. O contexto é limitado a 256 KiB e não valida a origem por si só.

## O que vale em qualquer fluxo

1. **Uma wave por vez.** O agente carrega só a skill, as decisões e os guias da wave; ao fechar, grava a entrega e um resumo de passagem de até 10 linhas (decisões, valores escolhidos, arquivos tocados). A wave seguinte lê o resumo e a entrega, não os guias anteriores; o contexto é liberado entre waves (`/clear` ou subagente novo).
2. **Decisões em ordem.** Cada decisão tem uma função em `src/algoritmos/index.mjs` ou um comando de `src/cli.mjs`; o resultado de uma alimenta a próxima (a paleta vira tokens, a escala vira o herói, o tamanho vira a peça).
3. **Stack que existe é respeitada.** Com `--repo`, o `package.json` do alvo decide; o agente não reescolhe framework.
4. **Boa escrita.** Título com a promessa em até 12 palavras, número amarrado a base e comparação, botão com verbo e objeto, sem adjetivo vazio. Antes de devolver, `auditCopy`. Veja [Boa escrita](Boa-Escrita).
5. **Fechamento mede pelo objetivo.** Evolução visual usa a nota de exuberância; limpeza compara clareza e preservação; dashboards exigem prova da consulta e da tarefa. A nota não comprova correção estatística.
6. **Crítica com print.** Capture 390 e 1440 px e compare com o briefing. Em limpeza, confirme foco e funções preservadas; em dashboards, confira bases, filtros e ação do gestor.

## Os quatro fluxos

| Fluxo | Entrada | Saída | Página |
|---|---|---|---|
| Evoluir por link | URL do site e pasta do código | diagnóstico em onze áreas, 5 waves com prompt pronto, execução com publicação e revisão, wave 6 dos gaps | [Fluxo-Evoluir-por-Link](Fluxo-Evoluir-por-Link) |
| Waves por pedido | pedido em texto | waves por etapa do frontend, estreitas quando o pedido é focado | [Fluxo-Waves-por-Pedido](Fluxo-Waves-por-Pedido) |
| Dashboard por contexto | JSON de persona, decisão, métricas e perguntas | diagnóstico do briefing e propostas condicionais, sem consulta a banco | [Dashboards-para-Decisao](Dashboards-para-Decisao) |
| Gerar pelo pipeline | categoria e briefing | peça gerada, revisada por outro provedor e reforçada uma vez | [Fluxo-Gerar-pelo-Pipeline](Fluxo-Gerar-pelo-Pipeline) |

## Proibido por padrão

- **Cor:** azul-violeta de fábrica (`#3b82f6`, `from-indigo-500 to-purple-500`), creme com terracota e quase-preto com verde-ácido.
- **Tipografia:** Inter sozinha, qualquer fonte só de sistema, título de herói (120 a 168 px) em página de leitura, título com mais de duas linhas, parágrafo sem justificar (todo texto corrido leva `text-align: justify` com `hyphens: auto`: regra do dono, 12/11/2026).
- **Componentes e layout:** cartões com o mesmo raio e a mesma sombra, e herói centralizado com três cartões.
- **Decoração:** eyebrow em caixa alta espaçada, ponto médio decorativo e seta no fim do botão.
- **Texto:** "Eleve", "Desbloqueie", "Transforme".
