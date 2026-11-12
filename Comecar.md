# Começar

Requer Node 22 ou superior. Não há dependências para instalar.

```bash
gh repo clone alexandrebrt14-sys/frontend-2027
cd frontend-2027
npm test          # 69 testes, sem rede
npm run skills    # copia as 10 skills para ~/.claude/skills
```

## Comandos de exuberância

| Comando | Saída |
|---|---|
| `node src/cli.mjs vibrante --matiz 330 --esquema neon --vars` | Variáveis CSS com escala primária no limite do gamut, acentos, neutros tingidos, malha de gradiente, conic-gradient e brilho |
| `node src/cli.mjs display --hero 168 --razao aurea --vars` | Escala tipográfica com herói até 168 px, entrelinha, tracking e peso por nível |
| `node src/cli.mjs mola --tipo elastica` | Easing CSS `linear()` de uma mola física e a duração até assentar |
| `node src/cli.mjs painel itens.json --largura 1440` | Posições do bento, CSS de grade e índice de densidade |
| `node src/cli.mjs decidir --pergunta "receita mês a mês" --pontos 80000 --linhas 40000 --nos 20000` | Forma do gráfico, técnica de desenho, estratégia de tabela e motor de grafo |
| `node src/cli.mjs exuberancia pagina.html` | Pontuação de 0 a 100, sinais de cara de IA e sugestões |
| `node src/cli.mjs stack --camadas base,movimento,3d-e-imersao` | Comandos `npm install` com versões |
| `node src/cli.mjs formato --intencao "por que o cliente cancela"` | Um dos 18 formatos visuais e as alternativas |
| `node src/cli.mjs formato --id funil --contexto "Do teste grátis ao pagante"` | Prompt visual em seis blocos |
| `node src/cli.mjs video --formato 9:16 --duracao 30` | Área segura, legenda acesa, escala do Remotion, storyboard, ffmpeg e amostragem de revisão |

Esquemas de cor: `complementar`, `complementar-dividido`, `triade`, `tetrade`, `analoga`, `analoga-ampla`, `neon`. Molas: `suave`, `firme`, `elastica`, `explosiva`, `pesada`.

### Exemplo de `itens.json` para o painel

```json
[
  { "id": "receita", "tipo": "kpi-hero", "prioridade": 10 },
  { "id": "conversao", "tipo": "kpi-sparkline", "prioridade": 6 },
  { "id": "leads", "tipo": "kpi-sparkline", "prioridade": 6 },
  { "id": "serie", "tipo": "grafico-largo", "prioridade": 8 },
  { "id": "canais", "tipo": "grafico", "prioridade": 5 },
  { "id": "mapa", "tipo": "mapa", "prioridade": 3 },
  { "id": "pedidos", "tipo": "tabela-larga", "prioridade": 2 }
]
```

Tipos aceitos: `kpi`, `kpi-sparkline`, `kpi-hero`, `grafico`, `grafico-largo`, `grafico-alto`, `small-multiples`, `tabela`, `tabela-larga`, `mapa`, `heatmap`, `lista`, `feed`.

## Pipeline multi-LLM

```bash
node src/cli.mjs categorias
node src/cli.mjs gerar landing-exuberante --brief "Lançamento do curso X" --simular
node src/cli.mjs gerar paineis-densos --brief brief.md --teto 0.50 --saida saida/painel
```

`--simular` mostra os modelos escolhidos e o custo máximo sem chamar API. Sem `--simular`, as chaves vêm do `.env` na raiz ou do arquivo indicado em `FRONTEND2027_ENV_FILE`. Detalhes em [Categorias e pipeline](Categorias-e-Pipeline).

## Usar como biblioteca

```js
import { vividPalette, displayScale, bentoLayout, auditExuberance } from './src/algoritmos/index.mjs';

const paleta = vividPalette({ matiz: 285, esquema: 'neon', fundo: 'escuro' });
const escala = displayScale({ heroMaxPx: 168 });
const layout = bentoLayout([{ id: 'receita', tipo: 'kpi-hero', prioridade: 10 }]);
const nota = auditExuberance(htmlGerado);
```
