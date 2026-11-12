# Protocolo do agente

O repositório foi preparado para que um agente o leia com objetividade e faça escolhas em sequência, gastando contexto só onde a decisão pede. A leitura é em camadas:

| Camada | Arquivo | Quando ler |
|---|---|---|
| 1. Porta de entrada | `AGENTS.md` (o `CLAUDE.md` importa este arquivo) | Sempre, uma vez |
| 2. Roteador | `node src/cli.mjs plano "<pedido>"` | Sempre, no início |
| 3. Skills | `skills/<nome>/SKILL.md` | As do plano, na ordem |
| 4. Índice do domínio | `orientacoes/<dominio>/README.md` | Quando uma decisão pede mais do que a skill traz |
| 5. Guia | `orientacoes/<dominio>/<nn>-*.md` | O principal primeiro; os complementares só se preciso |
| 6. Receita | `receitas/<dominio>/` | Para copiar código pronto |

## Passo a passo

1. **Plano.** Rode `node src/cli.mjs plano "<pedido>"`. Use `--json` quando quem lê é uma máquina.
2. **Skills.** Carregue `frontend-exuberante`, que é o orquestrador, e depois a skill de cada domínio do plano.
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
