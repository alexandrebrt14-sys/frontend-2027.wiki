# Iteração visual dirigida

Esta parte vem do curso [Astra Profundo](https://alexandrecaramaschi.com/educacao/astra-profundo), de 31 capítulos. O curso conduz um projeto visual completo, o Aurora, em rodadas, e dele saiu o método com a lente exuberante.

| Arquivo | Conteúdo |
|---|---|
| `orientacoes/23-astra-composicao-tipografia-e-interface.md` | Briefing com referências, iteração, continuidade, composição, tipografia e cor, fluxo, celular, rubrica |
| `orientacoes/24-astra-direcao-de-arte-imagem-e-colecao.md` | Direção de arte, fotografia, edição, coleção, Figma ou Canva, documentos e slides |
| `orientacoes/25-astra-movimento-3d-jogo-video-e-painel.md` | Animação que orienta, profundidade na rolagem, 3D, Blender, jogo, vídeo, filme, painel, esteira e portfólio |
| `src/algoritmos/direcao-iterativa.mjs` | Algoritmos |
| `skills/iteracao-visual-dirigida/SKILL.md` | Skill de agente |

## Briefing e rodadas

| Função | Regra |
|---|---|
| `ORDEM_BRIEFING_ASTRA` | O briefing segue tarefa, conteúdo aprovado, formato, referências e critério de conclusão |
| `referenceRoles` | Cada referência empresta uma dimensão e diz o que permanece próprio. Conflito se resolve por dimensão |
| `iterationRound` | Uma variável por rodada, hipótese em três partes (observação, efeito e mudança) e lista do que fica preservado. O ciclo é observar, propor, preservar e comparar |
| `NOTA_CONTINUIDADE` | Cinco campos: resultado atual, decisão e motivo, materiais de referência, evidência e próxima entrega. Cada item é aprovado, referência ou exploração |

## Interface

| Função | Regra |
|---|---|
| `FUNCOES_TIPO_COR` e `AMOSTRA_TIPOGRAFIA` | Seis funções: título, corpo, apoio, ação, superfície e estado. A amostra mostra título curto e longo, corpo com acentos, rótulos, horários, botão e confirmação |
| `ESTADOS_FLUXO` | Sete estados: início, seleção, preenchimento, envio, correção, sem horários e conclusão. Cada um tem a pergunta do visitante e o rótulo do botão |
| `reviewWidths` | Três larguras com quebras escolhidas pelo conteúdo. Nome, horário e ação nunca se separam |
| `compareVersions` | Rubrica de clareza, escolha, coerência, conclusão e adaptação. Devolve o total, a vencedora por critério e a vencedora geral |

## Imagem

| Função | Regra |
|---|---|
| `DECISOES_DIRECAO` e `SITUACOES_TESTE` | Três decisões (atmosfera e materialidade, sequência de conteúdo e papel da interação), testadas em abertura, texto longo, agenda e confirmação |
| `ELEMENTOS_FOTO` e `cropProof` | Cinco elementos: sujeito, ambiente, luz, material e enquadramento. Recortes do original horizontal em 16:9, 4:5 e 9:16, sempre com o sujeito dentro |
| `PASSOS_EDICAO` | Base, mudança, preservação e comparação, com uma mudança por vez |
| `COLECAO` e `collectionCheck` | Quatro constantes (luz, material, paleta e composição) e quatro variáveis. Aponta a constante que divergiu |

## Movimento, 3D e painel

| Função | Regra |
|---|---|
| `CAMADAS_PROFUNDIDADE` e `parallaxCss` | Cinco camadas, com velocidades de 0,2, 0,5, 1,0, 1,3 e 1,6. O CSS usa `animation-timeline: view()` |
| `PONTOS_CAPTURA_ROLAGEM` | A folha de contato captura 0%, 25%, 50%, 75% e 100% da rolagem |
| `explore3d` | Aparência vira imagem, frente e verso vira sequência de vistas, espaço vira cena interativa a 1,6 m de altura e alteração vira modelo editável |
| `actionPanelMotion` | Abrir, escolher e confirmar. No curso, 180 ms e 8 px. Na versão exuberante, 280 a 420 ms com mola e cascata de 40 a 60 ms |
| `occupancy` | Reservados sobre capacidade, com o rótulo de origem (30/40) e o percentual |
| `REVISAO_TRES_PASSADAS` | A esteira gera 6 derivados por original e revisa em três passadas: substância, estrutura e linguagem |
