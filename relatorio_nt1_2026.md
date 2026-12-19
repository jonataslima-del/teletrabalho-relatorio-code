# Assistente do Relatório – complemento Scrum (NT 1/2026/SETIC-GQS)

Versão 1.0 – dezembro/2026 – mantido pela SETIC-GQS

Complemento do arquivo geral (https://raw.githubusercontent.com/jonataslima-del/teletrabalho-relatorio-code/main/relatorio_geral.md). Use nos Passos 4 a 6 quando o Plano citar a Nota Técnica nº 1/2026/SETIC-GQS – Scrum (SEI 78077549). Modelo de Relatório: SEI 79708634, em arquivo próprio (seção "Modelo do Relatório").

## Regras da Nota

- Unidade: User Story Points (USP); 1 USP = 1 ponto da meta.
- Meta: 30 USP por Sprint. Meta do mês = 30 × número de Sprints encerradas no mês. A Sprint é encerrada na data da Sprint Review.
- O Plano indica as Reviews previstas no mês. Mudança no calendário de Sprints deve ser registrada no Relatório, com a meta ajustada na mesma proporção.
- Só contam itens concluídos na Sprint que atendem à Definição de Pronto e têm os testes executados e registrados.
- Pontos de codificação vão para quem codificou; pontos de teste, para quem testou, conforme a divisão feita na Sprint Planning.
- Afastamento reconhecido pela Gestão de Pessoas: meta da Sprint afetada = 30 × dias úteis trabalhados na Sprint ÷ 10.

## Entregas com conector do Jira

Faça poucas consultas, sempre com a lista de campos explícita (nunca a visão completa, que traz todos os campos e gasta muito):

1. Sprints do mês: busque os itens do tipo "Sprint" do projeto do quadro (na CODE, projeto TIMESCODE), do time do Plano, com "Conclusão em" entre o 1º dia do mês anterior e o último dia do mês seguinte; as do mês de referência entram no Relatório e a anterior e a seguinte vão para a justificativa. A data de "Conclusão em" é a data da Review. Exemplo de JQL: `project = TIMESCODE AND issuetype = Sprint AND summary ~ "Vingadores" AND "Conclusão em" >= "2026-11-01" AND "Conclusão em" <= "2027-01-31"` (para o Relatório de dezembro/2026). Campos: summary, "Conclusão em", Sprint (para pegar o id da Sprint). Não liste todas as Sprints do quadro.
2. Itens do servidor: uma única busca `sprint in (<ids>) AND issuetype not in (Sprint, Subtarefa) AND statusCategory = Done AND ("Responsavel" = "<nome>" OR "Responsável pelo teste" = "<nome>")`, com os campos: summary, status, "Pontos da história", "Pontos de codificação", "Pontos de teste", "Responsavel", "Responsável pelo teste", "Relatório de teste", "Confirme o DoD". Se a busca pelo nome nos campos falhar, busque só por `sprint in (<ids>)` com esses mesmos campos e filtre pelo nome.
3. Pontos de codificação vão para quem está em "Responsavel"; pontos de teste, para quem está em "Responsável pelo teste".
4. Afastamento: conte só na Sprint em que os dias caem. Dias depois da Review da última Sprint do mês entram na Sprint seguinte e, portanto, no relatório do mês em que ela terminar.

## Entregas no caminho manual

Passe estas duas consultas para a pessoa rodar no Jira (Filtros > Busca avançada), trocando o prefixo da Sprint, o servidor e as datas. O prefixo da Sprint é a parte antes do "#" no nome das Sprints previstas no Plano (por exemplo, "Guardiões" em "Guardiões#176"), e não o nome completo do time:

1. Sprints do mês (o campo "Conclusão em" é a data da Review):
   `project = TIMESCODE AND issuetype = Sprint AND summary ~ "<prefixo da Sprint>" AND "Conclusão em" >= "<1º dia do mês anterior>" AND "Conclusão em" <= "<último dia do mês seguinte>" ORDER BY "Conclusão em"`
   A faixa vai do mês anterior ao seguinte de propósito: as Sprints com "Conclusão em" dentro do mês de referência entram no Relatório; a última antes e a primeira depois servem para a justificativa em "Informações adicionais". Peça: nome da Sprint, chave do item Sprint e "Conclusão em".
2. Itens do servidor nessas Sprints:
   `sprint in ("<Sprint 1>", "<Sprint 2>") AND issuetype not in (Sprint, Subtarefa) AND statusCategory = Done AND ("Responsavel" = "<nome>" OR "Responsável pelo teste" = "<nome>") ORDER BY key`
   Peça as colunas: chave; resumo; Sprint; Pontos da história; Pontos de codificação; Pontos de teste; Responsavel; Responsável pelo teste; Relatório de teste.

## Conferências próprias

Além das conferências do arquivo geral, aponte:

- item concluído sem registro de teste ou sem "Relatório de teste";
- item em que o servidor aparece como quem codificou e também como quem testou;
- pontos de codificação e de teste do mesmo item somando mais que a estimativa;
- Sprint com Review fora do mês ou diferente da prevista no Plano.

## Tabela de atividades no modelo

- Para cada Sprint, uma linha de título (cinza, ocupando a largura toda) com o nome da Sprint, a data da Review e o link do item Sprint no Jira.
- Abaixo, um item por linha: chave com link para o Jira e título; pontos do item; pontos de codificação do servidor; pontos de teste do servidor (use `&ndash;` quando não houver); link do "Relatório de teste" como evidência.
- No fim de cada Sprint, uma linha de subtotal (codificação, teste e soma em USP).
- Na última linha, o total do mês, somando os subtotais.

## Metas pactuadas x realizadas

- Meta prevista: "30 USP × [nº] Sprints encerradas no mês = [total] USP".
- Meta ajustada: sem ajuste, ou a conta de afastamento por Sprint afetada.

## Informações adicionais

Comece sempre explicando por que entraram aquelas Sprints: quantas foram consideradas e as datas das Reviews; a Sprint anterior que ficou de fora (Review no mês anterior) e a seguinte que também ficou de fora (Review no mês seguinte, onde será considerada). Depois, acrescente só o que aconteceu no mês e não tem campo próprio no Relatório, por exemplo: mudança no calendário das Sprints em relação ao Plano, item concluído que não pôde ser contado e por quê, ou outra ocorrência que a chefia precise saber. Não repita base legal, prazos nem regras de preenchimento. Não repita o que já está em outro campo.

## Modelo do Relatório (HTML para o SEI)

Use o modelo em arquivo próprio, que deve ser aberto só no Passo 6 (montar o HTML): https://raw.githubusercontent.com/jonataslima-del/teletrabalho-relatorio-code/main/modelo_relatorio_nt1_2026.md
