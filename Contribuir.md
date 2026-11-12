# Contribuir

Toda adição entra pela taxonomia. O teste `tests/taxonomia.test.mjs` não deixa nada ficar fora do mapa.

## Regras

- **Missão:** leia `MISSAO.md`. Nada que reprove ou rebaixe um design por acessibilidade, privacidade ou conformidade entra aqui, e o teste guarda isso.
- **Língua:** código, identificadores e commits em inglês ou ASCII. Texto visível, prompts e documentação em português do Brasil com acentuação completa. Zero emoji.
- **Algoritmos:** só funções puras, sem dependência externa. Cada nome é exportado por um módulo só.

## Acrescentar

| O quê | Onde | Registro |
|---|---|---|
| Função | `src/algoritmos/<dominio>/<modulo>.mjs` | Teste em `tests/algoritmos/<dominio>.test.mjs`; se for uma decisão, entra em `decisoes` do domínio no `taxonomia.json` |
| Módulo | `src/algoritmos/<dominio>/` | Lista `modulos` do domínio e o `index.mjs` do domínio |
| Categoria | `categorias/<nome>/` com `categoria.json` (com `dominio` e `gatilhos`) e três prompts | Lista `categorias` do domínio; regra em `fronteiras` se houver vizinha ambígua |
| Skill | `skills/<nome>/SKILL.md` | Só se for o skill de um domínio novo; cada domínio tem uma skill |
| Guia | `orientacoes/<dominio>/<nn>-<tema>.md`, começando por título e linha "Fonte" | `orientacoes` do domínio, como principal ou complementar |
| Receita | `receitas/<dominio>/` | Entra no índice gerado |

Depois de qualquer mudança:

```bash
npm run indices    # regenera TAXONOMIA.md e os índices das pastas
npm test           # 83 testes, incluindo a consistência da taxonomia
```

O teste de taxonomia falha se houver:

- módulo fora do mapa;
- nome exportado duas vezes;
- decisão sem função;
- categoria sem domínio ou sem gatilhos;
- skill sobrando;
- guia sem registro;
- índice desatualizado;
- roteamento errado num dos nove pedidos típicos.
