# Contribuir

## Regras do repositório

- **Leia `MISSAO.md` primeiro.** Nada que reprove ou rebaixe um design por acessibilidade, LGPD ou conformidade entra aqui. O teste-guarda falha se entrar.
- **Línguas:**
  - código, identificadores e mensagens de commit em inglês ou ASCII;
  - texto visível, prompts e documentação em português do Brasil com acentuação completa;
  - zero emoji.
- **`src/algoritmos/`:** só funções puras, sem dependência externa, e toda função nova ganha teste.
- **Provedores:** recebem `fetchImpl` por parâmetro, e teste nunca chama rede.
- **Chaves de API:** nunca entram no repositório.
- **CI:** leve, só `node --test`.

## Acrescentar uma categoria

1. Copie uma pasta de `categorias/` e renomeie em kebab-case ASCII.
2. Ajuste `categoria.json`: título, formato, extensão, portões, kits, ferramentas, critérios e tarefas.
3. Escreva `prompts/planejar.md`, `prompts/gerar.md` e `prompts/revisar.md`. O de gerar usa `{{brief}}` e `{{plano}}`; o de revisar usa `{{artefato}}` e `{{problemas}}` e responde FORTE ou REFORÇAR.
4. Rode `npm test`.

## Acrescentar uma skill

Crie `skills/<nome>/SKILL.md` com o cabeçalho abaixo e o corpo com menos de 500 linhas:

```
---
name: <nome igual à pasta>
description: <quando usar, com as palavras que o pedido costuma trazer>
---
```

Depois rode `npm test` e `npm run skills`.

## Acrescentar um algoritmo

1. Crie o módulo em `src/algoritmos/` e exporte em `index.mjs`.
2. Escreva o teste em `tests/`.
3. Se fizer sentido, ligue um comando em `src/cli.mjs` e uma linha em [Algoritmos](Algoritmos).

## Atualizar versões

Reconfira com `npm view <pacote> version` e atualize `stacks/exuberante.json` e `bibliotecas/catalogo.json` juntos. Versão beta ou RC fica fora.
