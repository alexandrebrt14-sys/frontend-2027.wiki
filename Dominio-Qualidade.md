# Qualidade

**A peça ficou potente, sem cara de IA, e o código está limpo? (só sugere, nunca bloqueia)**

Domínio `qualidade`. Fecha todo plano. Skill: [`frontend-exuberante`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/skills/frontend-exuberante/SKILL.md). 6 decisões, 4 módulos, 1 guias, 3 receitas.

Gatilhos que acionam o domínio: auditar, revisar, qualidade, desempenho, lcp, publicar.

## Decisões em ordem

1. Medir potência e cara de IA, mirando 80 ou mais — `auditExuberance` — `node src/cli.mjs exuberancia <arquivo>`
2. Limpar cor solta e classe dinâmica — `auditCss`
3. Varrer CSS e HTML dos botões: hex cru no hover, disabled no envio, animação de layout, vidro sem reserva — `auditButtonCss`
4. Conferir SVG: viewBox, fill e letra efetiva — `auditSvg`
5. Medir a tela renderizada em 390 e 1440 px: cor viva, escala, profundidade, movimento e quadros por segundo — `auditRenderedExuberance` — `node src/cli.mjs tela <arquivo.html>`
6. Diagnosticar um site pelo link em dez áreas e montar o plano de cinco waves incrementais mais a rodada final — `node src/cli.mjs evoluir <url>`

## Como a skill conduz

Missão: exuberância e profundidade tecnológica em visual, layout e design. Acessibilidade, privacidade e burocracia ficam fora. Nada bloqueia a entrega; os portões só sugerem. Na dúvida entre conter e ousar, ouse.

### Entrada por link

Pedido com URL de página ou portal: `node src/cli.mjs evoluir <url> --repo <código>` diagnostica onze áreas no Chromium (nota 0 a 100, perfil, stack, gaps com função), monta o plano fixo de 5 waves incrementais (fundação visual; estrutura, fluxos e conversão; dados e conteúdo; movimento e profundidade; código e desempenho) com prompt pronto por wave, e com `--executar` roda o agente, builda, publica e diagnostica de novo a cada wave, fechando com a wave 6 dos gaps que sobraram. `diagnosticar <url>` faz só o diagnóstico.

### Protocolo (pedido sem link)

1. **Waves.** Rode `node src/cli.mjs waves "<pedido>"` (`--repo <projeto alvo>` para ler a stack que já existe). O algoritmo lê intenção (criar, refazer, ajustar, auditar), escopo (componente, peça, página, produto), arquivos citados, stack e pressa, e devolve as waves na ordem do frontend: direção, sistema visual, estrutura, dados, diagramas, cena, mídia, código e auditoria. Pedido focado ("ajustar os botões") vira poucas waves com só as decisões e guias do assunto; pedido amplo vira uma wave por etapa, cada uma dentro da janela de contexto.
   - Execute uma wave por vez (`--wave <n>` mostra só ela), grave a entrega e um resumo de passagem de até 10 linhas, e só então abra a seguinte.
   - A wave seguinte recebe o resumo e a entrega; os guias da anterior saem do contexto.
2. **Skills.** Carregue só a skill do domínio da wave da vez. Cada domínio tem uma skill só, e elas não se sobrepõem.

   | Domínio | Skill |
   |---|---|
   | direcao | direcao-de-arte |
   | fundamentos | sistema-visual |
   | layout | layout-e-navegacao |
   | dados | dados-e-paineis |
   | diagramas | diagramas-e-formatos |
   | imersivo | cenas-da-maquina |
   | midia | video-e-pecas |
   | codigo | stack-moderna-2027 |
   | qualidade | esta skill |
3. **Decisões.** Resolva as decisões da wave na ordem, chamando a função indicada (importe de `src/algoritmos/index.mjs`) ou o comando de linha. Cada resultado alimenta a decisão seguinte: a paleta entra nos tokens, a escala no herói, o tamanho na peça.
4. **Profundidade sob demanda.** Abra um guia de `orientacoes/<dominio>/` só quando a decisão pedir número ou receita que a skill não traz. Abra as receitas de `receitas/<dominio>/` só para copiar código pronto.
5. **Geração.** Use `node src/cli.mjs gerar <categoria> --brief briefing.md --simular` para ver modelos e custo, e depois sem `--simular`. Ou implemente direto no projeto com a stack de `stacks/exuberante.json`.
6. **Qualidade.** Feche com `node src/cli.mjs exuberancia <artefato>`, mirando 80 ou mais e nenhum sinal de cara de IA. Para HTML, rode também `node src/cli.mjs tela <artefato.html>`, que captura 390 e 1440 px no Chromium e mede cor viva, escala, profundidade, movimento e quadros por segundo do que foi pintado. Use `auditar-css` e `auditar-svg` quando houver CSS ou SVG, e `auditButtonCss` e `auditButtonMarkup` quando houver botões. Aplique as sugestões; nada bloqueia.
7. **Crítica com print.** Capture 390 e 1440 px, compare com o briefing, acrescente uma ousadia e retire um enfeite.

### Escolha da categoria quando o plano hesitar

As fronteiras ficam em `TAXONOMIA.md`. As mais comuns:

- **Gráfico isolado ou tela com muitos números:** `graficos` para o primeiro, `paineis-densos` para o segundo.
- **Diagrama técnico ou peça de comunicação:** `diagramas` para o que vira código (arquitetura, C4, sequência), `formatos-visuais` para o que é feito para ser visto (infográfico, roadmap, funil).
- **Página ou componente:** `paginas` para a página inteira, `componentes-ui` para a peça reutilizável.
- **Peça social ou deck:** `pecas-sociais` para carrossel, card e capa, `apresentacoes` para slides.

### Proibido por padrão

- **Cor:** azul-violeta de fábrica (`#3b82f6`, `from-indigo-500 to-purple-500`), creme com terracota e quase-preto com verde-ácido.
- **Tipografia:** Inter sozinha.
- **Componentes e layout:** cartões com o mesmo raio e a mesma sombra, e herói centralizado com três cartões.
- **Decoração:** eyebrow em caixa alta espaçada, ponto médio decorativo e seta no fim do botão.
- **Texto:** "Eleve", "Desbloqueie", "Transforme".

### Mapa

`TAXONOMIA.md` (gerado de `taxonomia.json`) liga cada domínio às suas decisões, módulos, categorias, skill, guias e receitas.

### Conversão

Herói com H1 por `displayScale` e CTA na cor de maior contraste de `vividPalette`; o mesmo destino repetido em até três CTAs e barra fixa no celular; mídia do herói como maior conteúdo até 2,5 s. Página com oferta passa por `conversionAudit` e `geoReadiness` (guia 42 de layout).

### Boa escrita

O texto da tela é parte do design: título com a promessa em até 12 palavras, apoio com número amarrado a base, período e comparação, botão com verbo e objeto. Antes de devolver, passe o texto por `auditCopy` (`node src/cli.mjs auditar-texto <arquivo>`).

## Módulos

| Módulo | O que faz | Funções |
|---|---|---|
| [`qualidade/exuberancia.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/qualidade/exuberancia.mjs) | Exuberance audit: power score in seven axes and the AI look in seven dimensions. Advisory, never blocks. | `auditExuberance` |
| [`qualidade/css.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/qualidade/css.mjs) | CSS and code hygiene (advisory): loose colors outside the theme, dynamic Tailwind classes and emoji in visible text. | `looseColors`, `dynamicClasses`, `auditCss`, `auditButtonCss` |
| [`qualidade/svg.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/qualidade/svg.mjs) | SVG gate (advisory): viewBox, explicit fill on every <text> and effective font size at the screen width. | `auditSvg` |
| [`qualidade/tela.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/qualidade/tela.mjs) | Rendered-screen audit: scores what the browser actually painted (computed colors, type scale, depth, running animations, canvas and WebGL, numbers on screen, frame rate) instead of the source | `chromaOf`, `auditRenderedExuberance`, `scoreStates`, `mergeStatesIntoMetrics`, `combineAudits` |

## Guias

| Papel | Guia | Fonte |
|---|---|---|
| principal | [Desempenho, publicação e cara de IA](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/orientacoes/qualidade/12-desempenho-publicacao-e-cara-de-ia.md) | curso Frontends com Vibecoding, capítulos 23, 24 e 25 (revisão de 26/10/2026). |

## Receitas (3)

Índice em [`receitas/qualidade/`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/qualidade/README.md):

- [`acessibilidade-contraste-performance.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/qualidade/acessibilidade-contraste-performance.txt)
- [`do-prototipo-ao-deploy.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/qualidade/do-prototipo-ao-deploy.txt)
- [`ondas-melhoria-agentes.txt`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/receitas/qualidade/ondas-melhoria-agentes.txt)
