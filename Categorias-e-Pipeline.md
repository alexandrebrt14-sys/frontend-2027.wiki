# Categorias e portões

As 16 categorias do pipeline, por domínio. Cada uma tem `categoria.json` (título, domínio, gatilhos, formato, extensão, critérios, ferramentas, kits, portões, tarefas) e três prompts. Como o pipeline roda está em [Gerar pelo pipeline](Fluxo-Gerar-pelo-Pipeline).

| Domínio | Categoria | Título | Formato | Portões | Gatilhos |
|---|---|---|---|---|---|
| [fundamentos](Dominio-Fundamentos) | [`tokens-tema`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/tokens-tema/README.md) | Tokens de design e temas | bloco @theme do Tailwind 4 e tokens DTCG em JSON | css | tokens, tema, paleta, tipografia, design.md, tailwind, fonte, escala tipografica... |
| [fundamentos](Dominio-Fundamentos) | [`movimento`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/movimento/README.md) | Movimento e microinterações | CSS de transição e animação, ou componente com motion | css, exuberancia | animacao, movimento, microinteracao, transicao, mola, motion, shimmer, skeleton... |
| [fundamentos](Dominio-Fundamentos) | [`icones`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/icones/README.md) | Ícones, sprites e favicons | SVG otimizado por SVGO, sprite com ids prefixados ou pacote de favicon | svg | icone, sprite, favicon, pictograma, emoji, biblioteca de icones |
| [layout](Dominio-Layout) | [`paginas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/paginas/README.md) | Páginas | Página Next.js 16 com Tailwind 4, Motion e GSAP, ou HTML único com CSS moderno | css, exuberancia, texto | pagina, landing, site, lancamento, artigo, captura, vitrine, home ... |
| [layout](Dominio-Layout) | [`componentes-ui`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/componentes-ui/README.md) | Componentes de interface | componente React 19 com Tailwind 4 e Base UI | css, exuberancia, texto | botao, cta, componente, formulario, modal, card de interface, design system, variante... |
| [dados](Dominio-Dados) | [`graficos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/graficos/README.md) | Gráficos e painéis de dados | option do ECharts 6 em JSON, ou SVG estático para peças sem interação | nenhum | grafico, barra, linha, dispersao, chart, histograma, rosca, pizza... |
| [dados](Dominio-Dados) | [`paineis-densos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/paineis-densos/README.md) | Painéis densos de dados | Página Next.js 16 ou HTML único com ECharts 6, grade bento de 12 colunas e KPIs animados | css, exuberancia, texto | painel, dashboard, kpi, indicadores, cockpit, metricas, dash, okr... |
| [diagramas](Dominio-Diagramas) | [`diagramas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/diagramas/README.md) | Diagramas de fluxo, arquitetura e processo | SVG inline compilado a partir de Mermaid, D2 ou Graphviz | svg | diagrama, arquitetura, c4, sequencia, mermaid, d2, er , estados |
| [diagramas](Dominio-Diagramas) | [`formatos-visuais`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/formatos-visuais/README.md) | Formatos visuais: quadros, infográficos e diagramas de negócio | SVG ou HTML com 2.400 px ou mais de largura, 16:9 quando for slide, em um dos 18 formatos da galeria | svg, exuberancia | infografico, roadmap, funil, matriz, canvas, linha do tempo, mapa mental, iceberg... |
| [diagramas](Dominio-Diagramas) | [`grafos-rede`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/grafos-rede/README.md) | Grafos, redes e fluxos vivos | Componente React com @xyflow/react, sigma com graphology ou @cosmos.gl/graph, conforme o número de nós | exuberancia | grafo, rede, nos, entidades, conhecimento, conexoes, network, cluster... |
| [imersivo](Dominio-Imersivo) | [`cenas-imersivas`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/cenas-imersivas/README.md) | Cenas imersivas 3D e WebGL | Componente React com @react-three/fiber, drei e, quando pedido, rapier e xr; ou cena Three.js pura em módulo ES | exuberancia | 3d, webgl, imersiv, realidade virtual, robo, fisica, orquestrador, simulacao... |
| [imersivo](Dominio-Imersivo) | [`sistemas-vivos`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/sistemas-vivos/README.md) | Sistemas vivos em escala | Página HTML única e offline gerada por `node src/cli.mjs sistema-vivo --espec <json> --html <arquivo>`, ou componente React com Canvas 2D, WebGL2 e, acima de 3.000 sprites com interação, PixiJS 8 | exuberancia | sistema funcionando, sistema vivo, sistemas vivos, demonstracao de plataforma, demo de plataforma, keynote, frota, agentes trabalhando... |
| [midia](Dominio-Midia) | [`video`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/video/README.md) | Vídeo | composição em código (Remotion ou HyperFrames) ou prompt de cena em cinco partes, com roteiro e storyboard de cenas | nenhum | video, reels, shorts, tiktok, storyboard, legenda, cortes, reel... |
| [midia](Dominio-Midia) | [`pecas-sociais`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/pecas-sociais/README.md) | Peças sociais | HTML ou SVG por peça (carrossel, card, capa, miniatura), exportável em PNG no tamanho do catálogo TAMANHOS | css, exuberancia, texto | carrossel, card, capa, miniatura, post, thumb, post , posts... |
| [midia](Dominio-Midia) | [`apresentacoes`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/apresentacoes/README.md) | Apresentações e slides | deck em HTML com um slide por section, exportável para PDF | css, texto | apresentacao, deck, palestra, slide, pitch, convencao |
| [midia](Dominio-Midia) | [`ilustracao-imagem`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/categorias/ilustracao-imagem/README.md) | Ilustrações e imagens geradas | prompt de imagem estruturado e SVG vetorial quando a peça for simples | nenhum | imagem, foto, fotografia, arte gerada, ilustra, mascote, personagem, aquarela... |

## Portões

Os portões rodam sobre o artefato gerado e devolvem sugestões; "forte" só diz se uma rodada de reforço acrescentaria potência. Nenhum portão bloqueia a entrega.

| Portão | Função | Mede |
|---|---|---|
| `svg` | `auditSvg` | viewBox, fill e letra efetiva |
| `css` | `auditCss` | cor solta e classe dinâmica |
| `exuberancia` | `auditExuberance` | pontuação de potência e cara de IA |
| `texto` | `auditCopy` sobre o texto visível | escrita do texto visível: frase longa, enchimento, vícios de máquina |

## Fronteiras

Quando duas categorias servem ao mesmo pedido, a regra em [Taxonomia](Taxonomia#fronteiras-entre-categorias-vizinhas) decide.
