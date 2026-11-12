# Layout e navegação

**Como a página se organiza, se navega e se adapta da tela larga ao celular?**

Domínio `layout`. Entra no plano quando o pedido o aciona. Skill: [`layout-e-navegacao`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/layout-e-navegacao/SKILL.md).

Gatilhos que acionam o domínio no `plano`: pagina, landing, site, layout, grade, grid, bento, menu, navegacao, abas, paginacao, sumario, componente, formulario, celular, mobile, cabecalho, rodape, paleta de comandos, botao, cta, chamada para acao, call to action, hero , home , portfolio, institucional, dropdown, toast, input, modal, variante, tooltip, tabs, select, design system, catalogo de componentes, card de produto, blog, e-commerce, loja virtual.

## Decisões em ordem

1. Escolher a forma da navegação pelo número de destinos — `navForm`
2. Montar a grade: bento de 12 colunas para painel, grade pelo contêiner para cartões — `bentoLayout` — `node src/cli.mjs painel itens.json`
3. Definir cada botão: elemento (botão ou link), nível na hierarquia, tamanho, dez estados e rótulo com verbo e objeto — `buttonElement`
4. Dar paleta de comandos e estado na URL quando houver muitos destinos ou filtros — `commandSearch`
5. Guiar a leitura longa com sumário que acompanha a rolagem — `scrollSpyPick`
6. Limitar o tour a 3 passos e menos de 30 s — `tourCheck`

## Como a skill conduz

Domínio `layout`. Módulos: `src/algoritmos/layout/bento.mjs` e `navegacao.mjs`.

### Sequência

1. **Forma da navegação** (`navForm`):
   - barra de 5 a 7 links;
   - lista suspensa de até 8 itens por categoria, com no máximo 2 níveis;
   - mega menu acima de uma dúzia de destinos, com atraso de 300 a 500 ms (`MEGA_MENU_ATRASO_MS`);
   - mega menu com paleta acima de 50 páginas;
   - barra inferior com 3 a 5 seções no celular.
2. **Grade:**
   - painel com prioridade no topo esquerdo: `bentoLayout`, em 12 colunas a partir de 1.280 px, com o CSS de `bentoCss` (`node src/cli.mjs painel itens.json`);
   - cartões dentro de um bloco: `containerBento`, com 6 colunas, cartão de 2 e destaque de 4; até 640 px do contêiner são 2 colunas, e até 400 px, 1 coluna.
3. **Busca e estado:**
   - paleta de comandos (`commandSearch`), com nota de prefixo, trecho e subsequência, sem acento, até 14 resultados;
   - estado na URL validado (`validateUrlState`), corrigido com `replaceState`;
   - lote por carga (`batchSize`): 100 a 150 em catálogo visual e 15 a 30 no celular.
4. **Leitura longa:**
   - tempo de leitura (`readingMinutes`) em palavras divididas por 200;
   - sumário com scroll-spy (`scrollSpyPick`, limiares em `LIMIARES_SCROLL_SPY`), só com 2 ou mais títulos (`readingMapEnabled`);
   - resumo só em seção com mais de 600 palavras (`RESUMO_ACIMA_DE_PALAVRAS`).

   Tabela longa é decisão do domínio `dados` (`tableStrategy`), que vira cartões abaixo de 600 px.
5. **Tour** (`tourCheck`): até 3 passos e menos de 30 s. Com 3 passos, 73% concluem; com 4, só 38%.

### Regras de página

- **Estrutura:** HTML semântico com um h1 e headings em ordem, sem rolagem horizontal de 390 a 1440 px.
- **Herói:** em `100svh`, com a escala display do domínio `fundamentos`.
- **Ritmo das seções:** bloco gigante, bento denso, faixa de números e prova em vídeo ou cena.
- **Componentes:** decidem a própria forma por container query.

### Botões

Use o módulo `src/algoritmos/layout/botoes.mjs` e decida nesta ordem.

1. **Elemento** (`buttonElement`). Botão faz algo e link leva a algum lugar:
   - ação vira `<button>`, e em formulário leva `type`;
   - navegação vira `<a href>`;
   - ação que altera dados fora de um formulário vira um `<form method="post">`;
   - diálogo abre com `commandfor` e `command`, sem JavaScript.
2. **Hierarquia** (`hierarchyCheck`, `HIERARQUIA_BOTAO`): no máximo um primário por região, com os oito níveis em ordem fixa.
3. **Tamanho e toque:**
   - tamanhos de 32, 36, 44, 52 e 64 px (`TAMANHOS_BOTAO`);
   - ícone de 16, 20 ou 24 px conforme a altura (`iconForHeight`);
   - o teste do círculo de 24 px (`target24Check`);
   - a área de toque com `max(100%, 44px)` (`touchArea`).
4. **Dez estados** (`ESTADOS_BOTAO`). A varredura do HTML (`auditButtonMarkup`) acusa:
   - `<button>` sem `type` dentro de formulário;
   - `href="#"`;
   - `disabled` durante o envio;
   - `<div onclick>`.

   O envio passa pela máquina de estados de `submitMachine`: uma chave de idempotência por intenção, com novos cliques ignorados durante o envio.
5. **Rótulo** (`labelCheck`):
   - verbo no infinitivo mais o objeto, em caixa de frase;
   - nada de "Clique aqui" ou "Saiba mais";
   - exclusão e pagamento levam o número ou o valor ("Excluir 3 contatos", "Pagar R$ 97").
6. **Contexto:**
   - e-mail com tabela e VML, até 240 x 48 px (`emailButtonHtml`);
   - dica com atraso de 350 ms para mostrar e 150 ms para esconder (`ATRASOS_DICA_MS`).

A cor, os estados derivados, o raio e o movimento do botão ficam no domínio `fundamentos` (`buttonStateTokens`). Guia principal: `orientacoes/layout/35-botoes-leadlovers.md`. Receitas: `receitas/layout/botoes-leadlovers.md`, com o contrato em CSS, Tailwind 4 e React 19, o e-mail com VML, Invoker Commands, popover com anchor e envio seguro.

### Executar

- `paginas`: landing, artigo, curso, captura e vitrine.
- `componentes-ui`: peça reutilizável com variantes.

### Profundidade

`orientacoes/layout/README.md`. Os principais são o 06 (navegação, overlays e layout) e o 04 (componentes). Receitas: `receitas/layout/`, com navegação, formulários, mobile, i18n, SEO e os casos Booking e LATAM.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`layout/bento.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/bento.mjs) | Layout grids: dense dashboard bento packed on 12 columns with a density score, and the card grid that follows the container width. | `PEGADAS`, `bentoLayout`, `bentoCss`, `densityScore`, `containerBento` |
| [`layout/navegacao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/navegacao.mjs) | Navigation: form by number of destinations, batch per load, mega menu delay, command palette, URL state, reading time, scroll-spy and reading map, product tour. | `navForm`, `batchSize`, `MEGA_MENU_ATRASO_MS`, `commandScore`, `commandSearch`, `validateUrlState`, `readingMinutes`, `LIMIARES_SCROLL_SPY`, `scrollSpyPick`, `CONCLUSAO_TOUR`, `tourCheck`, `readingMapEnabled`, `RESUMO_ACIMA_DE_PALAVRAS` |
| [`layout/botoes.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/botoes.mjs) | Buttons as components (leadlovers2026 buttons guide): element by situation, size scale and icon by height, 24 px circle test, enlarged touch area, one primary per region, state scan of the markup, | `buttonElement`, `TAMANHOS_BOTAO`, `PISOS_TOQUE`, `iconForHeight`, `target24Check`, `touchArea`, `HIERARQUIA_BOTAO`, `hierarchyCheck`, `ESTADOS_BOTAO`, `auditButtonMarkup`, `submitMachine`, `labelCheck`, `emailButtonHtml`, `ATRASOS_DICA_MS` |

## Categorias do pipeline

| Categoria | Título | Gatilhos | Portões |
|---|---|---|---|
| [`paginas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/paginas/README.md) | Páginas | pagina, landing, site, lancamento, artigo, captura, vitrine, home , institucional, portfolio, blog, e-commerce | css, exuberancia |
| [`componentes-ui`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/componentes-ui/README.md) | Componentes de interface | botao, cta, componente, formulario, modal, card de interface, design system, variante, input, dropdown, toast, tooltip, tabs, select, card de produto, catalogo de componentes, checkbox | css, exuberancia |

## Guias

| Papel | Guia |
|---|---|
| principal | [Navegação, overlays e layout por contêiner](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/06-navegacao-overlays-e-layout.md) |
| complementar | [Navegação do leadlovers2026: menus, abas, paginação, sumário, paleta, tabela longa, tour e movimento](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/29-navegacao-leadlovers.md) |
| principal | [Botão como componente no leadlovers2026: elemento, partes, hierarquia, estados, canais, plataforma e catálogo de 60 tipos](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/35-botoes-leadlovers.md) |
| principal | [Componentes, design system e catálogo](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/04-componentes-e-catalogo.md) |
| complementar | [Formulários, estados de interação e comércio](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/11-formularios-estados-e-comercio.md) |

## Receitas (9)

Índice em [`receitas/layout/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/README.md): `botoes-leadlovers.md`, `componentes-design-systems.txt`, `formularios-validacao.txt`, `i18n-localizacao.txt`, `layout-mobile.txt`, `navegacao-leadlovers.md`, `seo-tecnico-geo-spa.txt`, `use-case-booking.txt`, `use-case-latam.txt`.
