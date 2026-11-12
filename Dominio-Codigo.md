# Código e stack

**Com que stack, onde mora cada estado e como o código fica limpo?**

Domínio `codigo`. Entra no plano quando o pedido o aciona. Skill: [`stack-moderna-2027`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/stack-moderna-2027/SKILL.md). 12 decisões, 2 módulos, 3 guias, 11 receitas.

Gatilhos que acionam o domínio: stack, react, next, biblioteca, instalar, dependencia, estado, zustand, tanstack, projeto novo, versao, pwa, tailwind, echarts, three.js, typescript, npm, framework, nextjs, next.js, tsconfig, tsc, strict, enum, satisfies, as const, tipar, tipos, uniao discriminada, maquina de estados, type stripping, migrar para typescript.

## Decisões em ordem

1. Instalar a stack por camada, com o pesado carregado sob demanda — `node src/cli.mjs stack --camadas <lista>`
2. Decidir onde mora cada estado — `stateHome`
3. Adotar recurso novo de CSS pela política de Baseline — `baselinePolicy`
4. Auditar vazamento de efeitos e ouvintes — `leakAudit`
5. Escolher o tsconfig pelo cenário (Vite, Next, Node sem build, biblioteca, monorepo, script) com as catorze chaves de rigor — `tsconfigFor` — `node src/cli.mjs tsconfig <cenario>`
6. Trocar no tsconfig as opções descontinuadas no TypeScript 6.0 e removidas no 7.0 — `deprecatedOptions`
7. Decidir se o arquivo roda com node arquivo.ts ou precisa de tsx ou bundler, pela sintaxe apagável — `runStrategy`
8. Tipar os tokens do tema com as const, satisfies e template literal types — `tokensToTypes`
9. Descrever as variantes de um componente como união discriminada de props — `variantPropsType`
10. Modelar o botão de envio como máquina de estados sem envio duplo — `buttonStateMachine`
11. Pôr o tsc --noEmit no laço do agente, com rodadas máximas e correção pelo código de erro — `agentTypeLoop` — `node src/cli.mjs ts-erro <TSxxxx>`
12. Passar as doze conferências de TypeScript antes de publicar, como sugestão — `preDeployChecks`

## Como a skill conduz

Domínio `codigo`. Módulo: `src/algoritmos/codigo/react.mjs`. Stack: `stacks/exuberante.json`. Catálogo: `bibliotecas/catalogo.json`, com 159 recursos classificados em núcleo, "quando a tela pedir" e alternativa.

### Sequência

1. **Base por tipo de página:**
   - conteúdo e campanha: Astro, com ilhas React;
   - login, painel e app: Next.js 16 sobre React 19.3;
   - relatório offline: HTML único.
2. **Stack por camada** (`node src/cli.mjs stack --camadas base,estilo-e-identidade,componentes,movimento`). As camadas são:
   - base;
   - estilo-e-identidade;
   - componentes;
   - movimento;
   - dados-e-paineis;
   - grafos-e-fluxos;
   - 3d-e-imersao;
   - mapas;
   - formularios;
   - icones-e-midia;
   - qualidade.

   Tudo o que é pesado entra por `import()` quando chega na tela: three, R3F, GSAP, ECharts, Sigma, cosmos.gl, MapLibre, deck.gl e React Flow.
3. **Estado** (`stateHome`):
   - o que dá para calcular é derivado;
   - o que vem do servidor vai para o TanStack Query;
   - o que precisa sobreviver ao F5 vai para a URL, com nuqs;
   - fonte externa usa `useSyncExternalStore`;
   - o global fica no Zustand ou no Jotai;
   - Context só para valor que muda pouco;
   - o resto é estado local.
4. **CSS novo** (`baselinePolicy`, do domínio `fundamentos`): Widely entra livre, Newly entra atrás de `@supports` com reserva, e fora do Baseline só sob pedido, sempre com data de revisão.
5. **Vazamento** (`leakAudit`): recursos criados e desfeitos batem, e 10 montagens deixam 1 ouvinte.
6. **TypeScript 6 e 7** (`tsconfigFor`, `deprecatedOptions`, `runStrategy`): tsconfig pelo cenário (Vite e React, Next, Node sem build, biblioteca, monorepo, script) com as catorze chaves de rigor; o 6.0 já traz strict, module esnext e target es2025, e o 7.0 (compilador nativo em Go, 08/07/2026) removeu baseUrl, moduleResolution node, target es5 e outFile. `node arquivo.ts` roda direto quando não há enum, namespace com valor nem parameter property (`erasableSyntaxCheck`).
7. **Tipos a serviço do visual** (`tokensToTypes`, `variantPropsType`, `buttonStateMachine`): tokens do tema em `as const satisfies` com nomes de variável CSS como template literal types; variantes de componente como união discriminada; botão de envio como máquina de estados sem envio duplo.
8. **Laço com o compilador** (`agentTypeLoop`, `tsErrorFix`, `preDeployChecks`): `tsc --noEmit` depois de cada rodada do agente, correção pela causa do código de erro (TS2322, TS2345, TS2339, TS18048...) e as doze conferências antes de publicar, como sugestão.

### Regras

- **Versões:** beta e RC ficam fora; reconfira com `npm view <pacote> version` antes de fixar.
- **Movimento em escada:** CSS e nativo primeiro, Motion para mola e gesto, GSAP quando a linha do tempo é o produto.
- **ECharts:** `dispose` ao sair da tela.

### Boa escrita

Ao pedir texto a um LLM, material em cima e pedido embaixo; descreva o alvo em vez de proibir, dê tamanho em número e poda em etapa separada. Para o agente que escreve texto de interface, ofereça `writingBrief`, `promptForWriter` e `auditCopy`.

### Profundidade

`orientacoes/codigo/README.md`. O principal é o 02; TypeScript no 40. Receitas: `receitas/codigo/`, com stacks, React com Tailwind, TypeScript para interface exuberante, PWA, segurança e ambiente de agentes. Guia das dez bibliotecas: `bibliotecas/guia-dez-bibliotecas-20260922.md`.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`codigo/react.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/codigo/react.mjs) | React: where each piece of state lives and the leak audit for effects and listeners. Where each piece of state lives (section "Onde mora cada estado"). | `stateHome`, `leakAudit` |
| [`codigo/typescript.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/codigo/typescript.mjs) | TypeScript as engineering for vivid interfaces (leadlovers2026 TypeScript guide): tsconfig by scenario, removed options, run strategy, error codes, migration steps, typed tokens and variants, button state | `TS_VERSOES`, `CHAVES_RIGOR`, `tsconfigFor`, `deprecatedOptions`, `runStrategy`, `erasableSyntaxCheck`, `TS_ERROS`, `tsErrorFix`, `PASSOS_MIGRACAO`, `migrationPlan`, `tokensToTypes`, `variantPropsType`, `buttonStateMachine`, `nextButtonState`, `agentTypeLoop`, `preDeployChecks` |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Stack e dependências: escolher a base, projetar a árvore e ler a stack dos outros](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/codigo/02-stack-e-dependencias.md) | curso Frontends com Vibecoding, capítulos 5 e 6 (revisão de 26/10/2026). |
| complementar | [React do Leadlovers: componente, estado, dado, movimento, portal denso e scrub de rolagem](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/codigo/33-react-leadlovers.md) | guia React do leadlovers2026, brasilgeo.ai/leadlovers2026/design/react/ (2026). |
| complementar | [TypeScript do Leadlovers: tsconfig, tokens e variantes tipados, dados de painel validados e compilador nativo](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/codigo/40-typescript-leadlovers.md) | guia TypeScript do leadlovers2026, brasilgeo.ai/leadlovers2026/design/typescript/ (2026). |

## Receitas (11)

Índice em [`receitas/codigo/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/README.md):

- [`ambiente-claude-code-mcp.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/ambiente-claude-code-mcp.txt)
- [`benchmark-stacks-frontend.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/benchmark-stacks-frontend.txt)
- [`comparativo-claude-gemini.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/comparativo-claude-gemini.txt)
- [`comparativo-claude-openai.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/comparativo-claude-openai.txt)
- [`pwa-mobile-avancado.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/pwa-mobile-avancado.txt)
- [`react-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/react-leadlovers.md)
- [`react-tailwind-na-pratica.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/react-tailwind-na-pratica.txt)
- [`seguranca-autenticacao.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/seguranca-autenticacao.txt)
- [`stacks-complementares-ecossistema.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/stacks-complementares-ecossistema.txt)
- [`stacks-e-frameworks.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/stacks-e-frameworks.txt)
- [`typescript-interface-exuberante.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/typescript-interface-exuberante.md)
