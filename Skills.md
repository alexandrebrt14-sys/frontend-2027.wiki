# Skills

As skills ficam em `skills/<nome>/SKILL.md`, no formato do Claude Code (nome e descrição no cabeçalho, corpo abaixo de 500 linhas). O agente carrega cada skill pela descrição quando o pedido combina com ela.

## Instalar

```bash
npm run skills                                       # copia para ~/.claude/skills
node scripts/instalar-skills.mjs --destino .claude/skills   # instala só num projeto
```

O Codex e outros agentes leem os mesmos arquivos Markdown: aponte o agente para a pasta `skills/` ou cole o corpo da skill no contexto.

## As dez

| Skill | Quando entra | O que faz |
|---|---|---|
| `frontend-exuberante` | Pedido de tela "potente", "impressionante", "premium", ou tela genérica | Fluxo em nove passos, de briefing a crítica com print |
| `painel-denso` | Dashboard, KPIs, métricas, gráficos em grade, tabela pesada | Decide gráfico, técnica, tabela e layout por algoritmo e aplica o acabamento exuberante |
| `cenas-da-maquina` | 3D, WebGL, cena, grafo, simulação, visualização de agentes | Ficha de dez campos, motor pelo tamanho, orçamento de quadro, tiers base e vitrine |
| `direcao-de-arte` | Tela genérica, "template", "feita por IA", identidade nova | Plano de tokens antes do código, DESIGN.md em oito seções, sete dimensões da cara de IA |
| `formatos-visuais` | Infográfico, quadro, whiteboard, roadmap, matriz, funil, fluxograma, canvas, linha do tempo, planilha visual | Escolhe um dos 18 formatos pela intenção, monta o prompt em seis blocos e aplica as regras de composição da galeria |
| `video-exuberante` | Vídeo, Reels, Shorts, TikTok, storyboard, miniatura, cena gerada, legenda animada | Storyboard de 6 painéis, cena em cinco partes com bloco fixo, ritmo, vertical, legenda acesa, revisão quadro a quadro, Remotion e HyperFrames |
| `iteracao-visual-dirigida` | Melhorar o visual em rodadas, direção de arte, comparar versões, fotografia, coleção, parallax, cena 3D, portfólio | Referências com papel, uma variável por rodada, rubrica comparável, prova de recorte, matriz de coleção, cinco camadas de profundidade |
| `pacote-de-pecas` | Carrossel, card, capa, miniatura, slides, infográfico, cortes, legendas, série com a mesma cara | Peça principal e derivadas, teto do deck, fatias do infográfico, tamanhos por canal, legenda por velocidade de leitura, matiz de série |
| `guias-leadlovers` | Menu, abas, paginação, paleta de comandos, página densa, fluxograma, C4, editor de fluxo, gráfico, paleta de séries, Tailwind, tokens, React, ícone, sprite, favicon | Navegação pelo volume, SVG legível, tetos de diagrama, paleta validada em OKLab, agregação por extremos, estados do dado |
| `stack-moderna-2027` | "Qual stack", projeto novo, modernizar, biblioteca faltando | Comandos por camada, base por tipo de página, regras de carregamento sob demanda |

O fluxo da `frontend-exuberante`, em nove passos:

1. briefing em contêiner;
2. stack;
3. cor no limite do gamut;
4. tipografia display;
5. layout com ritmo;
6. profundidade;
7. movimento com assinatura;
8. auditoria que só sugere;
9. crítica com print.

## Relação com outras skills da máquina

As skills deste repositório convivem com:

- `frontend-robusto-moderno`;
- `design-leadlovers`;
- `icones-leadlovers`;
- `impeccable`.

Quando o pedido for exuberante, estas aqui têm prioridade de direção visual. As outras continuam valendo para ícones, diagramas e o método de cada guia.
