# Skills

São 9 skills: o orquestrador e uma por domínio, sem sobreposição. Todas seguem o mesmo formato:

- quando entra;
- sequência de decisões, com a função de cada uma;
- regras com números;
- como executar;
- onde está a profundidade;
- fronteiras com as categorias vizinhas.

```bash
npm run skills                                              # instala em ~/.claude/skills
node scripts/instalar-skills.mjs --destino .claude/skills   # instala só num projeto
```

O instalador remove do destino as seis skills aposentadas, para o agente nunca carregar duas skills do mesmo domínio.

| Skill | Domínio | Quando entra |
|---|---|---|
| `frontend-exuberante` | orquestrador e qualidade | Todo pedido visual: monta o plano, chama as outras e fecha com a auditoria |
| `direcao-de-arte` | [Direção](Dominio-Direcao) | Sempre primeiro: briefing, referências, direção, foto, coleção, rodadas, rubrica |
| `sistema-visual` | [Fundamentos](Dominio-Fundamentos) | Base de todo plano: paleta, escala display, tokens, movimento, rolagem, ícones |
| `layout-e-navegacao` | [Layout](Dominio-Layout) | Página, componente, menu, abas, sumário, celular |
| `dados-e-paineis` | [Dados](Dominio-Dados) | Gráfico, painel, KPI, tabela, planilha |
| `diagramas-e-formatos` | [Diagramas](Dominio-Diagramas) | Diagrama técnico, 18 formatos visuais, quadros, grafos |
| `cenas-da-maquina` | [Imersivo](Dominio-Imersivo) | 3D, WebGL, simulação, orquestrador, agentes |
| `video-e-pecas` | [Mídia](Dominio-Midia) | Vídeo, legenda, storyboard, carrossel, card, capa, deck |
| `stack-moderna-2027` | [Código](Dominio-Codigo) | Stack, instalação, estado, React |

O que mudou:

- `guias-leadlovers`, que atravessava seis domínios, foi dividida entre `sistema-visual`, `layout-e-navegacao`, `dados-e-paineis`, `diagramas-e-formatos` e `stack-moderna-2027`.
- `iteracao-visual-dirigida` entrou em `direcao-de-arte`.
- `painel-denso` virou `dados-e-paineis`.
- `formatos-visuais` virou `diagramas-e-formatos`.
- `video-exuberante` e `pacote-de-pecas` viraram `video-e-pecas`.
