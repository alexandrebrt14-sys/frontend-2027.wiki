# Layout e navegação

**Como a página se organiza, se navega e se adapta da tela larga ao celular?**

Domínio `layout`. Entra no plano quando o pedido o aciona. Skill: [`layout-e-navegacao`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/layout-e-navegacao/SKILL.md). 19 decisões, 5 módulos, 7 guias, 11 receitas.

Gatilhos que acionam o domínio: pagina, landing, site, layout, grade, grid, bento, menu, navegacao, abas, paginacao, sumario, componente, formulario, celular, mobile, cabecalho, rodape, paleta de comandos, botao, cta, chamada para acao, call to action, hero , home , portfolio, institucional, dropdown, toast, input, modal, variante, tooltip, tabs, select, design system, catalogo de componentes, card de produto, blog, e-commerce, loja virtual, conversao, landing page, heroi, prova social, gatilho mental, gatilhos, escassez, urgencia, preco, tabela de planos, pricing, quiz, calculadora, whatsapp, barra fixa, popup, faq, pagina de agradecimento, taxa de conversao, oferta, depoimento, marketing, navegabilidade, submenu, botao moderno, voltar ao topo, seletor, calendario, campo de, editor, presenca, uma tela so, hotsite, inscricao, filtro, gaveta, painel de comandos, botoes, agendar, no canto, login, upload, arrastar, janelinha, progresso, selecionar, contador, carrinho, selec.

## Decisões em ordem

1. Escolher a forma da navegação pelo número de destinos — `navForm`
2. Medir a navegação, os menus e os CTAs e listar o que falta, por peso — `scoreNavigation`
3. Melhorar a navegação de forma incremental: manter o que existe e acrescentar os próximos itens por peso a cada rodada — `navigationPlan`
4. Montar a grade: bento de 12 colunas para painel, grade pelo contêiner para cartões — `bentoLayout` — `node src/cli.mjs painel itens.json`
5. Emitir a marcação do bento pelo contrato do CSS gerado (data-id), nunca grid-area à mão — `bentoHtml`
6. Definir cada botão: elemento (botão ou link), nível na hierarquia, tamanho, dez estados e rótulo com verbo e objeto — `buttonElement`
7. Dar paleta de comandos e estado na URL quando houver muitos destinos ou filtros — `commandSearch`
8. Guiar a leitura longa com sumário que acompanha a rolagem — `scrollSpyPick`
9. Limitar o tour a 3 passos e menos de 30 s — `tourCheck`
10. Montar a sequência de seções da landing pela oferta, pelo nível de consciência e pelo canal — `landingAnatomy`
11. Compor o herói na ordem headline, subheadline, CTA, prova e mídia, visível em 390 e 1440 px — `heroSpec`
12. Contar, posicionar e colorir os CTAs, com barra fixa no celular — `ctaPlan`
13. Escolher 3 a 4 gatilhos mentais com componente, evidência e o que desgasta a marca — `persuasionLayer`
14. Distribuir a prova social por tipo, posição e densidade — `socialProofPlan`
15. Dimensionar o formulário: campos, etapas, inline ou modal, WhatsApp, quiz ou calculadora — `formPlan`
16. Montar a tabela de planos com um destaque, âncora e alternância mensal e anual — `pricingTable`
17. Preparar a página para ser citada por motores generativos: resposta no topo, FAQ e schema.org — `geoReadiness`
18. Desenhar o pós-conversão: agradecimento, próximos passos e continuação por e-mail e WhatsApp — `postConversion`
19. Pontuar a conversão da página por eixo e comparar com a mediana do setor (só sugere) — `conversionAudit`

## Como a skill conduz

> **Gosto do dono primeiro.** Antes de desenhar, leia `estilo-aprovado.md`, da skill `direcao-de-arte` (instalado em `~/.claude/skills/direcao-de-arte/estilo-aprovado.md`). Ele guarda o que o Alexandre aprovou e recusou, com imagens de referência: elegância de consultoria, um acento laranja queimado, uma ideia por imagem, pouca coisa na tela e movimento contínuo e fluido. Onde esta skill e o guia divergirem nas peças dele, vale o guia.

Domínio `layout`. Módulos: `src/algoritmos/layout/bento.mjs`, `navegacao.mjs` e `navegabilidade.mjs`.

### Sequência

0. **Tarefa da pessoa.** Para descobrir, ofereça destinos com rótulos claros e links reais. Para retomar, restaure a seção ou o recorte pela URL quando ele for compartilhável. Para comparar, use tabela ou painéis lado a lado se os valores precisam ser vistos juntos. Use abas quando a pessoa puder alternar entre visões. Para operar, mantenha à vista a ação principal e o contexto atual. A quantidade de destinos ajuda a escolher a forma depois dessa decisão.
1. **Forma da navegação** (`navForm`):
   - barra de 5 a 7 links;
   - lista suspensa de até 8 itens por categoria, com no máximo 2 níveis;
   - mega menu acima de uma dúzia de destinos, com atraso de 300 a 500 ms (`MEGA_MENU_ATRASO_MS`);
   - mega menu com paleta acima de 50 páginas;
   - barra inferior com 3 a 5 seções no celular.

   Para destinos agrupados, use links em `<nav>` e botões que indiquem se o grupo está aberto. Quando a busca abre em diálogo, confira o fechamento com `Esc` e o retorno do foco ao botão de busca.
2. **Navegabilidade incremental** (`navegabilidade.mjs`): `scoreNavigation(m.navegacao, { perfil, largura })` pontua de 0 a 1 e lista o que falta por peso; `navigationPlan({ perfil, presentes, faltam, destinos, ousadia, rodada })` mantém o que existe e acrescenta 3, 4 ou 5 itens por rodada, com CSS moderno e reserva em `@supports`. Botões e menus pelas receitas `BOTAO_MODERNO` e `MENU_MODERNO` (guia 46).
3. **Grade:**
   - painel com prioridade no topo esquerdo: `bentoLayout`, em 12 colunas a partir de 1.280 px, com o CSS de `bentoCss` (`node src/cli.mjs painel itens.json`);
   - cartões dentro de um bloco: `containerBento`, com 6 colunas, cartão de 2 e destaque de 4; até 640 px do contêiner são 2 colunas, e até 400 px, 1 coluna.
4. **Busca e estado:**
   - paleta de comandos (`commandSearch`), com nota de prefixo, trecho e subsequência, sem acento, até 14 resultados;
   - busca com rótulo, ação de limpar e orientação quando não houver resultados. Quando o produto usa anúncios de estado, comunique a contagem atual sem deslocar o foco;
   - estado na URL validado (`validateUrlState`), corrigido com `replaceState`;
   - lote por carga (`batchSize`): 100 a 150 em catálogo visual e 15 a 30 no celular.
5. **Leitura longa:**
   - tempo de leitura (`readingMinutes`) em palavras divididas por 200;
   - sumário com scroll-spy (`scrollSpyPick`, limiares em `LIMIARES_SCROLL_SPY`), só com 2 ou mais títulos (`readingMapEnabled`);
   - resumo só em seção com mais de 600 palavras (`RESUMO_ACIMA_DE_PALAVRAS`).

   Tabela longa é decisão do domínio `dados` (`tableStrategy`), que vira cartões abaixo de 600 px.
6. **Tour** (`tourCheck`): até 3 passos e menos de 30 s. Com 3 passos, 73% concluem; com 4, só 38%.
7. **Tela de investigação** (lista, visualização e detalhe lado a lado, como perguntas, resposta do modelo e fontes): `react-resizable-panels` 4.27 com `Group`, `Panel` e `Separator` (a 4.x trocou `PanelGroup` e `PanelResizeHandle`). Tamanho em `"25"` (porcentagem), em px ou em rem; `minSize` e `collapsible` no painel lateral; `useDefaultLayout({ id, storage: localStorage })` devolve `defaultLayout` e `onLayoutChanged` para o `Group` lembrar a divisão. Abaixo de 768 px, use abas com a seleção na URL (`nuqs`) quando os painéis forem visões alternativas. Se a comparação simultânea for essencial, preserve os valores juntos em tabela ou grupos empilhados. É o mesmo pacote do componente Resizable do shadcn. Serve à tela que compara e investiga; filtro de painel continua na conversa com o agente.
8. **Texto medido sem DOM** (piloto, `@chenglou/pretext` 1.0): `prepare(texto, fonte)` uma vez e `layout(preparado, largura, entrelinha)` a cada largura; `layoutNextLine` aceita uma largura por linha para o texto contornar uma figura que se move. A leitura principal continua em HTML.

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

### Conversão

Landing page: a ordem das seções, os pontos de CTA, a prova, o formulário, o preço, a camada de gatilhos e a auditoria vêm de `conversao.mjs` (`landingAnatomy`, `heroSpec`, `ctaPlan`, `persuasionLayer`, `formPlan`, `pricingTable`, `geoReadiness`, `conversionAudit`) e do guia 42; o texto vem de `escrita.mjs`. No máximo 2 gatilhos visíveis por tela, cada um com dado real.

### Contrato da grade

O CSS gerado por `bentoCss` espera `data-id` em cada peça: emita a marcação com `bentoHtml`, nunca `grid-area` à mão. Sobreposição entre irmãos é lacuna de severidade 3 na auditoria da tela. Página de leitura cabe em 5 a 15 seções e até 14 mil px (faixa das referências); acima de 21 mil é página-muro. Transição entre páginas e seções que encaixam (`scroll-snap-type: y proximity`) são apoios do guia 44 de fundamentos, sempre com reserva.

### Boa escrita

Rótulo de botão e de menu abre com verbo e objeto, em 2 a 4 palavras ("Reservar aula", não "Clique aqui"). Título de seção que já diz a mensagem do bloco vale mais que "Contexto" (`ctaLabel`, `headlineVariants`).

### Profundidade

`orientacoes/layout/README.md`. Os principais são o 06 (navegação, overlays e layout) e o 04 (componentes). Receitas: `receitas/layout/`, com navegação, formulários, mobile, i18n, SEO e os casos Booking e LATAM.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`layout/bento.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/bento.mjs) | Layout grids: dense dashboard bento packed on 12 columns with a density score, and the card grid that follows the container width. | `PEGADAS`, `bentoLayout`, `bentoCss`, `bentoHtml`, `densityScore`, `containerBento` |
| [`layout/navegacao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/navegacao.mjs) | Navigation: form by number of destinations, batch per load, mega menu delay, command palette, URL state, reading time, scroll-spy and reading map, product tour. | `navForm`, `batchSize`, `MEGA_MENU_ATRASO_MS`, `commandScore`, `commandSearch`, `validateUrlState`, `readingMinutes`, `LIMIARES_SCROLL_SPY`, `scrollSpyPick`, `CONCLUSAO_TOUR`, `tourCheck`, `readingMapEnabled`, `RESUMO_ACIMA_DE_PALAVRAS` |
| [`layout/botoes.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/botoes.mjs) | Buttons as components (leadlovers2026 buttons guide): element by situation, size scale and icon by height, 24 px circle test, enlarged touch area, one primary per region, state scan of the markup, | `buttonElement`, `TAMANHOS_BOTAO`, `PISOS_TOQUE`, `iconForHeight`, `target24Check`, `touchArea`, `HIERARQUIA_BOTAO`, `hierarchyCheck`, `ESTADOS_BOTAO`, `auditButtonMarkup`, `submitMachine`, `labelCheck`, `emailButtonHtml`, `ATRASOS_DICA_MS` |
| [`layout/conversao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/conversao.mjs) | Landing pages, persuasion and conversion (five geo-orchestrator researches, 12/11/2026). Pure functions, no dependencies. They decide structure, position, proof, offer, trigger and form; | `OFERTAS`, `VIEWPORTS`, `CONSCIENCIA`, `landingAnatomy`, `heroSpec`, `ctaPlan`, `TRIGGERS`, `persuasionLayer`, `socialProofPlan`, `formPlan`, `pricingTable`, `exitAndTiming`, `geoReadiness`, `postConversion`, `BENCHMARKS_2026`, `benchmarkSetor`, `conversionAudit` |
| [`layout/navegabilidade.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/layout/navegabilidade.mjs) | Incremental navigability: scores the navigation, menus and buttons a page already has (the `navegacao` block of MEDIR) and plans the next items by weight, a few per round, so every wave keeps | `PERFIS_NAVEGACAO`, `BOTAO_MODERNO`, `MENU_MODERNO`, `ITENS_NAVEGACAO`, `scoreNavigation`, `navigationPlan` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`paginas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/paginas/README.md) | Páginas | Página Next.js 16 com Tailwind 4, Motion e GSAP, ou HTML único com CSS moderno | css, exuberancia, texto |
| [`componentes-ui`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/componentes-ui/README.md) | Componentes de interface | componente React 19 com Tailwind 4 e Base UI | css, exuberancia, texto |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Navegação, overlays e layout por contêiner](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/06-navegacao-overlays-e-layout.md) | curso Frontends com Vibecoding, capítulos 10 e 11 (revisão de 26/10/2026). |
| complementar | [Navegação do leadlovers2026: menus, abas, paginação, sumário, paleta, tabela longa, tour e movimento](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/29-navegacao-leadlovers.md) | guia Navegação do leadlovers2026, brasilgeo.ai/leadlovers2026/design/navegacao/ (2026). |
| principal | [Botão como componente no leadlovers2026: elemento, partes, hierarquia, estados, canais, plataforma e catálogo de 60 tipos](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/35-botoes-leadlovers.md) | guia Botões do leadlovers2026, brasilgeo.ai/leadlovers2026/design/botoes/ (2026). |
| complementar | [Navegabilidade incremental: medir navegação, menus e botões e acrescentar o que falta a cada rodada](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/46-navegabilidade-incremental.md) | guia de navegação do leadlovers2026, guia de botões do leadlovers2026 e vistoria de 12/11/2026 |
| principal | [Componentes, design system e catálogo](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/04-componentes-e-catalogo.md) | curso Frontends com Vibecoding, capítulo 8 (revisão de 26/10/2026), com o código prático de componentes e design systems do mesmo curso. |
| complementar | [Formulários, estados de interação e comércio](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/11-formularios-estados-e-comercio.md) | curso Frontends com Vibecoding, capítulos 15, 21 e trecho do 16 (revisão de 26/10/2026). |
| principal | [Landing pages, persuasão e conversão: anatomia, herói, CTAs, gatilhos, prova, formulário, preço, GEO e pós-conversão](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/layout/42-landing-pages-persuasao-e-conversao.md) | pesquisa do geo-orchestrator (Perplexity, 12/11/2026), cinco levantamentos sobre anatomia e benchmarks, gatilhos mentais, copy e comunicação visual, CTAs, formulários e preços, e tendências de 2026 (GEO, demos, UGC, pós-conversão). |

## Receitas (11)

Índice em [`receitas/layout/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/README.md):

- [`botoes-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/botoes-leadlovers.md)
- [`componentes-design-systems.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/componentes-design-systems.txt)
- [`formularios-validacao.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/formularios-validacao.txt)
- [`i18n-localizacao.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/i18n-localizacao.txt)
- [`landing-page-exuberante.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/landing-page-exuberante.md)
- [`layout-mobile.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/layout-mobile.txt)
- [`navegacao-e-botoes-modernos.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/navegacao-e-botoes-modernos.md)
- [`navegacao-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/navegacao-leadlovers.md)
- [`seo-tecnico-geo-spa.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/seo-tecnico-geo-spa.txt)
- [`use-case-booking.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/use-case-booking.txt)
- [`use-case-latam.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/layout/use-case-latam.txt)
