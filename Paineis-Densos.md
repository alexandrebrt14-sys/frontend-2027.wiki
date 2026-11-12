# Painéis densos

Muita informação por tela, legível pela ordem e pela escala, com acabamento de produto caro. A base está no capítulo 17 do curso (guia do painel grande em nove passos) e no capítulo 18 (tabelas pesadas). O guia completo fica em `orientacoes/09-graficos-e-paineis-densos.md`, e o código em `receitas/curso/lab-painel-denso.txt`.

## Decisões por algoritmo

```bash
node src/cli.mjs decidir --pergunta "como a receita evoluiu mês a mês" --pontos 80000 --linhas 40000
node src/cli.mjs painel itens.json --largura 1440
```

1. **A pergunta escolhe o gráfico.** Pizza só com até 4 fatias. Velocímetro, 3D decorativo e dois eixos Y ficam de fora. Barra sempre com eixo no zero.
2. **O volume escolhe a técnica.** SVG até 2 mil pontos por série, Canvas até 200 mil, WebGL ou ECharts progressivo acima disso. Série longa passa por LTTB antes de desenhar.
3. **A biblioteca entra por último:**
   - ECharts 6.1 para painel de operação;
   - uPlot (cerca de 40 kB) para série ao vivo;
   - Lightweight Charts para candlestick;
   - D3 para uma peça única e anotada.
4. **A tabela vai pelo número de linhas:**
   - tabela nativa até 2 mil;
   - TanStack Table com Virtual até 100 mil;
   - Glide Data Grid em canvas acima disso;
   - AG Grid para edição e fórmula;
   - AntV S2 para pivô.

## Layout

- Grade de 12 colunas a partir de 1.280 px, nunca com `max-width: 1100px`. Em 390 px, os blocos empilham na ordem da decisão.
- Até 12 visões de decisão por tela, com a prioridade no topo esquerdo (`bentoLayout`).
- Alturas: destaque de 480 a 640 px, apoio de 300 a 400 px, miniatura de 140 a 200 px.
- O índice de densidade precisa ficar em "denso" (0,25) ou "denso máximo" (0,4).

## Acabamento exuberante

- **Número principal** de 88 a 120 px (o curso dá 48 px, e 80 px no modo reunião). Leva o denominador ao lado e duas comparações: o período anterior e a meta.
- **Contagem animada** com `@number-flow/react`, de 400 a 800 ms, com `tabular-nums`.
- **Cores:** oito séries por token vindas de `vividPalette`, iguais em gráfico, tabela e legenda. O tema do ECharts sai de `echartsTheme`.
- **Movimento:**
  - entrada com 60 a 90 ms entre visões e total de até 1.600 ms;
  - filtro de 300 a 500 ms;
  - morph com `universalTransition` de 400 a 700 ms;
  - destaque de 150 a 250 ms.
- **Superfície e profundidade:** fundo escuro profundo, cartões de vidro, brilho no KPI-herói e sparkline com gradiente.
- **Navegação:** a partir de 12 destinos, entra a paleta de comandos com cmdk.

## Categoria do pipeline

```bash
node src/cli.mjs gerar paineis-densos --brief "Cockpit de mídia paga com 12 KPIs e 6 gráficos" --teto 0.50
```
