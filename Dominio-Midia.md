# Mídia: vídeo, imagem e peças

**Em que tamanho, ritmo e série a peça de mídia sai, e o que se deriva dela?**

Domínio `midia`. Entra no plano quando o pedido o aciona. Skill: [`video-e-pecas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/video-e-pecas/SKILL.md). 7 decisões, 4 módulos, 8 guias, 5 receitas.

Gatilhos que acionam o domínio: video, reels, shorts, tiktok, youtube, legenda, storyboard, miniatura, thumbnail, carrossel, card, capa, apresentacao, deck, imagem, podcast, cortes, pdf, foto, gerada, ilustra, mascote, personagem, aquarela, thumb, post , posts, story, stories, feed , instagram, linkedin, reel, roteiro, webinar, trilha, episodio, redes sociais, palestra, pitch, slide, filme, filminho, segundos, mp4, clipe, vinheta, desenh, arte , projetar, projetor, telao, powerpoint, status, banner, flyer, panfleto, divulgar, pro lado, a lapis, pintura, seminario, gravei, filmagem, narracao, figurinha, convite, desenho, ilustrar.

## Decisões em ordem

1. Pegar o tamanho e a área segura do catálogo único — `safeArea` — `node src/cli.mjs video --formato 9:16`
2. Aprovar storyboard de 6 painéis e pedir cada cena em cinco partes com bloco de identidade — `buildVideoScenePrompt`
3. Dar ritmo: plano novo a cada 3 a 5 s, cortes nas pausas, melhores clipes por nota — `pacingCheck`
4. Reenquadrar para o vertical pelo assunto — `reframeStrategy`
5. Gerar e conferir a legenda — `captionCheck`
6. Derivar as peças da principal (carrossel, cards, deck) — `derivationTree`
7. Exportar e revisar quadro a quadro — `ffmpegExport`

## Como a skill conduz

> **Gosto do dono primeiro.** Antes de desenhar, leia `estilo-aprovado.md`, da skill `direcao-de-arte` (instalado em `~/.claude/skills/direcao-de-arte/estilo-aprovado.md`). Ele guarda o que o Alexandre aprovou e recusou, com imagens de referência: elegância de consultoria, um acento laranja queimado, uma ideia por imagem, pouca coisa na tela e movimento contínuo e fluido. Onde esta skill e o guia divergirem nas peças dele, vale o guia.

Domínio `midia`. Módulos em `src/algoritmos/midia/`: `tamanhos`, `video`, `legenda` e `pecas`.

### Sequência

1. **Tamanho** (`TAMANHOS`, `PROPORCOES`, `safeArea`; `node src/cli.mjs video --formato 9:16`):
   - o catálogo `TAMANHOS` é único (og 1200 x 630, miniatura 1280 x 720, capa de podcast 3000 x 3000, carrossel 1080 x 1080 ou 1080 x 1350);
   - os tamanhos de geração de imagem são múltiplos de 16, com o sufixo `-geracao` (`snapTo16`);
   - a área segura é de 10%.
2. **Direção do vídeo:**
   - amostra de 20 s (`sampleScript`);
   - storyboard de 6 painéis (`storyboard`), com o terço direito vazio no último;
   - cena em cinco partes (`buildVideoScenePrompt`: SHOT, CAMERA, LIGHT, ACTION e AUDIO), com bloco de identidade de até 80 palavras (`BLOCO_IDENTIDADE_VIDEO`) e uma ação por clipe;
   - o modelo de topo fica só no plano-herói.
3. **Ritmo:**
   - plano novo a cada 3 a 5 s, nenhum acima de 8 s (`pacingCheck`);
   - cortes nas pausas acima de 0,6 s, ou de 1,0 s no vertical (`pauseCuts`);
   - clipes escolhidos pela nota de gancho, valor e autonomia (`scoreClips`).
4. **Vertical** (`reframeStrategy`, `verticalWindow`, `smoothFaceTrack`, `blurredBackgroundFilter`):
   - pessoa: o enquadramento segue o rosto;
   - tela ou slide: fundo desfocado;
   - objeto em movimento: refeito já em 9:16.
5. **Legenda** (`midia/legenda.mjs`):
   - palavra acesa (`LEGENDA_ACESA`): 72 px, peso 800, `#FFD400` sobre branco, páginas de 800 ms;
   - leitura (`captionCheck`): 42 caracteres, 2 linhas, de 1 a 5 s e até 20 caracteres por segundo;
   - `LEGENDA_ASS` usa unidades ASS, não px.
6. **Peças derivadas** (`midia/pecas.mjs`):
   - formato principal pelo hábito do público (`mainFormat`) e árvore de derivação (`derivationTree`);
   - carrossel de 5 a 10 páginas com margem de 96 px (`carouselPlan`), e infográfico fatiado em faixas sem texto (`sliceInfographic`);
   - fonte mínima de 28 px em peça de 1080 (`minFontForFeed`);
   - deck de até 10 slides com títulos afirmativos (`checkDeck`), revisado pelos vereditos de `VEREDITOS_SLIDE`;
   - texto do post com três variantes (`VARIANTES_TEXTO_POST`).
7. **Exportação e revisão:**
   - exportação (`ffmpegExport`): H.264, yuv420p, 30 fps e crf 20;
   - revisão (`frameSampling`, `contactSheetFilter`): um quadro a cada 2 s, em 960 px;
   - defeitos (`DEFEITOS_QUADRO_VIDEO`, `triageFrame`): seis tipos, e confiança abaixo de 0,85 vai para uma pessoa;
   - texto na tela (`screenTextVerdict`).

Vídeo programático: o Remotion usa `remotionScale`, `durationInFrames` e `staggerFrames`; no HyperFrames, a cena é uma página web com timeline GSAP pausada.

### Executar

- `video`: vídeo e cortes.
- `pecas-sociais`: carrossel, card, capa e miniatura.
- `apresentacoes`: deck.
- `ilustracao-imagem`: imagem isolada.

### Boa escrita

Legenda e roteiro abrem com o resultado nos 3 primeiros segundos (3 a 12 palavras por quadro), com um número em destaque. Post e e-mail: conclusão na frente, prova com base, fecho com ação e volta ao gancho.

### Profundidade

`orientacoes/midia/README.md`. Os principais são o 20 e o 21 (vídeo) e o 27 (carrossel e cards). Receitas: `receitas/midia/`, com os códigos de vídeo, de peças e de imagens.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`midia/tamanhos.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/midia/tamanhos.mjs) | Sizes and images: proportions, the single size catalog, safe area, multiples of 16, crop proof, responsive widths and derivative pruning. | `safeArea`, `snapTo16`, `cropProof`, `IMAGENS_PAGINA`, `keepDerivatives`, `PROPORCOES`, `TAMANHOS` |
| [`midia/video.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/midia/video.mjs) | Video: storyboard, five-part scene with identity block, pacing and pause cuts, vertical reframing, Remotion scale, export, frame sampling, contact sheet, clip score, on-screen text and defect rubric. | `PAINEIS_STORYBOARD`, `storyboard`, `sampleScript`, `PARTES_CENA_VIDEO`, `BLOCO_IDENTIDADE_VIDEO`, `buildVideoScenePrompt`, `remotionScale`, `durationInFrames`, `staggerFrames`, `pauseCuts`, `pacingCheck`, `verticalWindow`, `smoothFaceTrack`, `reframeStrategy`, `EXPORTACAO`, `ffmpegExport`, `frameSampling`, `DEFEITOS_QUADRO_VIDEO`, `triageFrame`, `frameTokens`, `FOLHA_QUADROS`, `contactSheetFilter`, `blurredBackgroundFilter`, `scoreClips`, `screenTextVerdict` |
| [`midia/legenda.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/midia/legenda.mjs) | Captions: lit-word style in px, pages of 800 ms, SRT blocks, reading-speed check and the ASS style for burned captions (ASS units, not px). | `LEGENDA_ACESA`, `captionPages`, `srtBlocks`, `toSrt`, `captionCheck`, `LEGENDA_ASS` |
| [`midia/pecas.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/midia/pecas.mjs) | Derived pieces: main format and derivation tree, infographic limits, feed font floor, carousel and infographic slicing, deck limits and slide verdicts, post copy variants. | `mainFormat`, `derivationTree`, `VARIANTES_TEXTO_POST`, `PARTES_TEXTO_POST`, `LIMITES_INFOGRAFICO`, `checkInfographic`, `minFontForFeed`, `CARROSSEL`, `carouselPlan`, `sliceInfographic`, `LIMITES_DECK`, `checkDeck`, `VEREDITOS_SLIDE`, `DERIVADOS_POR_ORIGINAL`, `REVISAO_TRES_PASSADAS` |

## Categorias do pipeline

| Categoria | Título | Formato | Portões |
|---|---|---|---|
| [`video`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/video/README.md) | Vídeo | composição em código (Remotion ou HyperFrames) ou prompt de cena em cinco partes, com roteiro e storyboard de cenas | nenhum |
| [`pecas-sociais`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/pecas-sociais/README.md) | Peças sociais | HTML ou SVG por peça (carrossel, card, capa, miniatura), exportável em PNG no tamanho do catálogo TAMANHOS | css, exuberancia, texto |
| [`apresentacoes`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/apresentacoes/README.md) | Apresentações e slides | deck em HTML com um slide por section, exportável para PDF | css, texto |
| [`ilustracao-imagem`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/ilustracao-imagem/README.md) | Ilustrações e imagens geradas | prompt de imagem estruturado e SVG vetorial quando a peça for simples | nenhum |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Direção visual de vídeo: storyboard, miniatura e cena em cinco partes](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/20-direcao-visual-de-video-storyboard-e-cena.md) | curso Vídeo com IA: Claude Code, Codex e ElevenLabs, capítulos 01, 03, 06, 10 e 11 (revisão de outubro de 2026), com leitura de termos visuais dos capítulos 05 e 27. |
| principal | [Montagem, legenda, formatos e revisão visual de vídeo](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/21-montagem-legenda-formatos-e-revisao-visual.md) | curso Vídeo com IA: Claude Code, Codex e ElevenLabs, capítulos 12 a 14, 17 e 20 (24/10/2026). |
| complementar | [Vídeo programático com Remotion e HyperFrames](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/22-video-programatico-remotion-e-hyperframes.md) | curso Vídeo com IA: Claude Code, Codex e ElevenLabs, capítulos 21 a 23 (24/10/2026), com apoio visual dos capítulos 19, 20, 26 e 28. |
| principal | [NotebookLM: infográfico, mapa mental, itens de texto, derivados de vídeo, carrossel e cards](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/27-notebooklm-infografico-mapa-mental-carrossel-e-cards.md) | curso NotebookLM: criar conteúdo, capítulos 15, 16, 26 e 27 (2026). |
| complementar | [NotebookLM: estilos, pedido visual, slides e vídeo](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/26-notebooklm-estilos-slides-e-video.md) | curso NotebookLM: criar conteúdo, capítulos 10, 11, 13 e 14 (2026). |
| complementar | [NotebookLM: peça principal, derivados e distribuição visual](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/28-notebooklm-peca-principal-derivados-e-distribuicao.md) | curso NotebookLM: criar conteúdo, capítulos 8, 9, 22, 23 e 31 (2026). |
| complementar | [Mídia e direção visual](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/08-midia-e-direcao-visual.md) | curso Frontends com Vibecoding, capítulos 13 e 20 (revisão de 26/10/2026), com os códigos de imagens-formato-peso, use-case-stripe, use-case-apple e benchmark-sites-alto-padrao. |
| complementar | [App instalável, apresentações e PDF](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/midia/14-app-instalavel-apresentacoes-e-pdf.md) | curso Frontends com Vibecoding, capítulos 31 e 32 (revisão de 26/10/2026). |

## Receitas (5)

Índice em [`receitas/midia/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/midia/README.md):

- [`apresentacoes-decks-web.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/midia/apresentacoes-decks-web.txt)
- [`encomenda-imagens-e-video-gerados.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/midia/encomenda-imagens-e-video-gerados.txt)
- [`imagens-formato-peso.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/midia/imagens-formato-peso.txt)
- [`pecas-codigos.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/midia/pecas-codigos.md)
- [`video-codigos.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/midia/video-codigos.md)
