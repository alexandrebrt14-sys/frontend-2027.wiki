# Gerar uma peça pelo pipeline

O pipeline gera uma peça de uma das 16 categorias pelos LLMs do geo-orchestrator, com revisão em outro provedor e uma rodada de reforço. Código: [`src/pipeline.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/pipeline.mjs), [`src/orquestrador.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/orquestrador.mjs), [`src/categorias.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/categorias.mjs).

```bash
node src/cli.mjs categorias
node src/cli.mjs gerar paginas --brief briefing.md --simular          # aliases, portões e teto, sem gastar
node src/cli.mjs gerar paineis-densos --brief brief.md --teto 1.00 --saida saida/painel
```

## As cinco etapas

1. **Planejar** (tarefa `planejamento`, alias `claude_fable`): o plano da peça a partir do briefing.
2. **Gerar** (tarefa `codigo`, alias `gpt_sol`, task_type code): o artefato num bloco de código. O prompt de sistema manda ousar e escrever bem.
3. **Portões locais:** só devolvem sugestões; nenhum bloqueia a entrega.
4. **Revisar** (tarefa `revisao`, alias `gemini_argon`, reserva `gpt_astra`): sempre num provedor diferente do que gerou; responde FORTE ou REFORÇAR.
5. **Reforçar:** uma vez, quando há sugestão ou pedido de reforço. A peça sempre sai.

Teto de gasto por execução (`--teto`, US$ 1,00 por padrão) e custo real somado das chamadas. Detalhes dos aliases em [Orquestrador](Orquestrador).

## Portões

| Portão | O que mede |
|---|---|
| `svg` | viewBox, fill e letra efetiva |
| `css` | cor solta e classe dinâmica |
| `exuberancia` | pontuação de potência e cara de IA |
| `texto` | escrita do texto visível: frase longa, enchimento, vícios de máquina |

## Categorias

A lista com domínio, formato, gatilhos e portões está em [Categorias e portões](Categorias-e-Pipeline). Cada categoria tem três prompts (`planejar`, `gerar`, `revisar`) em `categorias/<nome>/prompts/` e um contrato em `categoria.json`.
