# Formatos visuais, planilhas e quadros

Esta parte do repositório vem do curso [Claude Sheets, Whiteboards e Data](https://alexandrecaramaschi.com/educacao/claude-sheets-whiteboards-data), de 11/11/2026. Dele saiu só o que é layout, visual e design, com a lente exuberante.

| Arquivo | Conteúdo |
|---|---|
| `orientacoes/17-planilhas-visuais-e-paineis-de-dados.md` | Abas, formatação condicional, painéis do Claude Data |
| `orientacoes/18-quadros-whiteboards-e-mapas-visuais.md` | Calendário editorial em raias, retrospectiva, mapa de GEO, cartões |
| `orientacoes/19-galeria-de-18-formatos-visuais.md` | Os 18 formatos com composição, elementos, paleta e prompt modelo |
| `receitas/formatos-visuais/prompts-galeria.md` | Os 54 prompts literais da galeria |
| `receitas/formatos-visuais/formatos.json` | Catálogo dos 18 formatos |
| `skills/formatos-visuais/SKILL.md` | Skill de agente |
| `categorias/formatos-visuais/` | Categoria do pipeline |

## Os 18 formatos

| Formato | Quando usar |
|---|---|
| blueprint | como as peças de um sistema se encaixam, com medidas |
| roadmap | o que cada área entrega em cada mês e o que depende do quê |
| handwritten | registrar uma conversa rápida com cara de reunião de verdade |
| decision-matrix | escolher entre opções com critérios e pesos à vista |
| flowchart | uma automação passo a passo, com decisões de sim ou não |
| infographic | explicar um tema com poucos números grandes e ícones |
| canvas | pensar um negócio ou programa inteiro em blocos fixos |
| layers | o que fica por cima e o que sustenta tudo por baixo |
| cycle | algo que se repete e se realimenta |
| diagram | quem conversa com quem e o que passa entre eles |
| sketchnote | resumir uma palestra ou treinamento de forma memorável |
| iceberg | separar o sintoma que todos veem das causas escondidas |
| exploded-view | as peças de um objeto separadas e numeradas |
| tree | quebrar um resultado em fatores, decisões ou causas |
| timeline | marcos em ordem com datas e donos |
| funil | a etapa em que mais gente fica pelo caminho |
| mapa-mental | abrir um tema em ideias e subtemas antes de escrever |
| swimlane | passagens de bastão entre áreas e onde demora |

```bash
node src/cli.mjs formato                                         # lista os 18
node src/cli.mjs formato --intencao "por que o cliente cancela"  # escolhe: iceberg
node src/cli.mjs formato --id funil --contexto "Do teste grátis ao pagante"   # prompt em seis blocos
```

## O prompt visual em seis blocos

Todo prompt visual tem seis blocos:

1. `<contexto>`
2. `<dados>`
3. `<estilo_visual>`
4. `<regras>`
5. Formato de saída
6. Critério de pronto

Cada formato percorre três degraus: rascunho no Whiteboards; dados no Sheets ou no Claude Data, e depois o quadro de novo; e versão final em SVG ou HTML, com 2.400 px ou mais de largura, 16:9 quando for slide.

| Nível | Quadro | Versão final |
|---|---|---|
| Título | 28 a 36 px | 42 a 56 px |
| Grupos | 18 a 22 px | |
| Itens | 15 a 18 px | |
| Números de destaque | | 54 a 64 px |
| Notas | 12 a 14 px | 14 a 18 px |

Rótulo dentro de forma tem até 6 palavras, dono vai sempre por papel e toda suposição leva `[validar]`.

**Paleta da galeria:**

| Papel | Cor |
|---|---|
| Fundo do blueprint | `#0B3D91` |
| Grade do blueprint | `#7FB3FF` |
| Planejado | `#6B2BD9` |
| Em curso | `#FF3D7F` |
| Entregue | `#00A86B` |
| Em risco | `#E65100` |

Na lente exuberante, essas cores vão sobre fundo escuro profundo, com brilho no destaque principal e profundidade em camadas.

## Regras que viram algoritmo

| Função | Regra |
|---|---|
| `matrix2x2` | Esforço no eixo X e impacto no eixo Y, os dois de 1 a 5. Ganho rápido: impacto de 4 ou mais e esforço de até 3. Aposta estratégica: impacto de 4 ou mais e esforço acima de 3. Melhoria leve: impacto abaixo de 4 e esforço de até 3. O resto é baixa prioridade. A prioridade é impacto menos esforço |
| `weightedMatrix` | Total igual à soma de nota vezes peso |
| `ABAS` | Campanhas: Resumo, uma aba por canal e Dicionário. Palavras-chave: Keywords, Pontuação e Plano. Backlog: Backlog, Calendário e Capacidade. Auditoria e links internos: três abas cada |
| `statusPalette` e `boardStates` | Sucesso, alerta, info e perigo no limite do gamut. No quadro: A fazer, Em revisão, Aprovado e Risco |
| `conditionalScale` | Escala condicional de três pontos (mínimo, meio e máximo) interpolada em OKLCH, com legenda |
| `dataBar` | Barra de dado na célula, com gradiente |
| `boardLayout` | Calendário editorial em 5 raias, retrospectiva em 6 grupos de 3 colunas, quadro de GEO em 6 colunas e trilha de GEO em 4 passos, num quadro de 4.000 por 2.500 px |
| `CAMPOS_CARTAO` | Cada cartão do quadro leva Ação, Dono, Data, Dependência e Status |
| `validateTimeline` | De 5 a 9 etapas, cada uma com dono e data |

## Regras de composição dos formatos

- **Canvas:** grade 3x3 com 9 blocos e 3 a 5 post-its em cada.
- **Iceberg:** 2 a 3 itens acima da linha d'água e 5 a 8 causas abaixo.
- **Funil:** 7 etapas; a maior perda leva borda rosa, etiqueta e seta grossa.
- **Ciclo:** 5 a 6 etapas no sentido horário, com o objetivo no centro.
- **Mapa mental:** 7 ramos.
- **Raias:** 3 a 5 raias, SLA em cada passagem e o gargalo destacado.
- **Infográfico:** 3 a 4 números grandes, com denominador e comparação, em leitura em Z.
