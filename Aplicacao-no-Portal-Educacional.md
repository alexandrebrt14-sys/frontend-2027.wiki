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
