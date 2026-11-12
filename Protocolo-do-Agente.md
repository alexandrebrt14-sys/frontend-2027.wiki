# Protocolo do agente

O repositório foi preparado para que um agente o leia com objetividade e faça escolhas em sequência, gastando contexto só onde a decisão pede. A leitura é em camadas:

| Camada | Arquivo | Quando ler |
|---|---|---|
| 1. Porta de entrada | `AGENTS.md` (o `CLAUDE.md` importa este arquivo) | Sempre, uma vez |
| 2. Waves | `node src/cli.mjs waves "<pedido>"` | Sempre, no início; depois `--wave n` para a da vez |
| 3. Skills | `skills/<nome>/SKILL.md` | Só a da wave da vez |
| 4. Índice do domínio | `orientacoes/<dominio>/README.md` | Quando uma decisão pede mais do que a skill traz |
| 5. Guia | `orientacoes/<dominio>/<nn>-*.md` | O principal primeiro; os complementares só se preciso |
| 6. Receita | `receitas/<dominio>/` | Para copiar código pronto |

## Entrada por link

| Passo | Comando | O que sai |
|---|---|---|
| 1. Diagnóstico | `node src/cli.mjs diagnosticar <url>` | nota 0 a 100, perfil (painel, aplicativo, portal, landing), stack, onze áreas e gaps com a função que resolve cada um |
| 2. Plano | `node src/cli.mjs evoluir <url> --repo <código>` | 5 waves fixas e incrementais: fundação visual; estrutura, fluxos e conversão; dados e conteúdo (o perfil decide); movimento e profundidade; código e desempenho. Prompt pronto por wave |
| 3. Execução | `... --agente claude\|codex --build "<cmd>" --publicar "<cmd>" --executar` | por wave: agente implementa, build (com reparo), publica, diagnóstico de novo, comparação gravada em `saida/evolucao/<host>/` |
| 4. Rodada final | automática | wave 6 só com o que ficou abaixo de 80 |

## Passo a passo (pedido sem link)

1. **Waves.** Rode `node src/cli.mjs waves "<pedido>"` (`--repo <projeto alvo>` para ler a stack existente, `--json` para máquina). O algoritmo lê:
   - **intenção:** criar, refazer, ajustar ou auditar. Ajuste fica só nas etapas citadas; auditoria mede, corrige por waves focadas e mede de novo;
   - **escopo:** componente, peça, página ou produto, pelo primeiro substantivo;
   - **arquivos citados e stack** do `package.json` do alvo, que a wave de código respeita;
   - **pressa** ("só", "rápido"): até 3 decisões por wave e só as decisões e guias do assunto.

   Cada wave traz objetivo, o que recebe, decisões, skill e guias que cabem na janela (24 mil tokens por padrão), entrega e critério de pronto. Execute uma por vez (`--wave n`), grave a entrega e um resumo de passagem de até 10 linhas, e libere o contexto antes da próxima.

   | Pedido | Waves |
   |---|---|
   | Landing de lançamento com painel de métricas e cena 3D | 7: direção, sistema visual, estrutura, dados, cena (em duas), auditoria |
   | Ajustar os botões do cabeçalho em src/Header.tsx, só deixar mais vivos | 2: botões (1 decisão, 1 guia), auditoria |
   | Corrigir a tabela longa do painel de vendas | 2: dados (técnica e tabela), auditoria |
   | Auditar a página index.html e dizer o que falta | 3: diagnóstico, correções focadas, nova auditoria |
2. **Skills.** Carregue `frontend-exuberante`, que é o orquestrador, e depois só a skill da wave da vez.
3. **Decisões.** Resolva as decisões na ordem, chamando a função de `src/algoritmos/index.mjs` ou o comando indicado. Cada resultado alimenta o próximo passo:
   - a paleta vira tokens;
   - a escala display vira o herói;
   - o tamanho do catálogo vira a peça.
4. **Execução.** Rode `node src/cli.mjs gerar <categoria> --brief <arquivo> --simular` e depois sem `--simular`, ou implemente direto com a stack de `stacks/exuberante.json`.
5. **Fechamento.** Rode `node src/cli.mjs exuberancia <artefato>`, mire 80 ou mais e aplique as sugestões. Nada bloqueia.

## Exemplo

```
$ node src/cli.mjs plano "Carrossel de 7 páginas sobre entregabilidade"

Domínios, na ordem: direcao > fundamentos > layout > midia > qualidade
Categoria do pipeline: `pecas-sociais`
Skills a carregar: `frontend-exuberante`, `direcao-de-arte`, `sistema-visual`, `layout-e-navegacao`, `video-e-pecas`
```

O plano segue com as decisões numeradas: briefing, papel das referências, paleta, escala display, tokens, tamanho do catálogo, derivação das peças, carrossel e auditoria. Depois vêm os guias principais e os comandos de geração e auditoria.

## Como o roteador escolhe

- **Domínios:** cada domínio tem gatilhos em `taxonomia.json`, que casam no início de palavra. Assim, "gráfico" casa com "gráficos", mas não com "infográfico".
- **Categoria:** cada categoria tem gatilhos no seu `categoria.json`. Em caso de empate, vence o gatilho que aparece primeiro no pedido, porque o substantivo do início costuma ser a peça.
- **Ordem fixa:** direção abre, fundamentos entram como base e qualidade fecha. Pedido sem gatilho vira página.

A precisão do roteador é testada em nove pedidos típicos (`tests/taxonomia.test.mjs`).
