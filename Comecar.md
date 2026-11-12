# Começar

Requer Node 22 ou superior. Não há dependências para instalar.

```bash
gh repo clone alexandrebrt14-sys/frontend-2027
cd frontend-2027
npm test                       # 132 testes, sem rede
npm run skills                 # copia as 9 skills para ~/.claude/skills e remove as aposentadas
npm run plano -- "Painel de mídia paga com 12 KPIs"
```

## Comandos por domínio

| Domínio | Comando | Saída |
|---|---|---|
| entrada | `diagnosticar <url>`, `evoluir <url> [--executar]` | Entrada por link: onze áreas, 5 waves, execução com publicação e revisão |
| direcao | `auditar-texto <arquivo>`, `headlines --promessa` | Boa escrita: enchimento, vícios de máquina, variantes de headline |
| codigo | `tsconfig <cenario>`, `ts-erro <TSxxxx>` | TypeScript 6 e 7 |
| entrada | `waves "<pedido>" [--wave n] [--repo pasta]` | Trabalho em waves por etapa, cada uma na janela de contexto |
| entrada | `plano "<pedido>" [--json]` | Domínios, categoria, skills, decisões em ordem, guias e comandos |
| entrada | `taxonomia` e `dominio <id>` | Os nove domínios; o mapa de um domínio |
| fundamentos | `vibrante --matiz 330 --esquema neon --vars` | Paleta no limite do gamut, malha de gradiente e brilho, em variáveis CSS |
| fundamentos | `display --hero 168 --vars` | Escala display com herói até 168 px |
| fundamentos | `paleta`, `tipografia` | Escala tonal e séries; escala fluida de leitura |
| fundamentos | `mola --tipo elastica` | Mola física como `linear()` do CSS |
| layout | `painel itens.json --largura 1440` | Bento de 12 colunas, CSS e densidade |
| dados e diagramas | `decidir --pergunta "..." --pontos 80000 --linhas 40000 --nos 20000` | Gráfico, técnica, tabela e motor de grafo |
| diagramas | `formato --intencao "..."` e `formato --id funil` | Um dos 18 formatos e o prompt em seis blocos |
| midia | `video --formato 9:16 --duracao 30` | Área segura, legenda, storyboard, exportação e revisão |
| codigo | `stack --camadas base,movimento,3d-e-imersao` | Comandos npm |
| qualidade | `exuberancia`, `auditar-css`, `auditar-svg` | Pontuação e sugestões; nada bloqueia |
| qualidade | `tela <arquivo.html|url>` | Captura 390 e 1440 px no Chromium e mede o que foi pintado (Playwright opcional) |
| pipeline | `categorias` e `gerar <categoria> --brief ...` | Geração com revisão cruzada e rodada de reforço |

Todos os comandos rodam como `node src/cli.mjs <comando>`.

## Usar como biblioteca

```js
import { vividPalette, displayScale, tableStrategy, stagger, auditExuberance } from './src/algoritmos/index.mjs';
import { plan } from './src/taxonomia.mjs';

const plano = plan('Landing do curso com herói 3D');
const paleta = vividPalette({ matiz: 285, esquema: 'neon' });
const escala = displayScale({ heroMaxPx: 168 });
const tabela = tableStrategy({ linhas: 40000 });
const entrada = stagger(8, { perfil: 'painel' });
```
