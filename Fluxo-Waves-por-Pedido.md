# Trabalhar por waves a partir de um pedido

Quando não há link, o agente parte do pedido em texto. `waves` lê como o pedido foi feito e divide o trabalho em etapas do frontend, cada uma dentro da janela de contexto. Código: [`src/waves.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/waves.mjs) sobre o roteador [`src/taxonomia.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/taxonomia.mjs).

```bash
node src/cli.mjs waves "landing de lançamento com painel de métricas e cena 3D"
node src/cli.mjs waves "ajustar os botões do cabeçalho em src/Header.tsx, só deixar mais vivos" --wave 1
node src/cli.mjs waves "painel de vendas" --repo ../projeto --janela 16000 --json
```

## Diagnóstico e modos de refinamento

- [Diagnóstico profundo](Diagnostico-Profundo): cobertura, 18 investigações, dados não medidos e comparação de amostras equivalentes.
- [Vistoria e continuidade](Vistoria-e-Continuidade): comparação final da entrega e prompt com cinco waves dinâmicas.
- [Limpeza e visão sistêmica](Limpeza-e-Visao-Sistemica): `--modo limpeza` ou `--pedido "reduzir excessos"`; preserve funções e densidade útil.
- [Dashboards para decisão](Dashboards-para-Decisao): `dashboard contexto.json` ou `--contexto-dados contexto.json`; conecta persona, métricas, visuais, interações e ação às cinco waves. O contexto é limitado a 256 KiB e não valida a origem por si só.

## O que o algoritmo lê no pedido

| Sinal | Valores | Efeito |
|---|---|---|
| Intenção | criar, refazer, ajustar, auditar | ajuste fica só nas etapas citadas; auditoria mede, corrige por waves focadas e mede de novo |
| Escopo | componente, peça, página, produto (pelo primeiro substantivo) | componente pula a direção; produto leva a base visual inteira |
| Arquivos citados | caminhos no texto | entram como "recebe" da wave 1 |
| Stack | lida do `package.json` com `--repo` | a wave de código sai; a regra "respeite a stack" entra |
| Pressa | "só", "rápido", "simples", "apenas" | até 3 decisões por wave; só as decisões e guias que falam do assunto |

## O que cada wave traz

Objetivo, o que recebe da anterior, as decisões com a função de cada uma, a skill e os guias que cabem na janela (24 mil tokens por padrão), os comandos, a entrega e o critério de pronto. Etapa grande se divide em duas waves; sobra de uma decisão se junta à anterior.

| Pedido | Waves |
|---|---|
| Landing de lançamento com painel de métricas e cena 3D | 7: direção, sistema visual, estrutura, dados, cena (em duas), auditoria |
| Ajustar os botões do cabeçalho, só deixar mais vivos | 2: botões (1 decisão, 1 guia de ~12,8 mil tokens), auditoria |
| Corrigir a tabela longa do painel de vendas | 2: dados (técnica e tabela), auditoria |
| Criar ou refazer dashboard de vendas | 5: contexto, jornada, dados, atualização e verificação |
| Limpar excessos do portal | 5: coerência, estrutura, conteúdo, atenção e consolidação |
| Auditar index.html e dizer o que falta | 3: diagnóstico, correções focadas, nova auditoria |

## Regras de execução

- Execute uma wave por vez e carregue só o que ela lista.
- Ao fechar, grave a entrega e um resumo de passagem de até 10 linhas.
- A wave seguinte lê o resumo e a entrega, não os guias anteriores; libere o contexto entre waves.

## O roteador por baixo

`plano "<pedido>"` mostra a lista inteira de uma vez: domínios na ordem, categoria do pipeline, skills, decisões numeradas, guias e comandos. O roteador casa gatilhos no início de palavra, dá +0,5 à categoria cujo gatilho aparece primeiro e cai em `paginas` quando nada casa. Ele é avaliado por 120 pedidos em [`avaliacoes/pedidos.jsonl`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/avaliacoes/pedidos.jsonl): acerto de categoria 0,99 e cobertura de domínios 1,00 (o conjunto é o mesmo usado para ajustar os gatilhos, então o número é otimista).
