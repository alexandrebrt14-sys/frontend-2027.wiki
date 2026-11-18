# Próximo ciclo do portal educacional

## Papel

Atue como responsável pela experiência de aprendizagem, frontend e qualidade dos dados do portal. Trabalhe com um especialista em paralelo somente em um escopo independente, com arquivos atribuídos. Use linguagem simples e Português do Brasil.

## Contexto e material de entrada

<material_de_referencia>
Portal: https://alexandrecaramaschi.com/educacao
Painel: https://alexandrecaramaschi.com/educacao/dashboard
Repositório do produto: brasilgeo/landing-page-geo
Algoritmo: alexandrebrt14-sys/frontend-2027
Entrega anterior: https://github.com/brasilgeo/landing-page-geo/pull/2535
Ajuste de alinhamento e tipagem: https://github.com/brasilgeo/landing-page-geo/pull/2538
Caso e evidências: https://github.com/alexandrebrt14-sys/frontend-2027/wiki/Aplicacao-no-Portal-Educacional

O inventário de 18/11/2026 encontrou 72 cursos: 57 páginas com CoursePage, seis manifestos e nove compositores legados com peças compartilhadas. São 42 cursos com URLs individuais de capítulo. Esses números são uma fotografia; confira o inventário vigente antes de decidir.

A entrega anterior tornou a busca dos capítulos visível, acrescentou retorno ao catálogo e retomada sem perder filtro, corrigiu a passagem entre celular e desktop e preservou histórico/foco nos capítulos individuais. Notificações integram o cabeçalho; WhatsApp continua acessível no rodapé. A consulta administrativa por event_id permite conferir persistência de até dez eventos por chamada, sem expor identidade. Os registros finais do caso distinguem testes de código, amostra visual e verificação no banco.
</material_de_referencia>

## Regras

Leia o AGENTS.md e os fragmentos aplicáveis antes de editar. Confirme a versão servida e o estado do repositório. Preserve os ganhos anteriores e os destinos dos alunos. Não transforme atividade, abertura ou XP em prova de aprendizagem. Não use um HTTP 204 como prova suficiente de persistência. Não mude preferências da sessão pessoal para produzir métricas: use contexto separado e conta reconhecida como teste, sem concluir atividades para testar.

Use os guias e o kit de ícones/design existentes. Prefira componentes compartilhados, dependências já instaladas e mídia no tamanho exibido. Não remova exceções editoriais nem publique URLs novas apenas para igualar contagens. Pesquise documentação atual quando a decisão depender da versão de uma plataforma. Distinga fato, hipótese e evidência ausente.

Preserve a preferência expressa do proprietário: parágrafos dos cursos com alinhamento justificado, inclusive no celular, nos capítulos individuais e nas alternativas textuais das figuras. Mantenha a última linha no início e a hifenização automática. Verifique o CSS efetivamente aplicado para que uma regra local não desfaça o padrão.

## Tarefa: exatamente cinco waves

1. **Confirmar onde ainda há atrito.** Refaça uma amostra equivalente nos três tipos de curso, no capítulo individual e no painel, incluindo 320/390, 1100 e 1440 pixels, teclado e tema escuro. Observe encontrar uma aula, retornar ao curso/catálogo e retomar a leitura. Avalie o momento do convite existente para ativar notificações: na vistoria anterior, ele apareceu durante a escolha do próximo passo e precisou ser adiado para continuar. Verifique se pode aguardar uma ação ou conclusão natural, preservando a escolha do aluno. Confira também a revisão e a saúde recente do CI: a checagem local de tipos não havia previsto falta de memória no executor remoto, resolvida com a mesma cobertura em lotes. Entregue uma lista curta de problemas reproduzíveis, com causa provável e critério de aceitação. Preserve o que passou; ajuste a ordem das waves seguintes conforme o impacto observado.

2. **Preparar o molde dos próximos cursos.** Confira a receita de curso por manifesto e o gate do template. Escolha um exemplo existente para provar que capítulos, grupos, durações, estados vazios e nomes extensos herdam a navegação sem código próprio. Corrija divergências reais e documente um exemplo mínimo verificável. Evite criar outra camada ou migrar todos os legados sem benefício demonstrado.

3. **Melhorar a leitura do conteúdo denso.** Inspecione amostras com tabelas, diagramas, código, imagens e vídeos. Corrija cortes, rolagem horizontal involuntária, legendas ou controles difíceis e deslocamentos de leitura. O conteúdo e as ações devem continuar alcançáveis no celular, por teclado e com movimento reduzido. Meça os recursos alterados; não gere mídia decorativa para preencher espaço.

4. **Aprimorar continuidade e leitura dos dados.** Confira os destinos canônicos e as razões dos 30 cursos que ainda não tinham URL individual por capítulo. Escolha um avanço que respeite as decisões editoriais vigentes. Valide retomada, mudança de sessão, ausência de dados e falhas de rede. Nas métricas, separe exposição, escolha, abertura e conclusão; inclua versão, denominador, exclusão de contas de teste e janela de observação. Só calcule D1/D7 quando a coorte tiver amadurecido; não afirme ganho causal com uma comparação simples de antes/depois.

5. **Publicar e fechar com evidência.** Execute os testes afetados e checks obrigatórios, consolide a documentação e use o publicador oficial para commit, push, merge e deploy. Confira o SHA da Vercel, a sentinela nova presente e a antiga ausente. Repita os percursos e confirme UUIDs reais da sessão de QA no banco. Compare cada problema inicial com o resultado e declare o alcance da amostra, regressões e limites. Gere outra sugestão de prompt com exatamente cinco waves novas, escolhidas a partir dessa vistoria.

## Formato de entrega

Entregue links da publicação, commit e PR; uma comparação objetiva entre diagnóstico e resultado; evidências visuais e de telemetria; testes executados; limitações relevantes; e um novo prompt de continuidade. Explique termos técnicos na primeira ocorrência. Informe somente resultados medidos e cite a origem dos números. Faça perguntas ao proprietário apenas quando faltar uma decisão essencial que o contexto não permita resolver.

Estrutura inspirada no [guia de prompt engineering](https://alexandrecaramaschi.com/educacao/prompt-engineering-avancado): papel, contexto delimitado, regras, tarefa e formato de saída, com critérios observáveis.
