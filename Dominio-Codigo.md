# Código e stack

**Com que stack, onde mora cada estado e como o código fica limpo?**

Domínio `codigo`. Entra no plano quando o pedido o aciona. Skill: [`stack-moderna-2027`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/stack-moderna-2027/SKILL.md).

Gatilhos que acionam o domínio no `plano`: stack, react, next, biblioteca, instalar, dependencia, estado, zustand, tanstack, projeto novo, versao, pwa, tailwind, echarts, three.js, typescript, npm, framework, nextjs, next.js.

## Decisões em ordem

1. Instalar a stack por camada, com o pesado carregado sob demanda — `node src/cli.mjs stack --camadas <lista>`
2. Decidir onde mora cada estado — `stateHome`
3. Adotar recurso novo de CSS pela política de Baseline — `baselinePolicy`
4. Auditar vazamento de efeitos e ouvintes — `leakAudit`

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

### Regras

- **Versões:** beta e RC ficam fora; reconfira com `npm view <pacote> version` antes de fixar.
- **Movimento em escada:** CSS e nativo primeiro, Motion para mola e gesto, GSAP quando a linha do tempo é o produto.
- **ECharts:** `dispose` ao sair da tela.

### Profundidade

`orientacoes/codigo/README.md`. O principal é o 02. Receitas: `receitas/codigo/`, com stacks, React com Tailwind, PWA, segurança e ambiente de agentes. Guia das dez bibliotecas: `bibliotecas/guia-dez-bibliotecas-20260922.md`.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`codigo/react.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/codigo/react.mjs) | React: where each piece of state lives and the leak audit for effects and listeners. Where each piece of state lives (section "Onde mora cada estado"). | `stateHome`, `leakAudit` |

## Guias

| Papel | Guia |
|---|---|
| principal | [Stack e dependências: escolher a base, projetar a árvore e ler a stack dos outros](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/codigo/02-stack-e-dependencias.md) |
| complementar | [React do Leadlovers: componente, estado, dado, movimento, portal denso e scrub de rolagem](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/codigo/33-react-leadlovers.md) |

## Receitas (10)

Índice em [`receitas/codigo/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/codigo/README.md): `ambiente-claude-code-mcp.txt`, `benchmark-stacks-frontend.txt`, `comparativo-claude-gemini.txt`, `comparativo-claude-openai.txt`, `pwa-mobile-avancado.txt`, `react-leadlovers.md`, `react-tailwind-na-pratica.txt`, `seguranca-autenticacao.txt`, `stacks-complementares-ecossistema.txt`, `stacks-e-frameworks.txt`.
