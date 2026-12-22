# Direção

**O que esta peça precisa provocar, para quem, e qual ousadia a torna própria da marca?**

Domínio `direcao`. Abre todo plano. Skill: [`direcao-de-arte`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/direcao-de-arte/SKILL.md). 12 decisões, 6 módulos, 7 guias, 7 receitas.

Gatilhos que acionam o domínio: briefing, direcao de arte, identidade, marca , referencia, rodada, iterar, comparar versoes, fotografia, colecao, cara de ia, generico, template, design.md, redesenho, logotipo, logo, texto de tela, headline, titulo, rotulo, legenda, microcopy, estado vazio, mensagem de erro, copy, redator, escrever, texto, radar, tendencias, em alta, saturado, marcas.

## Decisões em ordem

1. Montar o briefing em sete partes (a sexta é a ousadia) com 3 a 5 referências de fora do algoritmo — `buildBriefingPrompt`
2. Dar a cada referência a dimensão que ela empresta e o que permanece próprio — `referenceRoles`
3. Fixar a direção de arte em três decisões e testar em quatro situações — `DECISOES_DIRECAO`
4. Iterar mudando uma variável por rodada, com hipótese e lista do que fica preservado — `iterationRound`
5. Comparar versões pela rubrica de cinco critérios definida antes da preferência — `compareVersions`
6. Escolher 2 a 3 tendências visuais de 2026 para o briefing, pela ousadia pedida — `trendMenu`
7. Consultar o radar datado de 19/11/2026: adotar o que está em alta pelo frescor e trocar o que está saturando — `trendRadar` — `node src/cli.mjs radar --dominio <d> --ousadia <1..3>`
8. Montar o pedido ao redator com leitor, promessa, conclusão na frente, provas e esqueleto do gênero — `writingBrief`
9. Gerar de 5 a 8 variantes de headline por fórmula e escolher pela promessa com prova — `headlineVariants`
10. Escrever botão com verbo e objeto em 2 a 4 palavras — `ctaLabel`
11. Escrever vazio, erro, carregando e sucesso como "o que aconteceu + o que fazer", sem culpa — `microcopySet`
12. Auditar o texto da tela: frase longa, enchimento, antítese, número sem comparação e vícios de máquina (só sugere) — `auditCopy` — `node src/cli.mjs auditar-texto <arquivo>`

## Como a skill conduz

> **Comece pelo gosto do dono.** Leia `estilo-aprovado.md`, nesta pasta, e abra as imagens de `referencias/`. É o que o Alexandre aprovou e recusou em 16/12/2026: elegância de consultoria, um acento laranja queimado, uma ideia por imagem, pouca coisa na tela e movimento contínuo e fluido. Nas peças dele, o guia vale acima do resto desta skill.

Domínio `direcao`, sempre o primeiro do plano. Módulos: `src/algoritmos/direcao/briefing.mjs`, `iteracao.mjs`, `arte.mjs` e `radar.mjs`.

### Sequência

1. **Briefing** (`buildBriefingPrompt`, `validateBriefing`). O briefing tem sete partes:
   - objetivo, começando por um verbo de ação;
   - público;
   - tokens;
   - layout;
   - estados (vazio, carregando, erro e sucesso);
   - ousadia;
   - dados realistas.

   Junte 3 a 5 referências de fora do algoritmo, os eixos fixos da marca e a frase de assinatura. As vinte referências medidas do repositório (`REFERENCIAS`: dez de produto para a composição, dez de vanguarda para o movimento) são o ponto de partida, cada uma com o que empresta. Os padrões genéricos de `PADROES_PROIBIDOS` entram proibidos pelo nome.
2. **Papel das referências** (`referenceRoles`). Cada referência empresta uma dimensão (margens, luz, escala do título) e diz o que permanece próprio. Quando duas disputam a mesma dimensão, o conflito se resolve por dimensão.
3. **Direção de arte** (`DECISOES_DIRECAO`, `SITUACOES_TESTE`). São três decisões: atmosfera e materialidade, sequência de conteúdo e papel da interação. A direção é testada em abertura, texto longo, agenda e confirmação, e não só na capa.
4. **Imagem**, quando houver:
   - pedido fotográfico em cinco elementos (`ELEMENTOS_FOTO`): sujeito, ambiente, luz, material e enquadramento, com o assunto de um lado e área calma do outro;
   - edição em quatro passos (`PASSOS_EDICAO`);
   - coleção com quatro constantes e quatro variáveis (`COLECAO`, `collectionCheck`).

   O recorte fica em `midia` (`cropProof`).
5. **Rodadas** (`iterationRound`):
   - uma variável por rodada, com hipótese em três partes (observação, efeito e mudança) e lista do que fica preservado;
   - a nota de continuidade (`NOTA_CONTINUIDADE`) registra o estado entre sessões.
6. **Radar datado** (`trendRadar`, `node src/cli.mjs radar --dominio <id> --ousadia <1..3>`). Leve ao briefing no máximo duas direções em alta, com a data, a técnica, o custo e a reserva; o que está saturando sai pelo nome, com a troca indicada. Direção com custo alto entra sob demanda. Com mais de 120 dias desde 19/11/2026, o radar avisa que a pesquisa precisa ser refeita. Guia 52.
7. **Comparação** (`compareVersions`): rubrica de clareza, escolha, coerência, conclusão e adaptação, definida antes da preferência. A revisão usa três larguras (`reviewWidths`) e a amostra de tipografia e cor (`FUNCOES_TIPO_COR`, `AMOSTRA_TIPOGRAFIA`).

### Cara de IA em sete dimensões

| Dimensão | Sinal genérico | Troca |
|---|---|---|
| Cor | azul-violeta de fábrica, creme com terracota | matiz da marca no limite do gamut |
| Tipografia | Inter sozinha, títulos de 36 px | display com personalidade, 120 a 168 px |
| Espaçamento | o mesmo padding em tudo | ritmo de blocos apertados e respiros enormes |
| Layout | herói centralizado com três cartões | bento assimétrico, sangria, sobreposição |
| Componentes | um raio e uma sombra em tudo | um regime de forma e profundidade em camadas |
| Decoração | eyebrow, ponto médio, seta no botão | brilho, malha e grão |
| Conteúdo | "Eleve", "Desbloqueie" | número concreto, verbo de ação, assinatura |

A medição fica no domínio `qualidade`: `auditExuberance` lê o código e `aiLookFromRender` lê a tela renderizada (Inter sozinha, gradiente azul-violeta, herói centralizado com selo, título em gradiente, trio de cartões com ícone, emoji como ícone, eyebrow em série, texto genérico), situando a página nas faixas medidas em 1.590 landing pages. Cada sinal sai com a troca, e as trocas apontam para o radar. Guia 54 de qualidade.

### DESIGN.md

As oito seções vêm nesta ordem: Visão geral, Cores, Tipografia, Layout, Elevação e profundidade, Formas, Componentes, Faça e não faça. O agente lê o DESIGN.md antes de desenhar, e `designTokensToTheme` (domínio `fundamentos`) o converte em `@theme`.

### Conversão

Toda peça de conversão escolhe o nível de consciência do leitor (cinco, de Schwartz) antes do texto e o gatilho por tela com dado real; a receita `receitas/layout/landing-page-exuberante.md` traz o prompt completo.

### Boa escrita

O briefing nomeia a promessa, a conclusão que abre o texto e a lista de provas; peça o texto ao redator com `writingBrief` ou `promptForWriter`, nunca com "bonito e moderno". Adjetivo vazio (incrível, poderoso, robusto) é o equivalente textual do visual genérico: troque pelo fato. Guia 41.

### Profundidade

`orientacoes/direcao/README.md` (o principal é o 01). Receitas: `receitas/direcao/`, com os casos de Stripe e Apple e os prompts de frontend e de contêiner.

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`direcao/briefing.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/direcao/briefing.mjs) | Briefing: seven parts (the sixth is the bold move), brand repertoire with a role per reference, banned generic patterns and the request built in container order. | `PARTES_BRIEFING`, `REPERTORIO`, `ESTADOS_OBRIGATORIOS`, `PADROES_PROIBIDOS`, `ORDEM_CONTEINER`, `validateBriefing`, `buildBriefingPrompt`, `referenceRoles` |
| [`direcao/iteracao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/direcao/iteracao.mjs) | Directed iteration: one-variable rounds, continuity note, type and color roles, flow steps, comparable rubric between versions and review widths. | `iterationRound`, `NOTA_CONTINUIDADE`, `ROTULOS_ITEM`, `FUNCOES_TIPO_COR`, `AMOSTRA_TIPOGRAFIA`, `ETAPAS_FLUXO`, `RUBRICA_INTERFACE`, `compareVersions`, `reviewWidths` |
| [`direcao/arte.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/direcao/arte.mjs) | Art direction: direction sheet and its test situations, photo brief, image edit steps and the collection matrix with its coherence check. | `DECISOES_DIRECAO`, `SITUACOES_TESTE`, `ELEMENTOS_FOTO`, `PASSOS_EDICAO`, `COLECAO`, `collectionCheck` |
| [`direcao/tendencias.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/direcao/tendencias.mjs) | Visual trends 2026: twelve directions with real examples and technique, and a menu that suggests two or three compatible ones for a briefing, by domain and boldness. | `TENDENCIAS_2026`, `trendMenu` |
| [`direcao/escrita.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/direcao/escrita.mjs) | Screen writing: briefs, audits and variants distilled from the course "Escrever Bem com IA". Pure functions, no dependencies. Everything only suggests; nothing cuts or blocks. | `LIMITE_FRASE`, `PRINCIPIOS_ESCRITA`, `GENEROS`, `ENCHIMENTO`, `LOCUCOES`, `VICIOS_DE_MAQUINA`, `auditCopy`, `RUBRICA_ESCRITA`, `PEDIR_AO_LLM`, `writingBrief`, `promptForWriter`, `FORMULAS_HEADLINE`, `headlineVariants`, `REGRA_BOTAO`, `ctaLabel`, `microcopySet`, `PASSADAS`, `revisionPasses` |
| [`direcao/radar.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/direcao/radar.mjs) | Dated trend radar (research of 19/11/2026, pesquisa/2026-11-radar/). Each direction carries its phase, the date it showed up, the source, the GPU cost and the fallback, so the agent adopts what is rising, | `RADAR_REVISAO`, `RADAR_MEIA_VIDA_DIAS`, `RADAR_2026_11`, `trendFreshness`, `trendRadar` |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Briefing e direção do agente: do pedido de tela ao critério de aceite](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/direcao/01-briefing-e-direcao.md) | curso Frontends com Vibecoding, capítulos 1 a 4 (revisão de 26/10/2026). |
| complementar | [Direção de arte, fotografia, edição, coleção, entrega editável e documentos](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/direcao/24-astra-direcao-de-arte-imagem-e-colecao.md) | curso Astra Profundo, capítulos 11 a 16 (2026). |
| complementar | [Composição, tipografia, cor e interface pela tarefa do visitante](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/direcao/23-astra-composicao-tipografia-e-interface.md) | curso Astra Profundo, capítulos 1 e 3 a 10 (2026). |
| complementar | [Ambiente, skills, direção de arte e escolha de modelo para frontend](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/direcao/13-ambiente-skills-e-direcao-de-arte.md) | curso Frontends com Vibecoding, capítulos 26 a 30 (revisão de 26/10/2026). |
| complementar | [Tendências visuais 2026: doze direções para o briefing](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/direcao/39-tendencias-visuais-2026.md) | pesquisa do geo-orchestrator (Perplexity, 12/11/2026), com links para os anúncios oficiais. |
| complementar | [Escrever bem na tela: texto de herói, botão, KPI, legenda, vazio, erro e prompt ao redator](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/direcao/41-escrever-bem-na-tela.md) | curso Frontends com Vibecoding e curso Escrever Bem com IA (alexandrecaramaschi.com/educacao/escrever-bem-com-ia, 2026). |
| complementar | [Radar de tendências do fim de 2026](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/direcao/52-radar-de-tendencias-fim-de-2026.md) | pesquisa documental de 19/11/2026, registrada em `pesquisa/2026-11-radar/` (relatório e `fontes.json`). |

## Receitas (7)

Índice em [`receitas/direcao/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/README.md):

- [`benchmark-sites-alto-padrao.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/benchmark-sites-alto-padrao.txt)
- [`escrita-de-tela.md`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/escrita-de-tela.md)
- [`plugins-design-visual-claude.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/plugins-design-visual-claude.txt)
- [`prompt-conteiner-cena.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/prompt-conteiner-cena.txt)
- [`prompt-de-frontend.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/prompt-de-frontend.txt)
- [`use-case-apple.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/use-case-apple.txt)
- [`use-case-stripe.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/direcao/use-case-stripe.txt)
