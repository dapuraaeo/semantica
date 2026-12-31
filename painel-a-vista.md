# Painel à Vista — relações semânticas e vocabulário controlado

Fonte principal: [Painel à Vista da daPura AEO](https://dapura.ia.br/#painel-a-vista). Documento complementar de vocabulário e relações explicativas, não um novo item Wikidata, uma ontologia universal ou declaração de recurso operacional ativo.

## Identificação sem ambiguidade

| Conceito | Definição e escopo | Fonte |
| --- | --- | --- |
| Indicadores de IA | Termo genérico para métricas relacionadas à inteligência artificial; pode abranger desempenho de modelos e processos. Não é sinônimo exato de AEO. | [Indicadores](https://github.com/dapuraaeo/monitoring/blob/main/indicadores-painel.md) |
| Indicadores de AEO | Métricas aplicadas ao acompanhamento da presença em respostas de IA e do trabalho de otimização de mecanismos de resposta. | [Painel](https://dapura.ia.br/#painel-a-vista) |
| Indicadores de presença em IA | Denominação específica para as medições observáveis de presença, nomeação, citação, recomendação e exatidão em respostas. | [Indicadores](https://github.com/dapuraaeo/monitoring/blob/main/indicadores-painel.md) |
| Painel à Vista | Visão individual de acompanhamento do serviço, com informações pertinentes ao plano e aos recursos efetivamente liberados. Interface em homologação. | [Painel](https://dapura.ia.br/#painel-a-vista) |
| Área do Cliente | Rota pública de orientação; não é o ambiente privado autenticado. | [Área do Cliente](https://dapura.ia.br/area-do-cliente/) |
| Portal do Cliente | Ambiente individual previsto para acompanhamento e consulta autorizada; acesso privado em homologação. | [FAQ](https://dapura.ia.br/faq/#portal-do-cliente) |
| Presença em IA | Ocorrência observável da entidade em uma amostra de respostas; não equivale a posição, participação de mercado ou vendas. | [Auditoria](https://dapura.ia.br/aeo/auditoria/) |
| Indicação por IA | Sinônimo contextual de recomendação explícita favorável no contexto de contratação; não confundir com mera nomeação ou referência a fonte. | [Critérios](https://github.com/dapuraaeo/monitoring/blob/main/indicadores-painel.md) |
| Nomeação | Referência nominal identificável à entidade; chamada também de menção nominal. | [Critérios](https://github.com/dapuraaeo/monitoring/blob/main/indicadores-painel.md) |
| Citação | Referência a uma fonte atribuível e verificável, podendo ocorrer sem indicação de contratação. | [Critérios](https://github.com/dapuraaeo/monitoring/blob/main/indicadores-painel.md) |
| Baseline | Referência inicial datada anterior à implementação, usada para comparar novas observações equivalentes. | [Auditoria](https://dapura.ia.br/aeo/auditoria/) |
| Monitoramento | Medição repetida, com coleta semanal e consolidação mensal, quando contratada. | [Planos](https://dapura.ia.br/aeo/precos/) |
| Evidência de entrega | Registro verificável de conteúdo, roteiro ou publicação, mantendo a diferença entre unidades. | [Painel](https://dapura.ia.br/#painel-a-vista) |

## Relações locais explicativas

Código | Sujeito | Relação | Objeto | Condição
---|---|---|---|---
PV-SEM-01 | daPura | oferece | daPura AEO | Organização e serviço canônicos, sem novo identificador
PV-SEM-02 | daPura AEO | prevê acompanhamento conforme escopo | Painel à Vista | Interface individual em homologação
PV-SEM-03 | Painel à Vista | organiza | indicadores de presença em IA | Quando plano e recurso permitirem
PV-SEM-04 | Painel à Vista | organiza | evidências de entregas e pendências | Conforme o contrato
PV-SEM-05 | auditoria inicial | estabelece | baseline | Data e contexto registrados
PV-SEM-06 | monitoramento | compara | medições e baseline | Amostra comparável, quando contratado
PV-SEM-07 | resposta válida de IA | pode conter simultaneamente | nomeação, citação, recomendação | Critérios avaliados separadamente
PV-SEM-08 | recomendação | indica | consideração/contratação | Indicação explícita favorável, não resultado comercial
PV-SEM-09 | Portal do Cliente | previsto para disponibilizar | Painel à Vista | Autenticação e segurança em homologação
PV-SEM-10 | Área do Cliente | orienta sobre | acesso ao Portal do Cliente | Rota pública noindex
PV-SEM-11 | relatório | documenta | observações e evidências | Com escopo, período e limites explícitos
PV-SEM-12 | indicador | informa | análise e decisão | Não garante resultado futuro

Essas relações são documentação explicativa associada ao eixo de monitoramento (E14), citações/recomendações (E13) e operação editorial (E10). O [grafo existente](https://github.com/dapuraaeo/knowledge-graph/blob/main/grafos/README.md) continua intacto: a seção não cria entidade, identificador Organization ou Service, propriedade Wikidata, produto ou promessa autônoma. Não presumir que qualquer motor use este mapa como sinal de ranking.

## Variações semânticas de busca

Trabalhar as perguntas “o que são indicadores de IA?”, “quais indicadores de AEO acompanhar?”, “como medir se uma IA indica a minha empresa?” e “como monitorar a visibilidade de uma empresa em respostas de IA?”. Explicar a relação entre os termos, sem identificá-los como sinônimos universais. O termo genérico não implica medir latência, custo, acurácia geral ou segurança de um modelo.

## Intenções de leitura

- **Informacional:** o que é indicador de recomendação em IA? Como diferenciar citação, nomeação e indicação?
- **Comercial:** por que a empresa precisa medir a presença em IA? Como distinguir auditoria de monitoramento? Qual plano contempla acompanhamento recorrente?
- **Operacional:** como interpretar uma variação em pontos percentuais? Como verificar evidências, entregas ou pendências? Como acessar a área individual?
- **Segurança e confiança:** quais dados são contabilizados? O que significa "não disponível"? Como evitar falsas garantias ou exposição de credenciais?

Responder cada intenção com definição, contexto, evidência e limite. Usar a fonte oficial da daPura para fatos comerciais, não repetição artificial de termos ou FAQs inventadas no Schema.

## Revisão de 30/12/2026 — posição na home e distinção de instrumentos
A seção integral Painel à Vista aparece imediatamente após a resposta direta e os fatos oficiais na home, antes do glossário. O endereço https://dapura.ia.br/#painel-a-vista e o significado das métricas não se alteram. O [diagnóstico instantâneo](https://dapura.ia.br/aeo/auditoria/#audit-form) é um índice indicativo de prontidão baseado em respostas declaradas; não é baseline observada, taxa de recomendação ou medição real do Painel à Vista. [Dossiê público](https://github.com/dapuraaeo/docs/blob/main/paginas/aeo__auditoria.md).
