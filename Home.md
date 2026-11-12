# frontend-2027

**Exuberância e profundidade tecnológica em visual, layout e design.**

O frontend-2027 alimenta agentes de IA (Claude Code, Codex e um pipeline com vários LLMs) com o que eles precisam para construir telas e peças que impressionam:

- **Algoritmos:** 38 módulos e 334 funções puras.
- **Skills:** 9.
- **Guias:** 42.
- **Receitas:** 58.
- **Stack:** completa e moderna.

Tudo se organiza numa taxonomia de nove domínios, sem ambiguidade nem duplicação.

> Acessibilidade e privacidade não são função deste repositório. Ele nunca é burocrático e nunca enche o caminho de travas: os portões só sugerem. Veja [Missão](Missao).

## Entrada normal: um link

```bash
node src/cli.mjs evoluir https://seusite.com --repo ../codigo
```

O Chromium abre o site, segue a navegação, mede onze áreas (cor, tipografia, consistência, layout, fluxos, conversão e comunicação, dados, movimento, profundidade, CSS moderno, desempenho) e devolve nota, perfil, stack e gaps. Daí sai o plano fixo de 5 waves incrementais com prompt pronto para Codex ou Claude Code; com `--executar`, cada wave implementa, builda, publica e mede de novo, e a wave 6 fecha os gaps que sobraram. Detalhes em [Protocolo do agente](Protocolo-do-Agente).

## Para um agente começar sem link

```bash
node src/cli.mjs waves "Landing do curso com herói 3D"
```

O algoritmo lê como o pedido foi feito (intenção, escopo, arquivos citados, stack do projeto e pressa) e divide o trabalho em waves por etapa do frontend, cada uma dentro da janela de contexto. Pedido focado, como "ajustar os botões do cabeçalho", vira duas waves estreitas; pedido amplo vira uma wave por etapa. O agente executa uma wave por vez, com um resumo de passagem entre elas. Detalhes em [Protocolo do agente](Protocolo-do-Agente).

Quem quiser a lista inteira de uma vez usa `plano`, que devolve:

- os domínios na ordem;
- a categoria do pipeline;
- as skills a carregar;
- as decisões numeradas, com a função de cada uma;
- os guias principais e os comandos.

O passo a passo está em [Protocolo do agente](Protocolo-do-Agente).

## Os nove domínios

| Domínio | Pergunta | Skill |
|---|---|---|
| [Direção](Dominio-Direcao) | O que a peça provoca e qual ousadia a torna própria? | `direcao-de-arte` |
| [Fundamentos visuais](Dominio-Fundamentos) | Que cor, tipografia, tokens, movimento e ícones dão potência? | `sistema-visual` |
| [Layout e navegação](Dominio-Layout) | Como a página se organiza, se navega e se adapta? | `layout-e-navegacao` |
| [Dados e painéis](Dominio-Dados) | Que gráfico, que técnica e quantos números por tela? | `dados-e-paineis` |
| [Diagramas e formatos visuais](Dominio-Diagramas) | Diagrama técnico, peça de comunicação ou rede de nós? | `diagramas-e-formatos` |
| [Cenas imersivas](Dominio-Imersivo) | Que cena 3D mostra a máquina trabalhando e roda lisa? | `cenas-da-maquina` |
| [Mídia: vídeo, imagem e peças](Dominio-Midia) | Em que tamanho, ritmo e série sai a mídia? | `video-e-pecas` |
| [Código e stack](Dominio-Codigo) | Que stack, onde mora o estado, código limpo? | `stack-moderna-2027` |
| [Qualidade](Dominio-Qualidade) | Ficou potente e sem cara de IA? | `frontend-exuberante` |

A ordem do plano é sempre a mesma:

1. **Direção** abre.
2. **Fundamentos** entram como base visual.
3. **Domínios do pedido** vêm no meio.
4. **Qualidade** fecha.

O mapa completo e as fronteiras entre categorias estão em [Taxonomia](Taxonomia).

## Por onde seguir

| Quero | Página |
|---|---|
| Entender o propósito e os limites | [Missão](Missao) |
| Rodar os comandos | [Começar](Comecar) |
| Saber como um agente usa o repositório | [Protocolo do agente](Protocolo-do-Agente) |
| Ver o mapa e o que a reorganização desfez | [Taxonomia](Taxonomia) |
| Escolher a categoria do pipeline | [Categorias e pipeline](Categorias-e-Pipeline) |
| Instalar as skills | [Skills](Skills) |
| Montar a stack | [Stack e bibliotecas](Stack-e-Bibliotecas) |
| Saber de onde veio cada guia | [Fontes](Fontes) |
| Acrescentar algo sem quebrar a taxonomia | [Contribuir](Contribuir) |
