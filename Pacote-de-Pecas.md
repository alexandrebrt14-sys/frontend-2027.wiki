# Pacote de peças

Esta parte vem do curso [NotebookLM: criar conteúdo](https://alexandrecaramaschi.com/educacao/notebooklm-criar-conteudo), de 31 capítulos. Três especialistas leram em paralelo o que é slide e vídeo, o que é peça gráfica e o que é pacote e distribuição.

| Arquivo | Conteúdo |
|---|---|
| `orientacoes/26-notebooklm-estilos-slides-e-video.md` | Pedido que dirige cada formato, roteiro revisado, vídeo conferido quadro a quadro, deck corrigido slide a slide |
| `orientacoes/27-notebooklm-infografico-mapa-mental-carrossel-e-cards.md` | Infográfico e mapa mental sem erro de microtexto, relatório, quiz e cartões, legendas, cortes, miniaturas, carrossel e cards |
| `orientacoes/28-notebooklm-peca-principal-derivados-e-distribuicao.md` | Peça principal e derivadas, mensagem, composição por canal, série de oito cursos, pacote final |
| `receitas/notebooklm/codigos-pecas.md` | Códigos de legenda, legenda queimada, audiograma, vertical, clipe, folha de quadros e carrossel |
| `src/algoritmos/pecas-derivadas.mjs` | Algoritmos |
| `skills/pacote-de-pecas/SKILL.md` | Skill de agente |

## Slides e vídeo

| Função | Regra |
|---|---|
| `checkDeck` | Até 10 slides, título afirmativo de até 8 palavras, até 3 tópicos de até 12 palavras. Dois ou mais títulos de rótulo pedem troca |
| `VEREDITOS_SLIDE` | Aprovado, aprovado com ressalva, idioma errado, dado inventado, marcador vazado e microtexto deformado, cada um com seu destino |
| `screenTextVerdict` | Por quadro: teto de palavras e lista fechada de termos em inglês, com vetos nomeados. Número sem trecho na fonte recebe "sem fonte" |

## Peças gráficas

| Função | Regra |
|---|---|
| `checkInfographic` | Até 5 blocos, rótulos de até 12 palavras, título de até 7 palavras e um terço da área como respiro |
| `minFontForFeed` | 28 px numa peça de 1080 px, porque no feed ela aparece com cerca de 430 px e o texto precisa de 11 px |
| `carouselPlan` | Páginas de 1080 x 1080, de 5 a 10, com margem de 96 px e rodapé livre de 160 px |
| `sliceInfographic` | Corta só em faixas sem texto, com fatias de 600 a 1080 px |
| `TAMANHOS_PECA` e `TAMANHOS_CANAL` | Card social 1200 x 630, capa de podcast 3000 x 3000, capa do YouTube 1280 x 720, carrossel em retrato 1080 x 1350, vertical 1080 x 1920, newsletter com 600 a 640 px de largura |
| `captionCheck` | Até 42 caracteres por linha, 2 linhas, de 1 a 5 s na tela e até 20 caracteres por segundo |
| `LEGENDA_QUEIMADA` | Fontsize 16 e MarginV 24 no 16:9; Fontsize 14 e MarginV 80 no vertical |
| `scoreClips` | Janelas de 60 a 90 s fora dos primeiros 20 s. Nota de 0,4 para gancho, 0,4 para valor e 0,2 para autonomia; ficam as 3 melhores |
| `contactSheetFilter` e `blurredBackgroundFilter` | Folha de quadros 4x3 com quadros de 320 px. O vertical leva o vídeo inteiro sobre uma cópia desfocada |
| `IMAGENS_PAGINA` e `keepDerivatives` | Imagens nas larguras 480, 960 e 1600, em WebP 82 ou AVIF 60. Derivado maior que o original é descartado |

## Pacote e distribuição

| Função | Regra |
|---|---|
| `mainFormat` | Quem ouve recebe áudio, quem vê recebe vídeo explicativo e quem lê recebe relatório com cartões |
| `derivationTree` | Pelo menos 2 derivados, cada um com origem, transformação e revisor |
| `VARIANTES_LEGENDA` e `PARTES_LEGENDA` | Três variantes (direta, pergunta e bastidor), cada uma com gancho, contexto, chamada e link |
| `seriesHues` | Mesma grade e mesma tipografia em toda a série; o matiz gira 45 graus por peça, em OKLCH |
