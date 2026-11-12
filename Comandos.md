# Comandos

Saída de `node src/cli.mjs` em 12/11/2026. Todo comando aceita `--json` onde faz sentido.

```text
frontend-2027: exuberância e profundidade tecnológica em visual, layout e design.

Entrada normal: um link
  diagnosticar <url> [--paginas 5] [--json]  abre a página ou portal no Chromium, segue os links e
                                         diagnostica dez áreas (cor, tipografia, layout, fluxos, dados,
                                         movimento, profundidade, CSS moderno, desempenho, consistência)
  evoluir <url> [--repo pasta] [--agente claude|codex] [--build cmd] [--publicar cmd] [--executar]
                                         diagnóstico + plano fixo de 5 waves incrementais + rodada final;
                                         com --executar roda o agente no repo, builda, publica e revisa

Entrada para agentes:
  waves "<pedido>" [--wave n] [--janela 24000] [--repo pasta] [--json]
                                         lê intenção, escopo e stack do pedido e divide o trabalho em
                                         waves por etapa do frontend, cada uma com o que carregar
  plano "<pedido>" [--json]              domínios, categoria, skills, decisões em ordem, guias e comandos
  taxonomia                              os 9 domínios com pergunta, skill e categorias
  dominio <id>                           decisões, módulos, guias e receitas de um domínio

direcao (briefing, arte, iteração, escrita):
  auditar-texto <arquivo> [--genero heroi|botao|kpi|...]   texto de tela: frase longa, enchimento, vícios de máquina
  headlines --promessa <texto> [--prova <texto>] [--leitor <texto>]

fundamentos:
  vibrante --matiz <graus> [--esquema neon|triade|...] [--fundo escuro|claro] [--vars]
  paleta --matiz <graus> [--croma 0.16] [--series 6] [--css nome]
  display [--hero 168] [--razao aurea|oitava|sexta-menor] [--vars]
  tipografia [--base 16,18] [--razao terca-menor,terca-maior]
  mola [--tipo suave|firme|elastica|explosiva|pesada]

layout:
  painel <itens.json> [--largura 1440]   bento de 12 colunas, CSS e densidade

dados e diagramas:
  decidir --pergunta <texto> | --pontos <n> | --linhas <n> | --nos <n>
  formato --intencao <texto> | --id <formato> [--contexto <texto>]

midia:
  video [--formato 9:16|16:9|1:1|4:5] [--duracao 60]

codigo:
  stack [--camadas base,movimento,...]
  tsconfig <vite-react|next|node|biblioteca|monorepo|script>
  ts-erro <TSxxxx>

qualidade (só sugere, nunca bloqueia):
  exuberancia <arquivo>
  auditar-css <arquivo>
  auditar-svg <arquivo>
  tela <arquivo.html|url> [--larguras 390,1440]   captura no Chromium e mede o que foi pintado
                                         (Playwright opcional; PLAYWRIGHT_MODULE aponta outra pasta)

pipeline:
  categorias
  gerar <categoria> --brief <texto|arquivo> [--simular] [--teto 1.00] [--saida pasta]

Esquemas de cor: complementar, complementar-dividido, triade, tetrade, analoga, analoga-ampla, neon
```

## Por fluxo

| Fluxo | Comandos |
|---|---|
| [Evoluir por link](Fluxo-Evoluir-por-Link) | `diagnosticar`, `evoluir`, `tela` |
| [Waves por pedido](Fluxo-Waves-por-Pedido) | `waves`, `plano`, `taxonomia`, `dominio` |
| [Gerar pelo pipeline](Fluxo-Gerar-pelo-Pipeline) | `categorias`, `gerar` |
| Decisões de domínio | `vibrante`, `paleta`, `display`, `tipografia`, `mola`, `painel`, `decidir`, `formato`, `video`, `stack`, `tsconfig`, `ts-erro`, `headlines` |
| Qualidade (só sugere) | `exuberancia`, `auditar-css`, `auditar-svg`, `auditar-texto`, `tela` (com rolagem até o fim e seis estados interativos) |

Scripts npm: `npm test`, `npm run indices` (regenera TAXONOMIA.md e os índices de guias e receitas), `npm run skills` (instala as skills).
