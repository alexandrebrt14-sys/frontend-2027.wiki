# Orquestrador de LLMs

O repositório não guarda chave de API nem chama provedor direto. A geração pelo pipeline passa pelo motor do geo-orchestrator, copiado em [`scripts/orquestrador/motor.py`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/scripts/orquestrador/motor.py) e apontado por `GEO_ORCHESTRATOR_DIR`. A ponte é [`src/orquestrador.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/orquestrador.mjs) e a configuração, [`config/orquestrador.json`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/config/orquestrador.json).

Tarefa do pipeline -> alias do geo-orchestrator (python cli.py models). Regras das lições de 10 a 12/11/2026: Fable só para julgamento com saída curta; geração com código no GPT Sol com task_type=code; revisão no Gemini Argon (prompt até 14 mil caracteres) com GPT Astra de reserva e Claude como terceiro provedor; falha de uma chamada tenta uma vez o candidato seguinte (alias, reserva, reservas); pesquisa com fontes na Perplexity; saída de até 12 mil tokens por chamada.

| Tarefa | Alias | Reserva | Saída máxima | Observação |
|---|---|---|---|---|
| `planejamento` | `claude_fable` | `gpt_astra` | 12.000 tokens | - |
| `codigo` | `gpt_sol` | `claude` | 8.000 tokens | task_type code |
| `revisao` | `gemini_argon` | `gpt_astra` | 4.000 tokens | prompt até 14.000 caracteres |
| `pesquisa` | `perplexity` | `perplexity_fast` | 4.000 tokens | - |
| `classificacao` | `claude_haiku` | `gpt_luna` | 2.000 tokens | - |
| `redacao` | `claude` | `gpt_sol` | 7.500 tokens | - |

Provedores por família de alias: `claude` → anthropic, `gpt` → openai, `gemini` → google, `perplexity` → perplexity, `grok` → xai. A revisão sai sempre de um provedor diferente do que gerou; quando o prompt passa do limite do alias, cai na reserva.

## Regras de uso

- Teto por execução (`--teto`) e custo real somado do `.meta.json` de cada chamada.
- Pesquisa com fontes vai para a Perplexity; uma pergunta pequena por chamada.
- Chamadas longas em partes de 12 a 16 mil tokens; timeout nunca abaixo de 15 minutos.
- O teste `tests/orquestrador.test.mjs` nunca chama o motor; `FRONTEND2027_ORQUESTRADOR_REAL=1` liga um teste de fumaça que custa centavos.

## Pesquisas que entraram no repositório

| Data | Tema | Resultado |
|---|---|---|
| 12/11/2026 | Plataforma web 2026, tendências visuais, WebGPU e assets 3D | guias 37, 38 e 39; módulos `plataforma`, `tendencias`, `renderizacao`, `assets-3d` |
| 12/11/2026 | Landing pages, gatilhos mentais, copywriting, CTAs e marketing digital | guia 42; módulo `layout/conversao.mjs` |
