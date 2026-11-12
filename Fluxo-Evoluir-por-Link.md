# Evoluir um site pelo link

A entrada normal do repositório. Recebe a URL de uma página ou portal, lê o contexto e o estado atual, monta o diagnóstico completo e o plano de 5 waves, e executa o aprimoramento publicando e revisando a cada wave.

```bash
node src/cli.mjs diagnosticar https://seusite.com                       # só o diagnóstico
node src/cli.mjs evoluir https://seusite.com --repo ../codigo            # diagnóstico + plano com 6 prompts
node src/cli.mjs evoluir https://seusite.com --repo ../codigo \
  --agente codex --build "npm run build" --publicar "npm run deploy" --executar
```

Código: [`src/adaptadores/site.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/adaptadores/site.mjs) (captura), [`src/evolucao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/evolucao.mjs) (diagnóstico e plano), [`src/execucao.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/execucao.mjs) (execução).

## 1. Diagnóstico

O Chromium abre a URL, segue os links da navegação (até 5 páginas, `--paginas`), captura 390 e 1440 px e mede: cores pintadas por área, tamanhos de fonte, sombras, vidro e 3D, animações em curso, canvas e WebGL, números visíveis, rolagem horizontal, quadros por segundo, stack (Next, React, Tailwind, ECharts, GSAP, Three...), estrutura (navegação, botões, formulários, tabelas, imagens), CSS moderno em uso, maior conteúdo (LCP), deslocamento (CLS) e bytes.

Onze áreas recebem nota de 0 a 100, cada uma ligada a um domínio e a uma wave:

| Área | Domínio | Wave | Mede |
|---|---|---|---|
| Identidade e cor | fundamentos | 1 | cor viva por área, oklch e color-mix |
| Tipografia e escala | fundamentos | 1 | tamanho do título principal, razão da escala, fonte de marca |
| Consistência entre páginas | direcao | 1 | desvio de escala e de potência entre as páginas |
| Layout e grade | layout | 2 | container queries, subgrid, :has(), rolagem horizontal no celular |
| Navegação e fluxos | layout | 2 | destinos na navegação, cabeçalho fixo, View Transitions, botões |
| Conversão e comunicação | layout | 2 | anatomia da landing, CTAs, prova, formulário, velocidade (`conversionAudit`) |
| Dados, gráficos e painéis | dados | 3 | números por tela, gráficos, tabelas longas, ECharts ou D3 |
| Animações e movimento | fundamentos | 4 | animações em curso, rolagem animada, GSAP, keyframes |
| Profundidade e imersão | imersivo | 4 | sombras, vidro, 3D, canvas e WebGL |
| CSS e plataforma modernos | codigo | 5 | doze recursos de CSS de 2024 a 2026 |
| Desempenho percebido | qualidade | 5 | LCP, CLS, JavaScript, imagens modernas, quadros por segundo |

O perfil do site (painel, aplicativo, portal ou landing) sai dos sinais de tabela, formulário, seções e botões. Os gaps vêm do mais grave (!!!) ao mais leve (!), cada um com a recomendação e a função que o resolve.

### Rolagem até o fim e estados interativos

Antes de medir, o Chromium rola a página uma tela por vez até o fim (`scrollToEnd`: 300 ms por passo, teto de 4 s) e volta ao topo, para que imagens carregadas sob demanda e animações guiadas pela rolagem entrem na conta. Depois mede seis estados além do repouso (`captureStates`, teto de 6 s por página): ponteiro sobre o primeiro botão primário e sobre o primeiro cartão, menu aberto em 390 px, foco no primeiro campo, tema escuro e modal quando há gatilho óbvio. `scoreStates` compara cada estado com o repouso (cor viva que apareceu, escala, sombra e 3D, transição em curso) e `mergeStatesIntoMetrics` leva o resultado aos eixos de movimento e profundidade. Na fumaça real, a nota renderizada de uma tela subiu de 36 para 50 só por medir o hover. Opções `rolar: false` e `estados: false` mantêm a captura antiga.

## 2. Plano fixo de 5 waves

| Wave | Etapa | Domínios | Áreas |
|---|---|---|---|
| 1 | Fundação visual: direção, cor e tipografia | direcao, fundamentos | identidade, tipografia, consistência |
| 2 | Estrutura, navegação, fluxos e conversão | layout, direcao | layout, fluxos, conversão |
| 3 | Dados, gráficos e conteúdo visual | pelo perfil: dados; dados e layout; dados e diagramas; dados e mídia | dados |
| 4 | Movimento e profundidade | fundamentos, imersivo | movimento, profundidade |
| 5 | Código moderno, desempenho e acabamento | codigo, qualidade | CSS moderno, desempenho |

Cada wave vira um prompt pronto para Codex ou Claude Code: o estado de partida ou o resumo da wave anterior, os gaps da área do mais grave ao mais leve, as decisões em ordem (as pedidas pelos gaps primeiro), a leitura que cabe em 28 mil tokens, a entrega, as metas por área (80 ou mais) e a instrução de gravar `RESUMO-WAVE-n.md` e fazer commit.

## 3. Execução

Com `--executar`, para cada wave: o agente roda no repositório (`claude -p` ou `codex exec`, prompt pela entrada padrão), o build roda (se quebrar, o agente recebe o erro e corrige uma vez), o comando de publicação roda, o diagnóstico roda de novo na URL (`--revisao` para uma URL de pré-visualização) e a comparação antes/depois por área fica em `saida/evolucao/<host>/`.

## 4. Rodada final

Depois da wave 5, um novo diagnóstico gera a wave 6 só com as áreas abaixo de 80 e os gaps de severidade 2 ou mais. Sem gaps, a wave 6 vira polimento: uma ousadia a mais e um enfeite a menos em cada página.

## Exemplo real

Em brasilgeo.ai/leadlovers2026/design (12/11/2026): nota 64, perfil painel, 2 páginas. Gaps: título de 48 px (!!!), cores fora de oklch, só fontes de sistema, 23 destinos na navegação, tabela de 201 linhas, sem canvas nem WebGL, seis recursos de CSS ausentes, 13% das imagens em WebP ou AVIF. Cinco waves de 10 a 27 mil tokens de leitura cada.
