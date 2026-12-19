# Assistente do Relatório – complemento Serviços (NT 4/2026/SETIC-GQS)

Versão 1.0 – dezembro/2026 – mantido pela SETIC-GQS

Complemento do arquivo geral (https://raw.githubusercontent.com/jonataslima-del/teletrabalho-relatorio-code/main/relatorio_geral.md). Use nos Passos 4 a 6 quando o Plano citar a Nota Técnica nº 4/2026/SETIC-GQS – Prestação de Serviços (SEI 79387267) e o Catálogo de Serviços Técnicos da CODE. Modelo de Relatório: SEI 79708832.

## Regras da Nota

- Unidade: Unidade de Serviço Técnico (UST); 1 UST = 1 ponto da meta. A UST é medida interna e não equivale a horas.
- Meta: 35 UST por mês, para todos os perfis (DevOps, Liderança Técnica, DBA, UI/UX, QA e Scrum Master).
- Cada serviço é uma subtarefa no Jira, vinculada ao serviço do Catálogo no projeto CST pelo link "Catálogo de serviço técnico". Pontuação = "Valor em UST" do serviço × quantidade (1 quando vazia).
- Vale a versão do Catálogo indicada no Plano até o fim dele.
- Só contam serviços concluídos, aceitos e com evidência. A subtarefa é concluída na data da entrega; é vedada a conclusão em lote no fim do período.
- Não pontuam: reuniões e eventos de rotina (salvo a facilitação de eventos Scrum pelo Scrum Master), etapas de serviço maior, retrabalho por falha da própria entrega, execuções automáticas repetidas e atividades de outras unidades não previstas no Catálogo para o perfil.
- Demanda fora do Catálogo: deve trazer a classificação feita pela chefia imediata.
- Afastamento reconhecido pela Gestão de Pessoas: meta = 35 × dias úteis trabalhados ÷ dias úteis do mês.

## Entregas com conector do Jira

1. Busque as subtarefas do servidor concluídas no mês que têm link do tipo "Catálogo de serviço técnico" com um serviço do projeto CST que tenha o componente do teletrabalho.
2. De cada serviço do CST, pegue o "Código" e o "Valor em UST". Da subtarefa, pegue a quantidade, a evidência, o aceite e o número do chamado no GLPI, quando houver.
3. Liste à parte as subtarefas concluídas no mês sem link com o CST: elas não pontuam até serem vinculadas.
4. Monte o link da consulta (JQL) usada, para servir de evidência.

## Dias úteis do mês

Para o cálculo de afastamento desta Nota, peça os dias úteis do mês; se a pessoa não souber, calcule de segunda a sexta e peça para confirmar feriados e pontos facultativos.

## Entregas no caminho manual

Peça estas colunas: chave da subtarefa; nº do chamado GLPI, quando houver; código do serviço no Catálogo; descrição do que foi feito; UST do serviço; quantidade; evidência (link, artefato ou documento); data de conclusão.

## Conferências próprias

Além das conferências do arquivo geral, aponte:

- subtarefa sem link com o CST, sem evidência ou sem aceite;
- muitas subtarefas concluídas no mesmo dia no fim do mês (conclusão em lote);
- código de serviço de grupo que não é do perfil do servidor nem compartilhado com ele;
- serviço que não pontua (lista acima);
- versão do Catálogo diferente da indicada no Plano.

## Tabela de atividades no modelo

Uma linha por serviço: chave da subtarefa (com o chamado GLPI, quando houver); código do Catálogo; serviço realizado; UST (valor × quantidade); evidência. Última linha: soma em UST.

## Metas pactuadas x realizadas

- Meta prevista: 35 UST.
- Meta ajustada: sem ajuste, ou a conta de afastamento.
