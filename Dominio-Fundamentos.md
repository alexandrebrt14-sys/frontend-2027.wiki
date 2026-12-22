# Fundamentos visuais

**Que cor, tipografia, tokens, movimento e ícones dão potência à peça?**

Domínio `fundamentos`. Entra em todo plano como base visual (as 3 primeiras decisões quando o pedido não o aciona). Skill: [`sistema-visual`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/sistema-visual/SKILL.md). 18 decisões, 11 módulos, 9 guias, 7 receitas.

Gatilhos que acionam o domínio: cor , paleta, gradiente, tipografia, fonte, titulo, tokens, tailwind, tema, css, movimento, mola, easing, rolagem, scroll, parallax, icone, sprite, favicon, emoji, pictograma, transicao, microinteracao, motion, shimmer, skeleton, hover, animac, revelacao, fontes, design.md, regras visuais, escala tipografica, variaveis css, contraste, modo escuro, superficie, fundo por secao, secao invertida, assinatura, vanguarda, letreiro, marquee, cursor, preloader, scroll-snap, fonte variavel, som de interface, thumb, thumbnail, og:image, imagem de compartilhamento, cores, anima, sombra, espacamento, modo claro, raios de borda, simbolo, balanc, piscar, deslizar, infla, quando eu tocar, ganhe vida, girando, encolhe, chacoalh, icones.

## Decisões em ordem

1. Gerar a paleta no limite do gamut, com harmonia, malha de gradiente e brilho — `vividPalette` — `node src/cli.mjs vibrante --matiz <h> --esquema neon --vars`
2. Dar cor à página de leitura por superfícies alternadas por seção: base, tingida, invertida e uma malha no herói — `sectionSurfaces`
3. Gerar a escala display pelo tipo: herói de 120 a 168 px numa peça de uma linha; página de leitura com título de 48 a 96 px e seções até 48 px, pela coluna — `displayScale` — `node src/cli.mjs display --hero 168 --vars`
4. Escolher a família display e a de texto pelo tom e pela ousadia, usando o que o projeto já carrega; nunca só fonte de sistema — `fontPairing`
5. Levar cor, tipografia, raio e espaço para tokens no @theme do Tailwind 4 — `designTokensToTheme`
6. Dar a cada movimento a duração do seu papel e uma curva (mola ou bezier em linear()) — `durationFor` — `node src/cli.mjs mola --tipo elastica`
7. Escalonar entradas pelo perfil (interface ou painel) — `stagger`
8. Ligar revelação, profundidade e scrub à rolagem — `parallaxCss`
9. Compor a interação pela tarefa e pelo perfil, com técnicas que cabem no orçamento, uma reserva funcional e uma prova no destino — `signaturePlan` — `node src/cli.mjs assinatura --perfil landing --objetivo demonstrar --ousadia 3`
10. Escolher entrega e traço dos ícones — `iconDelivery`
11. Dar à página um thumb de compartilhamento próprio em alta definição (1200 x 630 renderizado em 2x, JPEG 88, até 600 KB) e o favicon completo em vetor — `thumbSvg` — `node src/cli.mjs thumb --titulo "<título>" --numeros "93:decisões" --saida og.jpg`
12. Derivar da marca os estados, o rótulo legível, o raio e o movimento dos botões — `buttonStateTokens`
13. Escolher os recursos de plataforma de 2026 que entram e a reserva de cada um, pelo selo Baseline — `platformAdoption`
14. Emitir o bloco @supports com a reserva de cada recurso novo — `progressiveCss`
15. Medir na página servida os recursos de plataforma revisados em 19/11/2026, adotar os que faltam na ordem do perfil e corrigir a sintaxe renomeada (anchors- no plural, masonry antigo, só ::-webkit-scrollbar) — `platformOpportunities`
16. Escalonar a entrada de irmãos em CSS puro com sibling-index() — `staggerCss`
17. Título de pôster que preenche a largura com text-fit — `textFitHero`
18. Variar posição e rotação de elementos com random() — `randomScatterCss`

## Como a skill conduz

> **Gosto do dono primeiro.** Antes de desenhar, leia `estilo-aprovado.md`, da skill `direcao-de-arte` (instalado em `~/.claude/skills/direcao-de-arte/estilo-aprovado.md`). Ele guarda o que o Alexandre aprovou e recusou, com imagens de referência: elegância de consultoria, um acento laranja queimado, uma ideia por imagem, pouca coisa na tela e movimento contínuo e fluido. Onde esta skill e o guia divergirem nas peças dele, vale o guia.

Domínio `fundamentos`. Módulos em `src/algoritmos/fundamentos/`: `cor`, `paleta`, `superficies`, `tipografia`, `tokens`, `movimento`, `rolagem` e `icones`. As três primeiras decisões entram em todo plano.

### Sequência

1. **Paleta** (`vividPalette`; `node src/cli.mjs vibrante --matiz <h> --esquema neon --vars`):
   - escala de 11 tons no limite do gamut (`vividScale`);
   - harmonias complementar, tríade, tétrade, análoga e neon (`harmony`);
   - neutros tingidos, malha de gradiente (`meshGradient`), conic-gradient e brilho (`glow`).

   Séries de gráfico usam `categoricalSeries` e são validadas com `paletteNeighbors`: distância OKLab de pelo menos 0,15. Estados usam `statusPalette`, e séries de peças usam `seriesHues`.

   **Conferência no build com Color.js** (`colorjs.io` 0.7.1, devDependency do projeto alvo, nunca dentro de `src/algoritmos`): a escala sai em P3 e o build grava a versão sRGB com `new Color(c).toGamut({ space: 'srgb' })`, que segue o mapeamento do CSS Color 4. Esse mapeamento serve de segunda leitura para o `inSrgbGamut` do `cor.mjs`, porque quem escreve não corrige a própria prova. A razão de cada par de texto e fundo dos dois temas entra no relatório como dado (`Color.contrast(a, b, algoritmo)`, com o algoritmo de razão que o projeto adota).
2. **Superfícies por seção** (`sectionSurfaces`, `sectionSurfacesCss`): página de leitura ganha cor pelo fundo de cada seção, não só pelos acentos (acento em título e chip sobre branco contínuo deixa o eixo de cor em 0,25 a 0,30). Quatro superfícies, como Stripe, Linear, Mercury e Supabase: `base`, `tingida` (8 a 24% da marca em `color-mix` sobre o fundo da página), `invertida` (quase-preto sobre página clara, ou o contrário, com a tinta trocada) e `malha` (só no herói, `meshGradient`). Ousadia 1 alterna base e tingida; 2 inverte uma seção a cada 4; 3 põe a malha no herói e inverte a cada 3. Nunca duas invertidas seguidas, a última antes do rodapé nunca inverte, e a semente decide onde o ritmo começa. Tokens por `[data-superficie="..."]` (`--superficie-fundo`, `--superficie-tinta`, `--superficie-acento`, `--superficie-borda`), transição de 320 ms só em fundo e cor, nenhum hex cru.
3. **Tipografia** (`displayScale`; `node src/cli.mjs display --hero 168 --vars`):
   - herói de 120 a 168 px, com pelo menos 5 vezes o corpo no celular;
   - entrelinha (`lineHeightFor`), tracking (`trackingFor`) e peso (`weightFor`) seguem o tamanho;
   - o contraste de tamanho (`sizeContrast`) deve ficar em 8 ou mais, o nível dramático.

   Para páginas de leitura, use `fluidScale`. Todas as razões estão em `RAZOES`.
4. **Tokens** (`designTokensToTheme`, `resolveDtcg`): DTCG em três camadas, com aliases resolvidos até 8 saltos. O DESIGN.md é convertido para o `@theme` do Tailwind 4.
   - Cor derivada sai de `color-mix`, nunca escrita à mão (`derivedStatesCost`).
   - A cascata se resolve com `cascadeWinner`.
   - Recurso novo de CSS entra pela política de `baselinePolicy`.
5. **Movimento** (`durationFor`, `ORCAMENTO_MS`):
   - durações por papel: feedback de 90 a 160 ms, componente de 180 a 320 ms, tela de 320 a 520 ms, entrada de 500 a 900 ms e assinatura de 900 a 1.800 ms;
   - curva por mola (`springEasing`, `MOLAS`) ou por bezier amostrado em `linear()` (`bezierToLinear`);
   - `durationCheck` aceita de 100 a 900 ms;
   - uma assinatura por página, no herói.

   Escada de bibliotecas, do mais leve ao mais pesado: CSS e `animation-timeline`; Motion 14 (mola, `pinch`, `press`, `layout` com `mass: "auto"`); GSAP 3.15 com SplitText, ScrollTrigger, Flip, MorphSVG e DrawSVG, todos no pacote `gsap` e sem custo; Rive 4.41 com view model (`useViewModel`, `useViewModelInstanceNumber`) quando o dado real conduz a animação; dotLottie (`@lottiefiles/dotlottie-react`) para loop sem interação. Rive, dotLottie e GSAP entram por `import()` quando a peça chega na tela.
   **Superfície em shader** (Paper Shaders, `@paper-design/shaders-react` 0.0.83 em versão exata): `MeshGradient`, `GrainGradient`, `LiquidMetal`, `Dithering` e mais 26 prontos, com `colors` vindos da paleta e `maxPixelCount` para limitar a GPU. Só com função: a superfície carrega a marca ou responde à rolagem, porque o radar marca o shader de fundo sem função como saturado. `StaticMeshGradient` com as mesmas cores é a reserva parada.
6. **Escalonamento** (`stagger`): o perfil `interface` usa 40 ms com teto de 400 ms, e o perfil `painel` usa 60 a 90 ms com teto de 1.600 ms. A coreografia de grupos usa `choreograph`, e o painel de ação, `actionPanelMotion`.
7. **Rolagem** (`fundamentos/rolagem.mjs`):
   - revelação (`scrollRevealCss`) e barra de progresso (`scrollProgressCss`), as duas com `animation-timeline`;
   - profundidade em cinco camadas, com velocidades de 0,2 a 1,6 (`parallaxCss`);
   - scrub exponencial (`scrubStep`), com atraso de 0,5 a 1 s para conteúdo e de 1,5 a 2 s para fundo.
8. **Ícones** (`fundamentos/icones.mjs`):
   - traço pelo tamanho (`strokeForSize`), com 2,25 em 16 px e 2 em 24 px;
   - entrega pela contagem (`iconDelivery`);
   - sprite com `spriteGate` e `SVGO_SPRITE`;
   - rótulo por `iconLabel`;
   - família de arquivos de marca (`ARQUIVOS_ICONE_MARCA`) e maskable em 40% (`maskableSafe`);
   - emoji por canal (`emojiCheck`).
9. **Botão visual** (guia 36):
   - **Estados da marca** (`buttonStateTokens`): hover com 86% da marca misturada a preto no tema claro (a branco no escuro), pressionado em 74% (72% no escuro) e desabilitado em 40% da marca sobre a página. Use `color-mix`, nunca hex fixo.
   - **Rótulo legível** (`readableLabel`): branco ou quase-preto `#16202c`, como faz o `contrast-color()`, com reserva em `@supports`.
   - **Marca ajustada** (`brandForLabel`): quando a marca não destaca o rótulo, escureça em passos de 0,02.
   - **Forma** (`buttonRadius`): o raio segue o tom (2 px sério, 8 a 12 px neutro, 999 px amigável), com squircle de 28 px sob `@supports`. As alturas do Material 3 Expressive estão em `ESCALA_EXPRESSIVE`, e o L e o XL ficam só para a ação principal.
   - **Tokens** (`buttonTokensCss`): oito tokens de componente em `@layer tokens`.
   - **Movimento** (`MOVIMENTO_BOTAO`, `buttonMotionCheck`): pressão de 80 a 120 ms com `scale(.97)`, hover de 150 ms, menu de 160 a 200 ms e sucesso de 300 ms, com teto de 500 ms.
   - **Tendências 2026** (versão exuberante): vidro com fundo opaco de reserva, gradiente vivo com `@property` e brilho de IA em até 2 passadas de 1,6 s.

### Thumb e favicon

- Toda página aprimorada sai com thumb próprio (`thumbSvg`, `node src/cli.mjs thumb`): 1200 x 630 desenhado, 2400 x 1260 entregue em JPEG 88 até 600 KB, título em até três linhas, até três números e a marca; meta tags completas por `thumbTags`.
- Favicon completo e vetorial (`faviconPlan`): SVG com paths e variante escura, PNG de 16 e 32, apple-touch-icon de 180, manifesto com 192, 512 e maskable. SVG que embrulha PNG é lacuna. Guia 47.

### Executar

Use as categorias `tokens-tema`, `movimento` e `icones`: `node src/cli.mjs gerar <categoria> --brief ...`.

### Boa escrita

Os tokens de tom valem para o texto: um verbo por rótulo, uma exclamação por tela no máximo, sem travessão em série nem tríade de slogan. Cada estado (vazio, erro, carregando, sucesso) tem título e apoio no padrão "o que aconteceu + o que fazer", sem culpa (`microcopySet`).

### Tipo pelo uso

- `displayScale({ tipo: 'leitura', coluna })` para página que se lê: título de 48 a 96 px, seções até 48 px, nenhum título em mais de duas linhas. `tipo: 'heroi'` (120 a 168 px) só para uma linha de até três palavras.
- `fontPairing({ tom, ousadia, disponiveis })` escolhe display, texto e mono; o que o host já carrega vence. Só fonte de sistema é lacuna de severidade 3; Inter nunca sozinha.
- Parágrafo sempre justificado (`text-align: justify`) com `hyphens: auto` e `lang="pt-BR"` no html, 60 a 75 caracteres por linha, 14 a 21 px. Regra do dono (12/11/2026): toda página aprimorada justifica o texto corrido para leitura regular; os tamanhos vêm das referências (guia 43 de qualidade).

### Assinatura de vanguarda

- `signaturePlan({ perfil, ousadia, semente, presentes })` escolhe a assinatura do herói (cena WebGL fixa, Rive, vídeo, narrativa fixa, tema por rolagem ou tipografia brutal) e dois a quatro apoios (fonte variável em movimento, título revelado por linha, transição de página, snap, letreiro, cursor, máscaras, som, atalhos) entre as 18 técnicas medidas nas referências de vanguarda (Lusion, Unseen, basement.studio, Rive, Runway, Framer, Arc, Daylight, Dropbox Brand, Linear), cada uma com peso, cuidado e reserva. `node src/cli.mjs assinatura --perfil landing --ousadia 3 --semente 7`; `--tecnicas` lista o catálogo.
- O que a tela já tem fica e se aprofunda; o que entra respeita o perfil (nada de rolagem virtual, cursor ou abertura com progresso em painel, aplicativo ou leitura) e o orçamento de peso dos apoios.
- `node src/cli.mjs tela <url>` devolve o eixo `assinatura` e a lista `faltam`, ordenada pelo uso nas referências. Guia 44 traz as dez medições e as regras; a receita `assinatura-de-vanguarda.md` traz o código de cada técnica.

### Plataforma revisada em 19/11/2026

- Revelação pela rolagem é Baseline desde 27/10 (Firefox 159): `animation-timeline: view()` é a técnica padrão, com o estado final estático como reserva (`progressiveCss('scroll-driven')`).
- Recursos de um ou dois motores entram como melhoria progressiva, um por seção: `text-fit`, `corner-shape: squircle`, `random()`, `flex-wrap: balance`, `popover="hint"`, `anchor-visible` no singular.
- `platformOpportunities` lê o que a página servida já usa (`detectPlatform` faz o mesmo sobre um CSS do repositório), ordena o que falta pelo perfil e aponta a sintaxe a corrigir (`anchors-` no plural, `masonry` antigo, só `::-webkit-scrollbar`). Guia 38, seção de 19/11.

### Profundidade

`orientacoes/fundamentos/README.md`. Os principais são o 03 (tokens e CSS moderno), o 07 (movimento), o 44 (assinatura pelas referências de vanguarda) e o 05 (ícones). Receitas: `receitas/fundamentos/`, com Tailwind, ícones e CSS moderno.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`fundamentos/cor.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/cor.mjs) | Color math: hex parsing, luminance and contrast ratio, OKLCH <-> sRGB, gamut edge, OKLab distance. OKLCH (L 0..1, C >= 0, h in degrees) to linear sRGB, Björn Ottosson matrices. | `hexToRgb`, `rgbToHex`, `relativeLuminance`, `contrastRatio`, `inSrgbGamut`, `oklchToHex`, `maxChroma`, `oklchCss`, `hexToOklab`, `deltaEOK`, `parseCssColor` |
| [`fundamentos/paleta.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/paleta.mjs) | Palettes: tonal and vivid scales, harmonies, gradients and glow, categorical series, status and series hues, neighbor distance check and the gallery palette. Every color comes out as OKLCH CSS and hex. | `tonalScale`, `categoricalSeries`, `paletteToCss`, `vividColor`, `vividScale`, `ESQUEMAS`, `harmony`, `vividPalette`, `linearGradient`, `mulberry32`, `meshGradient`, `glow`, `vividPaletteToCss`, `paletteNeighbors`, `statusPalette`, `seriesHues`, `PALETA_GALERIA`, `mixHex`, `buttonStateTokens`, `readableLabel`, `brandForLabel` |
| [`fundamentos/superficies.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/superficies.mjs) | Section surfaces: a reading page gets its color from the background of each section, not only from accents (titles, chips, borders over a continuous white page leave the screen's color axis at 0.25 | `SUPERFICIES`, `RITMO_SUPERFICIES`, `sectionSurfaces`, `sectionSurfacesCss` |
| [`fundamentos/tipografia.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/tipografia.mjs) | Typography: one ratio table, one fluid clamp, the body scale and the dramatic display scale, with line height, tracking and weight that follow the size. | `RAZOES`, `fluidClamp`, `lineHeightFor`, `trackingFor`, `weightFor`, `fluidScale`, `displayScale`, `FONTES_DISPLAY`, `fontPairing`, `sizeContrast`, `displayScaleToCss` |
| [`fundamentos/tokens.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/tokens.mjs) | Tokens and CSS architecture: DTCG aliases, DESIGN.md to Tailwind 4 @theme, cascade winner, Baseline adoption policy and the cost of hand-written states. | `resolveDtcg`, `designTokensToTheme`, `cascadeWinner`, `baselinePolicy`, `derivedStatesCost`, `RAIO_POR_TOM`, `RAIO_POR_TAMANHO`, `buttonRadius`, `ESCALA_EXPRESSIVE`, `buttonTokensCss` |
| [`fundamentos/movimento.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/movimento.mjs) | Motion: durations by role, easing curves, springs and cubic-bezier sampled into CSS linear(), choreography and the single stagger used by interface, dashboards and video. | `CURVAS`, `durationMs`, `transition`, `springSamples`, `springEasing`, `MOLAS`, `ORCAMENTO_MS`, `durationFor`, `choreograph`, `cubicBezier`, `bezierToLinear`, `actionPanelMotion`, `PERFIS_ESCALONAMENTO`, `stagger`, `durationCheck`, `MOVIMENTO_BOTAO`, `buttonMotionCheck` |
| [`fundamentos/rolagem.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/rolagem.mjs) | Scroll: reveal and progress with scroll-driven animations, five-layer parallax, contact-sheet points and the exponential scrub used when motion follows the scroll. | `scrollRevealCss`, `scrollProgressCss`, `CAMADAS_PROFUNDIDADE`, `parallaxCss`, `PONTOS_CAPTURA_ROLAGEM`, `scrubStep`, `scrubSettleSeconds`, `ATRASOS_SCRUB`, `scrubDelay`, `scrubDelayForRole` |
| [`fundamentos/assinatura.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/assinatura.mjs) | Signature of motion by the vanguard references: the ten studios and product sites the owner holds as the bar for motion and depth (Lusion, Unseen, basement.studio, Rive, Runway, Framer, Arc, Daylight, | `PERFIS_ASSINATURA`, `TECNICAS`, `tecnicaPorId`, `OBJETIVOS_CRIATIVOS`, `techniquesOnScreen`, `techniqueUsage`, `eligibleTechniques`, `compareTechniques`, `signaturePlan`, `techniquesTable` |
| [`fundamentos/icones.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/icones.mjs) | Icons: stroke by size, delivery by count, sprite gate and SVGO settings, label matrix, brand icon files, maskable safe zone, emoji per channel and two-tone area. | `strokeForSize`, `iconDelivery`, `spriteGate`, `SVGO_SPRITE`, `symbolsKept`, `iconLabel`, `ARQUIVOS_ICONE_MARCA`, `maskableSafe`, `EMOJI_POR_CANAL`, `emojiCheck`, `twoToneCheck` |
| [`fundamentos/plataforma.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/plataforma.mjs) | Web platform 2026: catalog of 23 resources with per-engine support, Baseline seal, usage and fallback, plus generators that emit each feature behind @supports with a deterministic fallback. | `REVISAO_PLATAFORMA`, `RECURSOS_PLATAFORMA_2026`, `platformFeature`, `platformAdoption`, `progressiveCss`, `staggerCss`, `textFitHero`, `randomScatterCss`, `DETECCAO_PLATAFORMA`, `PLATAFORMA_RENOMEADOS`, `detectPlatform`, `platformOpportunities` |
| [`fundamentos/compartilhamento.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/fundamentos/compartilhamento.mjs) | Share thumbnail and favicon (owner's rule, 12/11/2026): every improved page ships its own share image in high definition and a complete, sharp favicon set. The thumbnail is drawn as SVG at 1200 x 630 and | `THUMB`, `quebrarLinhas`, `tituloQueCabe`, `thumbSvg`, `thumbTags`, `faviconPlan`, `scoreSharePreview` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`tokens-tema`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/tokens-tema/README.md) | Tokens de design e temas | bloco @theme do Tailwind 4 e tokens DTCG em JSON | css |
| [`movimento`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/movimento/README.md) | Movimento e microinterações | CSS de transição e animação, ou componente com motion | css, exuberancia |
| [`icones`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/icones/README.md) | Ícones, sprites e favicons | SVG otimizado por SVGO, sprite com ids prefixados ou pacote de favicon | svg |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Identidade: tokens, CSS moderno e DESIGN.md](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/03-identidade-tokens-css-moderno.md) | curso Frontends com Vibecoding, capítulo 7 (revisão de 26/10/2026), com os códigos práticos de CSS moderno e de React com Tailwind do mesmo curso. |
| complementar | [Tailwind do leadlovers2026: @theme, tokens, tema, plataforma e sites densos](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/32-tailwind-leadlovers.md) | guia Tailwind do leadlovers2026, brasilgeo.ai/leadlovers2026/design/tailwind/ (2026). |
| principal | [Movimento, assinatura e rolagem](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/07-movimento-assinatura-e-rolagem.md) | curso Frontends com Vibecoding, capítulos 12 e 14 (revisão de 26/10/2026). |
| principal | [Assinatura de movimento pelas referências de vanguarda](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/44-assinatura-pelas-referencias-de-vanguarda.md) | curso Frontends com Vibecoding, capítulos 12 e 14 (movimento e assinatura), com a medição no Chromium em 12/11/2026 dos dez sites da segunda lista do dono (Lusion, Unseen, basement.studio, Rive, Runway, Framer, Arc, Daylight, Dropbox Brand e Linear). |
| principal | [Ícones, ilustração e identidade visual](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/05-icones-e-ilustracao.md) | curso Frontends com Vibecoding, capítulo 9 (revisão de 26/10/2026). |
| complementar | [Ícones do leadlovers2026: coleções, grade, sprite, favicon, emoji e estados](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/34-icones-leadlovers.md) | guia Ícones do leadlovers2026, brasilgeo.ai/leadlovers2026/design/icones/ (2026). Orientação complementar a `orientacoes/fundamentos/05-icones-e-ilustracao.md`; código em `receitas/fundamentos/icones-leadlovers.md`. |
| complementar | [Botões do leadlovers2026: cor, tokens, forma, movimento e tendências](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/36-botoes-visual-e-movimento-leadlovers.md) | guia Botões do leadlovers2026, brasilgeo.ai/leadlovers2026/design/botoes/ (2026). |
| complementar | [Plataforma web 2026: CSS novo, imagem e 3D com reserva](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/38-plataforma-web-2026.md) | pesquisa do geo-orchestrator (Perplexity, 12/11/2026), com links para os anúncios oficiais. |
| principal | [Thumb e favicon em alta definição](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/fundamentos/47-thumb-e-favicon.md) | guia de ícones do leadlovers2026 e vistoria de 12/11/2026 da página frontend2027. |

## Receitas (7)

Índice em [`receitas/fundamentos/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/README.md):

- [`animacao-midia-moderna.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/animacao-midia-moderna.txt)
- [`assinatura-de-vanguarda.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/assinatura-de-vanguarda.md)
- [`botoes-visual-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/botoes-visual-leadlovers.md)
- [`css-moderno-tailwind.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/css-moderno-tailwind.txt)
- [`icones-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/icones-leadlovers.md)
- [`ilustracao-icones-identidade.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/ilustracao-icones-identidade.txt)
- [`tailwind-leadlovers.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/fundamentos/tailwind-leadlovers.md)
