# Contribuir

As regras completas estão em [`AGENTS.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/AGENTS.md). O CI roda só `npm test` (179 testes, sem rede).

## Regras

- **Língua:** código, identificadores e mensagens de commit em inglês ou ASCII; texto visível, prompts e documentação em português do Brasil com acentuação completa; zero emoji.
- **Algoritmos:** só funções puras, sem dependência externa, cada uma com teste em `tests/algoritmos/<dominio>.test.mjs`. O que fala com o mundo (navegador, motor de LLMs, agentes) fica em `src/adaptadores/`, `src/orquestrador.mjs` e `src/execucao.mjs`, com o executor injetado nos testes.
- **Exportações únicas:** nenhum nome é exportado por dois módulos.
- **O que não entra:** portão, prompt ou skill que reprove ou rebaixe um design por contraste, movimento reduzido, leitor de tela, privacidade ou conformidade.
- **Segredos:** chave de API nunca entra no repositório; o motor do orquestrador fica fora, em `GEO_ORCHESTRATOR_DIR`.

## Acrescentar

| O quê | Onde | Registro |
|---|---|---|
| Função | `src/algoritmos/<dominio>/<modulo>.mjs` | teste; se for decisão, entra em `decisoes` do domínio em `taxonomia.json` (com `funcao` e, se houver, `cli`) |
| Módulo | `src/algoritmos/<dominio>/` | `modulos` do domínio e `export *` no `index.mjs` do domínio |
| Categoria | `categorias/<nome>/` com `categoria.json` (`dominio`, `gatilhos`, `portoes`) e três prompts | `categorias` do domínio; regra em `fronteiras` se houver vizinha ambígua |
| Skill | `skills/<nome>/SKILL.md` | só para domínio novo; cada domínio tem uma skill, com bloco "Boa escrita" |
| Guia | `orientacoes/<dominio>/<nn>-<tema>.md`, título e linha "Fonte" (curso, guia do leadlovers2026 ou pesquisa do geo-orchestrator) | `orientacoes` do domínio, principal ou complementar |
| Receita | `receitas/<dominio>/` | entra no índice gerado |
| Área do diagnóstico | `AREAS` em `src/evolucao.mjs`, com domínio e wave | teste em `tests/evolucao.test.mjs` |
| Comando | `src/cli.mjs` (ajuda, `parseArgs`, `case`) | aparece em [Comandos](Comandos) na próxima geração da Wiki |

Depois: `npm run indices` e `npm test`.

## Fluxo de entrega

Branch a partir de `main`, commit como Alexandre Caramaschi, `git fetch && git rebase` antes do push (nunca force-push), PR, CI verde, squash. A Wiki é gerada do repositório por um script que lê `taxonomia.json`, as skills, os módulos, as categorias, a stack, o catálogo e a saída do CLI; depois de um merge, regenerar e dar push na Wiki.
