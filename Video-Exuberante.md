# Vídeo exuberante

Esta parte vem do curso [Vídeo com IA: Claude Code, Codex e ElevenLabs](https://alexandrecaramaschi.com/educacao/video-com-ia-claude-code-codex-elevenlabs), de 28 capítulos. Dele saiu só o que molda a imagem. Voz, licença, direitos, rótulo de IA, custo e chaves ficaram de fora.

| Arquivo | Conteúdo |
|---|---|
| `orientacoes/20-direcao-visual-de-video-storyboard-e-cena.md` | Roteiro como plano visual, amostra de 20 s, gerador por tipo de cena, storyboard, miniatura, cena em cinco partes, identidade entre cenas |
| `orientacoes/21-montagem-legenda-formatos-e-revisao-visual.md` | Ritmo e corte, vertical, legenda acesa, revisão quadro a quadro, especificações por plataforma, ffmpeg |
| `orientacoes/22-video-programatico-remotion-e-hyperframes.md` | Remotion, HyperFrames, receitas de produção, tokens de marca no vídeo |
| `receitas/video/codigos-video.md` | 20 blocos de código do curso |
| `src/algoritmos/video.mjs` | Algoritmos de vídeo |
| `skills/video-exuberante/SKILL.md` | Skill de agente |
| `categorias/video-motion/` | Categoria do pipeline, reescrita com o método do curso |

```bash
node src/cli.mjs video --formato 9:16 --duracao 30
```

O comando devolve a área segura, o estilo da legenda, a escala do Remotion, o storyboard, o comando de exportação e a amostragem de revisão.

## Ordem de produção

1. **Roteiro de uma página:** cada cena traz a informação visual necessária.
2. **Amostra de 20 s:** cerca de 300 caracteres de fala, com o trecho mais difícil. É vista em 9:16 no celular e em 16:9 em tela cheia.
3. **Storyboard e miniatura** aprovados antes de pagar por movimento.
4. **Cena em cinco partes**, gerada pelo modelo certo para cada tipo de plano.
5. **Montagem:** ritmo, vertical, legenda e exportação.
6. **Revisão quadro a quadro.**

## Storyboard e miniatura

- **Seis painéis** para 60 s: abertura, contexto, ação, detalhe, resultado e chamada.
- **Continuidade:** cada painel herda luz, roupa, objeto e direção do olhar do anterior. O último deixa o terço direito vazio para o título.
- **Folha de referência:** o personagem em 3 ângulos, 1024 x 1024, entra como primeira imagem de toda cena.
- **Miniatura:** 1536 x 864, com duas referências (a folha e a paleta da marca). O título entra na montagem, nunca na geração.
- **Dimensões:** sempre múltiplas de 16 (`snapTo16`). Um pedido de 1920 x 1080 falha.

## Cena em cinco partes

| Parte | O que diz |
|---|---|
| SHOT | plano, lente, posição do assunto e proporção |
| CAMERA | movimento e duração |
| LIGHT | fonte de luz e temperatura em Kelvin |
| ACTION | uma única ação por clipe |
| AUDIO | som da cena, quando o modelo gera som |

O bloco fixo de identidade tem cenário, paleta, lente, luz e personagem. Tem até 80 palavras e é igual em todas as cenas. O prompt inteiro tem até 1.800 caracteres, e os negativos vão numa linha `Avoid:`.

Para manter a continuidade:

- o último quadro de um clipe vira o primeiro do seguinte;
- se só um clipe destoa, regenere só ele;
- se dois ou mais erram igual, corrija o bloco fixo.

`buildScenePrompt` monta o pedido e avisa o que falta.

## Montagem

| Regra | Valor |
|---|---|
| Ritmo | um plano novo a cada 3 a 5 s, nenhum acima de 8 s |
| Corte por pausa | acima de 0,6 s, ou de 1,0 s no vertical |
| Área segura | 10%: 108 px nas laterais e 192 px em cima e embaixo, no 9:16 |
| Legenda acesa | 72 px, peso 800, base a 320 px do fundo, laterais de 80 px, palavra ativa em `#FFD400` sobre branco, páginas de 800 ms |
| SRT | blocos de até 42 caracteres, no máximo 2 linhas |
| Vertical | janela com a altura vezes 9/16, rosto seguido com suavização de 0,85 e 0,15 |
| Exportação | H.264, yuv420p, 30 fps, crf 20, AAC 192k, `+faststart` |

## Revisão quadro a quadro

- **Amostragem:** um quadro a cada 2 s, em 960 px, até 40 quadros. Acima de 80 s, amostra por troca de cena, com limiar de 0,3.
- **Rubrica de seis defeitos:**
  - gravidade alta: legenda cortada, texto ilegível e tela preta;
  - gravidade média: assunto cortado e grafia errada;
  - gravidade baixa: marca fora da paleta.
- **Revisão humana:** quando a confiança fica abaixo de 0,85, o quadro vai para uma pessoa.

## Vídeo programático

- **Remotion:**
  - `durationInFrames` é segundos vezes fps;
  - a escala segue a largura: título de 110, subtítulo de 44 e itens de 48 vezes `largura/1080`;
  - a entrada é escalonada a partir do quadro 30, a cada 10 quadros, com até 5 itens;
  - a mesma composição gera 16:9 e 9:16.
- **HyperFrames:**
  - a cena é uma página web, com `data-composition-id`, `data-width`, `data-height`, `data-duration` e `data-fps` na raiz;
  - a timeline GSAP fica pausada em `window.__timelines`;
  - o ciclo é lint, `check --snapshots`, prévia, aprovação, rascunho e entrega;
  - para lote, usa `rows.json`.

## Lente exuberante

- **Imagem:** paleta saturada no bloco fixo, contraluz e profundidade de campo.
- **Texto:** tipografia display nos cartões e gradiente inferior forte sob o texto.
- **Movimento:** motion blur do motor nas entradas.
- **Plano-herói:** feito com o melhor modelo. O resto usa o modelo mais barato que passa na revisão.
