# Comandos

Saída de `node src/cli.mjs` em 21/12/2026. Todo comando aceita `--json` onde faz sentido.

```text
frontend-2027: exuberância e profundidade tecnológica em visual, layout e design.

Entrada normal: um link
  diagnosticar <url> [--paginas 5] [--larguras 390,1440] [--json]  abre a página ou portal no Chromium, segue os links e
                                         diagnostica onze áreas (cor, tipografia, consistência, layout, fluxos,
                                         conversão, dados, movimento, profundidade, CSS moderno, desempenho),
                                         com a confiança da medida por área e o ganho de cada lacuna
  ruido <diag-1.json> <diag-2.json> [...] [--json]
                                         ruído da nota: amplitude por área entre diagnósticos repetidos do
                                         mesmo site sem mudança; abaixo do limiar, variação é parada
  mapa <pasta> [--json]                  mapa factual do código: stack, scripts, rotas, componentes, tokens,
                                         fontes, design system, git, lacunas e próximos passos (só leitura)
  vistoriar <inicial.json> <final.json> [--evidencias arquivo.json] [--saida pasta] [--repo pasta]
                                         compara a entrega com a linha de base e sugere cinco waves dinâmicas;
                                         evidências contêm entrega, provasVisuais, historico, ciclo e concluidas
  evoluir <url> [--repo pasta] [--agente claude|codex] [--build cmd] [--previa cmd] [--publicar cmd]
          [--revisao url] [--producao-por-wave] [--referencias url,url] [--revisor codex] [--juiz-visual claude|codex] [--git cmd]
          [--modelo-juiz nome] [--modelo-revisor nome]
          [--ousadia 1..3] [--semente n] [--objetivo <objetivo criativo>] [--orcamento-kb n]
          [--modo auto|limpeza|evolucao] [--pedido "<demanda>"] [--executar]
          [--modelo nome] [--teto-usd n] [--ate-wave n] [--no-lugar] [--preparar cmd] [--worktrees pasta]
          [--servir cmd --url-local url] [--capturas-da-base n]
          [--permitir "<ferramentas>"] [--segredos VAR1,VAR2] [--manter VAR1,VAR2]
                                         mapa do repo + diagnóstico + plano fixo de 5 waves + rodada final;
                                         com --executar roda o agente no repo, builda (dois reparos, depois
                                         reverte), publica a prévia por wave e a produção uma vez no fim,
                                         espera a sentinela e mede de novo. --revisor só quando o dono pedir.
                                         --modo e --pedido também valem em diagnosticar; limpeza compara
                                         clareza e preservação de funções, sem impor mais ornamentos.
                                         sem --previa nem --revisao, cada wave é medida no build local
                                         servido em 127.0.0.1 (dist, out, build, _site, public ou a raiz
                                         com index.html); --servir com --url-local troca isso pelo seu
                                         comando. --capturas-da-base (3) mede o ruído do próprio site.
                                         com --executar a corrida roda numa worktree própria do repositório
                                         alvo (--no-lugar desliga; --preparar instala dependências nela), grava
                                         uma pasta por corrida com eventos.jsonl (tokens, custo e tempo por
                                         etapa) e pausa com ponto de retomada quando o agente falha duas vezes.
                                         agente, build e git rodam sem variável com cara de credencial
                                         (--segredos acrescenta nomes, --manter deixa); --permitir chega ao claude como
                                         --allowedTools. Saída: 0 concluída, 2 pausada, 1 erro ou corrida em
                                         que nenhuma wave foi executada.
  evoluir --continuar <PROXIMO-CICLO.json> --repo <pasta>   roda as cinco waves do ciclo seguinte; a URL vem do arquivo
                                         (--manter-melhor desfaz a wave medida que regredir além do ruído)
  evoluir --retomar <pasta da corrida>   continua uma corrida pausada ou interrompida, da wave em que parou
  evoluir --limpar --repo <pasta> [--sim] [--com-branches] [--descartar-trabalho] [--incluir-desconhecidas]
                                         lista as worktrees e branches de corridas antigas; só remove com --sim
  aprender [--base saida/base] [--propor] [--json]
                                         funções que rendem ganho por perfil e a que custo, nas corridas
                                         registradas; --propor grava a proposta de guia, skill ou limiar
                                         com a evidência e o comando do PR (quem abre é o dono)
  calibrar <pares.json>                  concordância da nota e do juiz visual com as escolhas do dono
                                         (desligado por padrão: --juiz-visual liga o juiz no evoluir)
  calibrar --exploratorio <exploratorio.json> --juiz claude|codex [--pares 21] [--modelo-juiz sonnet]
          [--teto-usd 3] [--semente 7] [--json]
                                         primeira leitura do juiz, em chamadas pagas: quantas vezes prefere
                                         a imagem aprovada à recusada
  pares <pasta da corrida> [--saida saida/pares]
                                         pares de antes e depois de uma corrida, para o dono marcar

Entrada para agentes:
  waves "<pedido>" [--wave n] [--janela <tokens>] [--repo pasta] [--modo auto|limpeza|evolucao] [--json]
                                         lê intenção, escopo e stack do pedido e divide o trabalho em
                                         waves por etapa do frontend, cada uma com o que carregar
  plano "<pedido>" [--json]              domínios, categoria, skills, decisões em ordem, guias e comandos
  avaliar-roteador [--json]              acerto de categoria, cobertura e excesso de domínios em três conjuntos
                                         (avaliacoes/): ajuste (os gatilhos nasceram dele), desenvolvimento
                                         (lido para corrigir o roteador; não mede generalização) e teste
                                         (nunca usado para ajustar; é o número que vale)
  avaliar-skills <url> --repo <pasta> --arquivos a,b [--repeticoes 3] [--teto-usd n] [--build cmd]
          [--agente claude|codex] [--modelo nome] [--semente 7] [--ousadia 1..3] [--json]
                                         roda a wave 1 com e sem os arquivos de leitura, em corridas pagas,
                                         e compara veredito, custo, tokens e tempo (mediana e dispersão)
  taxonomia                              os 9 domínios com pergunta, skill e categorias
  dominio <id>                           decisões, módulos, guias e receitas de um domínio

direcao (briefing, arte, iteração, escrita):
  auditar-texto <arquivo> [--genero heroi|botao|kpi|...]   texto de tela: frase longa, enchimento, vícios de máquina
  headlines --promessa <texto> [--prova <texto>] [--leitor <texto>]
  radar [--dominio <id>] [--ousadia 1..3] [--json]   radar datado de tendências: o que está em alta, o que satura e a troca

fundamentos:
  vibrante --matiz <graus> [--esquema neon|triade|...] [--fundo escuro|claro] [--vars]
  paleta --matiz <graus> [--croma 0.16] [--series 6] [--css nome]
  display [--hero 168] [--razao aurea|oitava|sexta-menor] [--vars]
  tipografia [--base 16,18] [--razao terca-menor,terca-maior]
  mola [--tipo suave|firme|elastica|explosiva|pesada]
  thumb --titulo <texto> [--subtitulo <texto>] [--rotulo <texto>] [--marca <texto>] [--numeros "93:decisões,356:funções"] [--saida thumb.jpg] [--url <url pública>]
                                         thumb de compartilhamento 1200 x 630 em 2x (JPEG 88) e as meta tags; sem Playwright, grava o SVG
  favicon [--base /]                     links do conjunto completo de favicons e os arquivos que ele pede
  assinatura [--perfil landing|vitrine|portal|painel|aplicativo|leitura] [--ousadia 1..3] [--semente n] [--tecnicas]
             [--objetivo demonstrar|narrar|explorar|investigar|operar] [--orcamento-kb n]
             [--presentes id,id] [--stack nome,nome] [--peso-cena-kb n] [--json]
                                         técnica principal, apoios e versão leve com prova da interação. --tecnicas lista o catálogo

layout:
  painel <itens.json> [--largura 1440]   bento de 12 colunas, CSS e densidade

imersivo (sistemas vivos):
  fluxo-agentico [--espec <arquivo.json>] [--html <arquivo.html>] [--roteiro] [--json]
                                         compõe entregas entre agentes em circuito, órbita ou cronologia.
                                         --cena auto|circuito|orbita|cronologia e --semente n dirigem a cena.
                                         --roteiro mostra os momentos da execução e --roteiro --json exporta a direção.
                                         Usa o exemplo do boletim de vendas quando a especificação é omitida.
  sistema-vivo "<pedido>" [--agentes n] [--json]   plano de demonstração com muitos elementos ao mesmo tempo:
                                         padrões de keynote, camada de desenho por contagem (medida em
                                         02/12/2026), simulação contínua da frota, laços, atos e UML
  sistema-vivo ["<pedido>"] --html <arquivo.html> [--espec <arquivo.json>]
                                         página única e offline com a cena viva (robôs, pacotes, fluxo em
                                         WebGL2, órbita de integrações, UML de sequência e de estados,
                                         KPIs e roadmap); logos "si:<slug>" usam o pacote simple-icons
                                         quando instalado ou apontado em SIMPLE_ICONS_MODULE
  sistema-vivo --modulo <arquivo.mjs> [--espec <arquivo.json>]
                                         módulo ES para apps (React e outros): marcacao(), CSS escopado em
                                         .sistema-vivo e montarSistemaVivo(raiz, { espec, pixi, three }) com
                                         destruir(); gera também as tipagens .d.mts

dados e diagramas:
  dashboard <contexto.json> [--json]   diagnóstico de métricas, estratégia e visuais acionáveis por decisão
                                      (metadados até 256 KiB; sem consulta a banco ou perfilamento de linhas)
  --contexto-dados <contexto.json>    também em waves, diagnosticar e evoluir; personaliza as cinco waves
  decidir --pergunta <texto> | --pontos <n> | --linhas <n> | --nos <n>
  formato --intencao <texto> | --id <formato> [--contexto <texto>]

midia:
  video [--formato 9:16|16:9|1:1|4:5] [--duracao 60]

codigo:
  stack [--camadas base,movimento,...]
  tsconfig <vite-react|next|node|biblioteca|monorepo|script>
  ts-erro <TSxxxx>
  defasagem [--repo pasta] [--json]     distância do package.json ao catálogo de 19/11/2026: lote de patches e
                                         minors, uma major por PR com a nota, majors jovens em observação

qualidade (só sugere, nunca bloqueia):
  exuberancia <arquivo>
  auditar-css <arquivo>
  auditar-svg <arquivo>
  duas-leituras <arquivo.html|url> [--antes <arquivo.html|url>] [--json]
                                         a tela para gente e o arquivo para agentes: seções, títulos, peso,
                                         primeira tela e o par .md e .json; com --antes, compara as versões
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
