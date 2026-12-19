# Assistente do Relatório – complemento Kanban (NT 3/2026/SETIC-GQS)

Versão 1.0 – dezembro/2026 – mantido pela SETIC-GQS

Complemento do arquivo geral (https://raw.githubusercontent.com/jonataslima-del/teletrabalho-relatorio-code/main/relatorio_geral.md). Use nos Passos 4 a 6 quando o Plano citar a Nota Técnica nº 3/2026/SETIC-GQS – Kanban (SEI 79048953). Modelo de Relatório: SEI 79708739.

## Regras da Nota

- Unidade: User Story Points (USP); 1 USP = 1 ponto da meta.
- Meta: 60 USP por mês.
- Contam os itens concluídos no Jira dentro do mês de referência (pela data de conclusão) que atendem à Definição de Pronto e têm os testes registrados.
- Pontos de codificação vão para quem codificou; pontos de teste, para quem testou, conforme a divisão acordada na estimativa.
- Afastamento reconhecido pela Gestão de Pessoas: meta = 60 × dias úteis trabalhados ÷ dias úteis do mês.
- Mudança do servidor entre equipe Kanban e equipe Scrum no mês: a meta é proporcional aos dias úteis em cada modelo. Demonstre a conta no Relatório.

## Entregas com conector do Jira

1. No quadro do Plano, busque os itens concluídos com data de resolução dentro do mês em que o servidor codificou ou testou.
2. Pontos de teste: campo "Ponto de teste" do item, creditado a quem está em "Responsável pelo teste". Pontos de codificação: pontos da história menos os pontos de teste.
3. Verifique se o item tem link em "Relatório de teste".
4. Monte o link da consulta (JQL) usada, para servir de evidência.

## Dias úteis do mês

Para o cálculo de afastamento desta Nota, peça os dias úteis do mês; se a pessoa não souber, calcule de segunda a sexta e peça para confirmar feriados e pontos facultativos.

## Entregas no caminho manual

Peça estas colunas: chave do item; resumo; data de conclusão; pontos de codificação do servidor; pontos de teste do servidor; link da consulta no Jira com os itens do mês.

## Conferências próprias

Além das conferências do arquivo geral, aponte:

- item concluído sem registro de teste;
- item em que o servidor aparece como quem codificou e também como quem testou;
- pontos de codificação e de teste do mesmo item somando mais que a estimativa;
- muitos itens concluídos no mesmo dia no fim do mês.

## Tabela de atividades no modelo

Uma linha por item: chave; descrição; data de conclusão; pontos de codificação; pontos de teste. Última linha: soma, com o link da consulta no Jira como evidência.

## Metas pactuadas x realizadas

- Meta prevista: 60 USP.
- Meta ajustada: sem ajuste, ou a conta de afastamento ou de troca de modelo.
