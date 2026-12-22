# Começar

```bash
git clone https://github.com/alexandrebrt14-sys/frontend-2027
cd frontend-2027
npm test                                                   # 537 testes, sem rede
npm run skills                                             # instala as 9 skills em ~/.claude/skills
node src/cli.mjs                                           # ajuda completa
```

Sem dependência de produção: Node 22 ou mais novo basta. Dois recursos são opcionais e entram por variável de ambiente:

| Recurso | Para quê | Variável |
|---|---|---|
| Playwright com Chromium | `diagnosticar`, `evoluir` e `tela` abrem o site e medem o que foi pintado | `PLAYWRIGHT_MODULE` aponta uma pasta `node_modules/playwright` existente, ou `npm i -D playwright && npx playwright install chromium` |
| geo-orchestrator | `gerar` chama os LLMs pelo motor do orquestrador | `GEO_ORCHESTRATOR_DIR` com o clone do geo-orchestrator; chaves de API ficam lá, nunca aqui |

## Diagnóstico e modos de refinamento

- [Diagnóstico profundo](Diagnostico-Profundo): cobertura, 18 investigações, dados não medidos e comparação de amostras equivalentes.
- [Vistoria e continuidade](Vistoria-e-Continuidade): comparação final da entrega e prompt com cinco waves dinâmicas.
- [Limpeza e visão sistêmica](Limpeza-e-Visao-Sistemica): `--modo limpeza` ou `--pedido "reduzir excessos"`; preserve funções e densidade útil.
- [Dashboards para decisão](Dashboards-para-Decisao): `dashboard contexto.json` ou `--contexto-dados contexto.json`; conecta persona, métricas, visuais, interações e ação às cinco waves. O contexto é limitado a 256 KiB e não valida a origem por si só.

## Primeiro uso, por porta

| Você tem | Rode | Depois |
|---|---|---|
| Um link | `node src/cli.mjs diagnosticar https://seusite.com` | Leia a nota e os gaps; siga em [Evoluir por link](Fluxo-Evoluir-por-Link) |
| Um pedido | `node src/cli.mjs waves "painel de vendas com gráficos"` | Execute a wave 1 (`--wave 1`); siga em [Waves por pedido](Fluxo-Waves-por-Pedido) |
| Um briefing | `node src/cli.mjs gerar paginas --brief briefing.md --simular` | Veja aliases e portões; siga em [Gerar pelo pipeline](Fluxo-Gerar-pelo-Pipeline) |

## Usar como biblioteca

```js
import { vividPalette, displayScale, bentoLayout, chartForQuestion, auditExuberance } from './src/algoritmos/index.mjs';
import { plan } from './src/taxonomia.mjs';
import { planWaves } from './src/waves.mjs';
import { diagnoseSite, planEvolution } from './src/evolucao.mjs';
```

Todas as 508 funções de `src/algoritmos/` são puras. Os módulos que falam com o mundo ficam fora do núcleo: `src/adaptadores/` (navegador e site), `src/orquestrador.mjs` (motor de LLMs) e `src/execucao.mjs` (agentes).

A lista completa de comandos está em [Comandos](Comandos).
