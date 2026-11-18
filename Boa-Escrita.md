# Boa escrita

O texto da tela é parte do design. O curso [Escrever Bem com IA](https://alexandrecaramaschi.com/educacao/escrever-bem-com-ia) entrou no domínio [Direção](Dominio-Direcao) como módulo [`direcao/escrita.mjs`](https://github.com/alexandrebrt14-sys/frontend-2027/blob/main/src/algoritmos/direcao/escrita.mjs), guia 41 e receita `escrita-de-tela.md`, e atravessa as nove skills num bloco "Boa escrita".

## Princípios

- Conclusão na frente; promessa e tensão; mostrar, não qualificar.
- Número amarrado: contagem ao lado da porcentagem, período e termo de comparação.
- Sem enchimento (incrível, poderoso, robusto, revolucionário, de ponta, soluções) nem antítese que nega para afirmar.
- Prosa ou estrutura pelo que o leitor precisa fazer; esqueleto por gênero.
- Ritmo pelo sentido: frase acima de 28 palavras é alerta, não corte automático.
- Variar aberturas; fechar com callback; três passadas de revisão (substância, estrutura, frase).

## Funções

| Função | Para quê |
|---|---|
| `writingBrief` e `promptForWriter` | montar o pedido ao redator LLM: leitor, promessa, conclusão, provas, esqueleto do gênero, plano em cinco linhas e autocrítica |
| `headlineVariants` | 5 a 8 variantes por fórmula (conclusão na frente, número amarrado, pergunta com tensão, promessa e prova, callback) |
| `ctaLabel` | botão com verbo e objeto em 2 a 4 palavras, variantes em primeira pessoa e com benefício |
| `microcopySet` | vazio, erro, carregando e sucesso no padrão "o que aconteceu + o que fazer", sem culpa |
| `auditCopy` | pontuação 0 a 100 do texto: frase longa, enchimento, antítese, número sem comparação, vícios de máquina (só sugere) |
| `revisionPasses` | as três passadas com checklist |

Comandos: `node src/cli.mjs auditar-texto <arquivo> [--genero heroi|botao|kpi]` e `node src/cli.mjs headlines --promessa "<texto>" --prova "<texto>"`.

## Onde a escrita entra sem ninguém pedir

- No prompt de sistema do pipeline e nos prompts de cada wave de `evoluir`.
- No portão `texto` das categorias `paginas`, `componentes-ui`, `apresentacoes`, `pecas-sociais` e `paineis-densos`.
- Na área "Conversão e comunicação" do diagnóstico por link.

## Por domínio

- **Direção** (`direcao-de-arte`): O briefing nomeia a promessa, a conclusão que abre o texto e a lista de provas; peça o texto ao redator com `writingBrief` ou `promptForWriter`, nunca com "bonito e moderno". Adjetivo vazio (incrível, poderoso, robusto) é o equivalente textual do visual genérico: troque pelo fato. Guia 41.
- **Fundamentos visuais** (`sistema-visual`): Os tokens de tom valem para o texto: um verbo por rótulo, uma exclamação por tela no máximo, sem travessão em série nem tríade de slogan. Cada estado (vazio, erro, carregando, sucesso) tem título e apoio no padrão "o que aconteceu + o que fazer", sem culpa (`microcopySet`).
- **Layout e navegação** (`layout-e-navegacao`): Rótulo de botão e de menu abre com verbo e objeto, em 2 a 4 palavras ("Reservar aula", não "Clique aqui"). Título de seção que já diz a mensagem do bloco vale mais que "Contexto" (`ctaLabel`, `headlineVariants`).
- **Dados e painéis** (`dados-e-paineis`): O título do gráfico expressa a conclusão validada; sem validação, expressa a pergunta. Exemplo de conclusão: "pedidos no prazo subiram de 11 para 18". Todo número vem amarrado: contagem ao lado da porcentagem, período e termo de comparação, fonte em nota curta. KPI tem rótulo concreto, número e comparação colados.
- **Diagramas e formatos visuais** (`diagramas-e-formatos`): O formato nasce da dificuldade do leitor: parágrafo para causa, lista para itens, tabela para comparar, passos para sequência. A legenda do diagrama abre pela conclusão e cada rótulo de nó é substantivo ou verbo concreto.
- **Cenas imersivas** (`cenas-da-maquina`): Texto em cena é curto: uma ideia por quadro, resultado na frente, número em destaque. O fecho volta a uma palavra do começo.
- **Mídia: vídeo, imagem e peças** (`video-e-pecas`): Legenda e roteiro abrem com o resultado nos 3 primeiros segundos (3 a 12 palavras por quadro), com um número em destaque. Post e e-mail: conclusão na frente, prova com base, fecho com ação e volta ao gancho.
- **Código e stack** (`stack-moderna-2027`): Ao pedir texto a um LLM, material em cima e pedido embaixo; descreva o alvo em vez de proibir, dê tamanho em número e poda em etapa separada. Para o agente que escreve texto de interface, ofereça `writingBrief`, `promptForWriter` e `auditCopy`.
- **Qualidade** (`frontend-exuberante`): O texto da tela é parte do design: título com a promessa em até 12 palavras, apoio com número amarrado a base, período e comparação, botão com verbo e objeto. Antes de devolver, passe o texto por `auditCopy` (`node src/cli.mjs auditar-texto <arquivo>`).
