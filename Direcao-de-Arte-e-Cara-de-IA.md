# Direção de arte e cara de IA

A tela genérica nasce da média que o agente devolve quando o pedido não tem direção. Num levantamento citado no curso, com mil sites gerados por IA:

| Escolha | Frequência |
|---|---|
| Tailwind | 89,2% |
| fonte Inter | 78,3% |
| primária no arco azul-violeta | 72,1% |
| `#3b82f6` exato | 11,2% |

Estes são os valores a evitar.

## Plano antes do código

1. De 4 a 6 cores nomeadas, com a origem de cada uma, levadas ao limite do gamut.
2. Uma ou duas famílias tipográficas, uma delas display, com herói entre 120 e 168 px.
3. O conceito de layout numa frase e um wireframe em texto.
4. Uma ousadia única, e um enfeite a menos.

## DESIGN.md em oito seções

O agente lê o DESIGN.md antes de desenhar qualquer tela. As seções vêm nesta ordem:

1. Visão geral
2. Cores
3. Tipografia
4. Layout
5. Elevação e profundidade
6. Formas
7. Componentes
8. Faça e não faça

## As sete dimensões

| Dimensão | Sinal genérico | Troque por |
|---|---|---|
| Cor | azul-violeta de fábrica, creme com terracota, quase-preto com verde-ácido | matiz da marca no limite do gamut, acentos em harmonia neon ou tríade |
| Tipografia | Inter sozinha, títulos de 36 px | display com personalidade em 120 a 168 px, tracking negativo |
| Espaçamento | o mesmo padding em tudo | ritmo de blocos apertados e respiros enormes |
| Layout | herói centralizado com três cartões | bento assimétrico, sangria, sobreposição |
| Componentes | um raio e uma sombra em todos os cartões | um regime de forma e profundidade em camadas |
| Decoração | eyebrow em caixa alta, ponto médio, seta no botão, monoespaçada decorativa | brilho, malha e grão; só o que carrega informação |
| Conteúdo | "Eleve", "Desbloqueie", "Transforme" | número concreto, verbo de ação, frase de assinatura |

## Medir

```bash
node src/cli.mjs exuberancia pagina.html
```

O comando devolve a pontuação, o nível, os sinais por dimensão e uma sugestão por eixo fraco. O alvo é 80 ou mais, sem nenhum sinal. A auditoria nunca bloqueia a entrega.

## Teste do sósia

Esconda o logotipo e o nome e pergunte a alguém de fora de quem é a tela. Aprove quando a pessoa acertar o ramo. A resposta "alguma empresa de tecnologia" quer dizer que a tela é da ferramenta, e não da marca.

## Referências de alto padrão

`orientacoes/08-midia-e-direcao-visual.md` lê Stripe e Apple decisão por decisão:

- a aurora em CSS da Stripe, com um conic-gradient e dois radiais;
- os seis tamanhos tipográficos da Apple, com tracking de cerca de -0,02em;
- o sticky scrub por quadros pré-carregados.

O mesmo guia lista os seis traços de template que viram tique quando copiados sem critério.
