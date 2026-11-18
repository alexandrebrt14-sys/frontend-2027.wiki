# Aplicação no portal educacional

Em 18/11/2026, o algoritmo foi aplicado ao [painel do aluno](https://alexandrecaramaschi.com/educacao/dashboard) e ao [catálogo educacional](https://alexandrecaramaschi.com/educacao). O painel depende de autenticação; o catálogo tem experiências diferentes para visitante e aluno logado.

## Primeira fase publicada e vistoriada

O [PR 2532](https://github.com/brasilgeo/landing-page-geo/pull/2532) foi integrado no commit `19fec6ce9ed75794241f6eb2d03f9d0454e94e39`. O deployment de produção da Vercel `dpl_Ct7YzSvEEwQhXS9DgibQRVJFonv5` chegou a READY. A vistoria confirmou os títulos novos e a ausência dos títulos antigos nos h1, além da sentinela do painel. Merge e HTTP 200, isoladamente, não foram usados como prova de publicação.

As cinco waves ajustaram hierarquia, índice móvel, representação de progresso, excesso de ornamentos e carregamento de mídia. A barra de progresso e a contagem de capítulos substituem a repetição do anel. Os pontos são explicados como atividade registrada, sem afirmar domínio do conteúdo. O índice móvel conserva seus destinos e conduz o foco à seção escolhida.

Foram analisadas doze capturas: topo, meio e fim de cada página, em 390 e 1440 pixels, altura 900 e tema claro. O roteiro funcional confirmou as quatro abas, índices, foco de destino, preferências e entrada no progresso. Os cinco destinos recolhidos do índice foram percorridos separadamente. O link do curso Google Ads permaneceu visível no catálogo, apesar de ausente numa amostra automática. A entrada pública preservou título, cadastro e ausência de overflow horizontal.

A posição do botão da mesma aula, em 390 pixels, mudou de y=904 para y=841 no painel e de y=1033 para y=941 no catálogo. A medição é geométrica, não uma prova de conversão. No painel, os controles flutuantes ainda cobriam a faixa do botão; esse achado alimentou a segunda fase. No catálogo, a ação continuou abaixo da primeira tela de 900 pixels.

## Segunda fase publicada e vistoriada

O [PR 2534](https://github.com/brasilgeo/landing-page-geo/pull/2534) adapta mecanismos do [tarefas-filhos](https://github.com/brasilgeo/tarefas-filhos/tree/da3d130b9817e0b54badf996fa1b6c95700925f2): motivo da recomendação, escolhas explícitas, reconhecimento de conclusão e contexto de telemetria. Reaproveita os mecanismos de pontos, missões e envio existentes. Não importa dados familiares nem cria outro sistema de recompensas.

Esta fase separa revisão desconhecida de zero confirmado, conserva evidência do mesmo dia durante falhas e identifica exposição, escolha e clique com a mesma versão de interface. A busca flutuante duplicada sai do hub e do painel; os gatilhos na página e o teclado permanecem. Abas estreitas e fotografia do autor também recebem ajustes. A implementação passou por 1.373 testes relacionados e checagem de tipos local.

O PR foi integrado no commit `b4c11e01957eac33c59b5bbf662445cb45030d34`. O [CI completo](https://github.com/brasilgeo/landing-page-geo/actions/runs/44302065491) aprovou 39.960 testes, com 58 ignorados, além de tipos, lint, build e testes de navegador do admin. A publicação oficial chegou a READY no deployment `dpl_6m6ZmtQbPfXDa2u52JMVxEsiyS4P`. O navegador confirmou a sentinela nova do mapa e a ausência da antiga, além do componente de imagem otimizado no catálogo.

Foram lidas doze capturas finais em 390/1440 pixels e três adicionais em 320/768 pixels e tema escuro. A escolha por teclado entre ler, praticar e montar projeto manteve motivo e destino coerentes. A rota de projetos abriu; busca e movimento reduzido funcionaram. Não houve erro JavaScript no roteiro nem overflow horizontal nas quatro larguras. Não se concluiu aula nem se concedeu ponto para testar a interface.

A obstrução central causada pela busca flutuante foi eliminada. Os controles nos cantos ainda podem cobrir texto secundário durante a rolagem. A explicação adicional levou o botão do painel a y=892 em 390 pixels; no catálogo ele permaneceu em y=941. Nenhum dos dois fica integralmente na primeira tela nessa amostra. A fotografia foi vista carregada; a medição final de bytes e a repetição da entrada pública foram dispensadas para dar celeridade, conforme pedido do proprietário.

A preferência de recusa de medição já estava ativa na sessão e foi preservada. Não se observou envio dos novos eventos em produção; os contratos passaram nos testes de código. O conector disponível também não permitiu consultar o banco do portal. Portanto, não se afirma persistência individual, ganho de retenção ou ganho de aprendizagem. O [documento de implementação](https://github.com/brasilgeo/landing-page-geo/blob/master/docs/ENGAJAMENTO_FASE2_20261118.md) explica o benchmark, as cinco waves e como avaliar coortes maduras.

## Limites que precisam acompanhar o resultado

A rolagem automática do catálogo móvel atingiu o teto de tempo. As capturas de meio e fim foram vistas, mas isso não transforma a coleta de métricas em integral. A contagem de requestAnimationFrame foi excluída da comparação por depender da aba ativa no navegador compartilhado; não se declarou ganho de FPS.

A vistoria automatizada ficou inconclusiva por diferenças de inventário e cobertura. A verificação funcional registrou separadamente os destinos preservados, sem alterar os dados para fabricar uma aprovação. As notas do algoritmo são heurísticas de direção visual, não medidas de aprendizagem, retenção ou eficácia.

Cada fechamento gera `VISTORIA-FINAL.json`, `PROXIMO-CICLO.json` e `PROMPT-CONTINUACAO.md`, com exatamente cinco novas waves. Uma nova sugestão exige confirmar necessidade e versão antes de implementar. D1 e D7 só podem ser avaliados em coortes que tiveram toda a janela de observação.

## Terceira fase: navegação dos cursos e telemetria confirmada

O [PR 2535](https://github.com/brasilgeo/landing-page-geo/pull/2535) foi integrado no commit `0c67cd7df4b89defe1987d289197c864c65562f0`. O deployment `dpl_CoJGkHzLCd8Sni3jckVJyNbY5wx9` chegou a **READY** na Vercel com esse SHA. No domínio principal, o navegador confirmou a sentinela nova `2026-11-18-cursos`, a ausência da anterior e os menus atualizados. O registro de publicação e a página servida foram conferidos separadamente.

O inventário encontrou **72 cursos**: 57 páginas com `CoursePage`, seis cursos por manifesto e nove compositores legados que reutilizam as peças de navegação. As mudanças atuam nessas peças comuns. São 42 cursos com URLs individuais de capítulo; esta rodada preserva as decisões editoriais dos outros 30, sem criar endereços em massa.

As cinco waves cobriram inventário e diagnóstico; navegação compartilhada; leitura e ajustes visuais; telemetria verificável; e validação, publicação e fechamento recursivo.

| Diagnóstico inicial | Entrega | Evidência final |
| --- | --- | --- |
| Busca escondida em “Buscar e filtrar” | Busca visível e filtros separados | Campo visível ao abrir menus de manifesto e legado; filtros inicialmente recolhidos |
| Aula atual podia ficar longe na lista | Atalho de retomada | Retomada do capítulo atual preservou a pesquisa |
| Saída para o catálogo inconsistente | Link real para `/educacao#catalogo` | Catálogo abriu; voltar pelo navegador retornou ao curso sem reabrir a gaveta |
| Menu lateral podia exigir outro clique após mudar de largura | Estado responsivo sincronizado | Em 1100 pixels, passou de 56 para 240 pixels no primeiro clique |
| Histórico e foco frágeis no capítulo individual | Estado preservado, atalhos nativos e foco após recolher o sumário | Título recebeu foco, sumário ficou fechado e chaves do histórico permaneceram |
| Sino e WhatsApp cobriam conteúdo | Central no cabeçalho; contato no rodapé do hub e painel | Popup contido em 320 pixels, Escape restaurou foco e catálogo manteve contato sem botão flutuante |
| Envio não comprovava gravação | Leitura administrativa por UUID e telemetria interna da conta de teste | **Nove de nove eventos confirmados no banco de produção**, zero ausentes |

A amostra incluiu [assistentes pessoais](https://alexandrecaramaschi.com/educacao/assistentes-pessoais-ia-no-dia-a-dia), [frontend](https://alexandrecaramaschi.com/educacao/frontends-com-vibecoding), [VS Code](https://alexandrecaramaschi.com/educacao/vscode), um capítulo individual, o painel e o catálogo. Foram usadas larguras de 320, 390, 1100 e 1440 pixels, tema escuro, movimento reduzido e teclado. Não houve erro JavaScript nem rolagem horizontal involuntária nos percursos conferidos. A escolha “Testar exemplo” conduziu à ação “Testar um exemplo” e abriu `/educacao/aplicar`.

### Evidência de dados e alcance

A sessão de QA usou uma conta de teste já existente em contexto separado. A sessão pessoal e sua recusa de medição foram preservadas. A conta de teste pode enviar interações internas em produção, mas continua excluída das saídas publicitárias; a recusa de análise segue respeitada. Nenhuma aula ou prática foi concluída e nenhum ponto foi concedido para produzir a evidência.

A consulta `GET /api/admin/educacao-telemetria?event_id=...` exige administrador, limita a dez UUIDs, não usa cache e retorna apenas campos necessários para reconhecer o evento. Não expõe identidade nem o conjunto completo de propriedades. Uma falha de consulta retorna indisponibilidade, sem transformar erro em ausência de dados.

Foram escolhidos nove eventos de lotes autenticados: `edu_sessao_dia_view`, `edu_sessao_dia_foco`, `edu_sessao_dia_click`, `edu_painel_w25`, `edu_path_view`, `edu_perfil_rapido_view`, `edu_season_view`, `edu_turma_view` e `portal_pagina`. A leitura respondeu 200, `private, no-store`, nove confirmações e nenhum UUID ausente. Exposição, escolha e clique do próximo passo carregam `portal-fase2-2026-11-18`. **Essa verificação fecha a lacuna de persistência da segunda fase**, sem tratar HTTP 204 como prova suficiente nem inferir retenção ou aprendizagem.

O `pre-pr` local aprovou 2.087 testes em 163 suítes, com cinco casos ignorados; tipos, lint, nove testes do gate de layout e o registro dos 42 cursos passaram. O [CI do PR integrado](https://github.com/brasilgeo/landing-page-geo/actions/runs/44318305043) ficou verde antes do merge. A [corrida completa da master](https://github.com/brasilgeo/landing-page-geo/actions/runs/44322915091) também terminou aprovada, incluindo tipos, lint, gates, testes, build e as duas partes do Playwright do admin. Não houve nova dependência, mídia pesada, coletor, migração ou aumento de memória. As capturas permanecem fora do Git.

A cobertura dos componentes alcança os 72 cursos; a inspeção no navegador é representativa, não integral. Os artefatos desta fase registram uma **vistoria dirigida**, distinta da comparação automatizada anterior que ficou inconclusiva. Não foram fabricadas notas de melhoria ou métricas de aprendizagem.

### Próximo ciclo sugerido

O convite preexistente para ativar notificações apareceu durante a escolha do próximo passo e exigiu selecionar “Agora não” para continuar. Isso foi feito somente na conta de QA. O momento desse convite é um achado para continuidade e não foi confundido com a central de notificações reposicionada nesta fase.

O [prompt de continuidade](Continuacao-Cursos-20261118) contém **exatamente cinco waves**: confirmar atritos e o convite de notificações; verificar o molde dos próximos cursos; melhorar leitura densa; conferir continuidade e interpretação dos dados; publicar e reinspecionar. Ele segue papel, contexto delimitado, regras, tarefa e formato de saída do guia indicado pelo proprietário. Cada avanço deve responder a evidência nova, preservando o que já passou na vistoria.

## Complemento: parágrafos justificados em todos os cursos

O [PR 2538](https://github.com/brasilgeo/landing-page-geo/pull/2538) foi integrado no commit `b09aadd107caf6160c50de7f1f3e962e7ca206e7`. A [corrida completa do CI](https://github.com/brasilgeo/landing-page-geo/actions/runs/44336754727) passou, incluindo as duas partes do navegador do admin. A árvore integrada era idêntica à aprovada, permitindo reutilizar essa validação.

O deployment `dpl_DGPT6Bi8bcxq5rnqZdRZZ72SjpGy` chegou a **READY** com o mesmo SHA. No domínio principal, a sentinela CSS nova `.course-page-scope .course-stepbody :is(li, dd, blockquote)` estava presente e a anterior, que incluía `p`, estava ausente.

A preferência do proprietário foi aplicada na regra compartilhada de leitura: **Justify também no celular, nos capítulos individuais, no legado Letramento em IA e nas alternativas textuais das figuras**, com última linha no início e hifenização automática. A vistoria conferiu quatro estruturas — manifesto, motor principal, legado e capítulo individual — em 390 e 1440 pixels. Nas oito combinações, todos os parágrafos longos visíveis amostrados tinham `text-align: justify`, hifenização automática e nenhuma rolagem horizontal involuntária. As capturas de celular e desktop foram examinadas. Essa é uma amostra representativa, não abertura manual de todos os capítulos dos 72 cursos.

A primeira corrida remota havia esgotado o limite de 6 GiB na checagem de tipos da Educação. O PR passou a usar o executor existente em quatro lotes, com o mesmo projeto, compilador e cobertura. Localmente, foram conferidos 5.635 arquivos pelo TypeScript 5.9.3, com pico de 2,39 GiB e duração de 80,378 segundos; a corrida remota completa também passou. Os números locais não são uma medição de memória do CI. Não se aumentou o limite de memória. Passaram ainda 167 testes editoriais e relacionados, 63 testes de modo de verificação, 16 do executor em lotes e os 18 gates locais.

A [janela oficial](https://github.com/brasilgeo/landing-page-geo/actions/runs/44341084395) evitou outro build porque o mesmo SHA já estava em construção. O processo local não conseguiu consultar a Vercel (`fetch failed`); a publicação foi confirmada pelo conector da plataforma e pelo navegador no domínio real. A tentativa inicial de rolagem da vistoria atingiu o tempo limite; a execução final usou a aba ativa, movimento reduzido e rolagem instantânea.

O [prompt de continuidade atualizado](Continuacao-Cursos-20261118) mantém exatamente cinco waves e incorpora a preferência de Justify e a necessidade de observar a saúde do CI. A evidência de nove eventos persistidos da fase anterior continua válida para o percurso testado; este complemento de CSS não acrescenta outra afirmação sobre retenção ou aprendizagem.
