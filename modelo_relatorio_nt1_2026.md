# Modelo do Relatório – NT 1/2026/SETIC-GQS (HTML para o SEI)

Versão 1.0 – dezembro/2026 – mantido pela SETIC-GQS

Use exatamente este HTML como base. É a área editável do documento SEI 79708634: o cabeçalho, o título "Relatório", as assinaturas e o rodapé o SEI gera sozinho.

- Apague o parágrafo "Modelo para servidores que atuam como desenvolvedores..." (é orientação do modelo).
- Troque só os campos entre colchetes e os "xx/xx/xxxx"; mantenha tags, classes, estilos e tabelas.
- Assinaturas: preencha sempre a identificação, com nome em negrito, cargo e unidade no parágrafo "Tabela_Texto_Centralizado". O servidor vem do Plano; a aprovação, de quem a pessoa informou no Passo 2. Só a assinatura é feita no SEI. Mantenha a linha em branco antes do "APROVO".
- Repita a linha de Sprint quantas vezes for preciso; apague as que sobrarem.
- Acentos e símbolos vão como entidades HTML (`&eacute;`, `&ccedil;`, `&ordm;`...), para não quebrar com a codificação do SEI. Use entidades também nos dados que inserir.
- Links do SEI: mantenha as âncoras exatamente como estão, com href.
- Links externos (quadro e consultas do Jira) vão sempre como `<a href="..." target="_blank">endereço</a>`, nunca como texto solto. O Plano e o processo do servidor entram no mesmo formato, com o id interno do documento quando o HTML do Plano trouxer; se não trouxer, escreva só o número SEI.

```html
<table align="center" border="1" cellpadding="4" cellspacing="0" style="border-collapse:collapse;width:100%;margin-left:auto;margin-right:auto">
	<tbody>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Unidade</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[NOME DA UNIDADE POR EXTENSO]</strong> ([SETIC-SIGLA DA UNIDADE])</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Chefe da Unidade</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[NOME DA CHEFIA IMEDIATA DO SERVIDOR EM TRABALHO REMOTO]</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Servidor(a)</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[NOME COMPLETO DO SERVIDOR EM TRABALHO REMOTO]</strong></p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Processo SEI</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[inserir ID com link SEI]</p>
			</td>
		</tr>
	</tbody>
</table>

<p class="Item_Nivel1">REFER&Ecirc;NCIAS</p>

<table align="center" border="1" cellpadding="4" cellspacing="0" style="border-collapse:collapse;width:100%;margin-left:auto;margin-right:auto">
	<tbody>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Per&iacute;odo (mensal)</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">xx/xx/xxxx a xx/xx/xxxx</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Plano de refer&ecirc;ncia</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">Plano de Trabalho SEI n&ordm; [inserir ID com link SEI]</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Metodologia</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">Nota T&eacute;cnica n&ordm; 1/2026/SETIC-GQS (SEI n&ordm; <span contenteditable="false" style="text-indent:0;"><a class="ancora_sei" id="lnkSei81058367" href="https://sei.sistemas.ro.gov.br/sei/controlador.php?acao=protocolo_visualizar&amp;id_protocolo=81058367&amp;id_procedimento_atual=43435893&amp;infra_sistema=100000100&amp;infra_unidade_atual=110003617&amp;infra_hash=fe73df31b696a23eb2a869d6beeb9537a77bebbae52ab38a83715c26b222eb48d25353a46e0fa0b160a7ce33d68f41d5c52ef024291aba4f71046af12ac3522ee13d4a7eee18d1ff37b01d07307cc5aaca82667192bb487ae29ca5e4ee5646a3" target="_blank" style="text-indent:0;">78077549</a></span>) &ndash; Scrum; unidade de medida: User Story Points (USP), 1 USP = 1 ponto.</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Links importantes</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">Quadro no Jira: [link completo do quadro, do Plano, como &lt;a href&gt;]</p>
			</td>
		</tr>
	</tbody>
</table>

<p class="Item_Nivel1">ATIVIDADES REALIZADAS NO M&Ecirc;S DE REFER&Ecirc;NCIA (POR SPRINT)</p>

<table align="center" border="1" cellpadding="4" cellspacing="0" style="border-collapse:collapse;width:100%;margin-left:auto;margin-right:auto">
	<tbody>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Item conclu&iacute;do (chave e t&iacute;tulo no Jira)</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:11%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Pontos do item</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:12%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Pontos de codifica&ccedil;&atilde;o</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:11%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Pontos de teste</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:14%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Evid&ecirc;ncia</strong></p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;background-color:#f2f2f2" colspan="5">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Sprint [nome] &ndash; Review em [dd/mm/aaaa] &ndash; [link do item Sprint no Jira]</strong></p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[CHAVE] &ndash; [t&iacute;tulo do item]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[link do relat&oacute;rio de teste]</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[CHAVE] &ndash; [t&iacute;tulo do item]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[link do relat&oacute;rio de teste]</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Subtotal [nome]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">&nbsp;</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx] USP</strong></p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;background-color:#f2f2f2" colspan="5">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Sprint [nome] &ndash; Review em [dd/mm/aaaa] &ndash; [link do item Sprint no Jira]</strong></p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[CHAVE] &ndash; [t&iacute;tulo do item]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[xx]</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[link do relat&oacute;rio de teste]</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Subtotal [nome]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">&nbsp;</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx] USP</strong></p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Total do m&ecirc;s</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">&nbsp;</p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx]</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>[xx] USP</strong></p>
			</td>
		</tr>
	</tbody>
</table>

<p class="Texto_Justificado">Obs.: somente s&atilde;o contabilizados os itens conclu&iacute;dos na Sprint; o item n&atilde;o conclu&iacute;do &eacute; pontuado na Sprint em que for conclu&iacute;do (NT n&ordm; 1/2026/SETIC-GQS, se&ccedil;&atilde;o 5.2).</p>

<p class="Item_Nivel1">METAS PACTUADAS X REALIZADAS</p>

<table align="center" border="1" cellpadding="4" cellspacing="0" style="border-collapse:collapse;width:100%;margin-left:auto;margin-right:auto">
	<tbody>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Meta prevista para o m&ecirc;s</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">30 USP &times; [n&ordm;] Sprints encerradas no m&ecirc;s = [60] USP</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Afastamentos no per&iacute;odo</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[informar f&eacute;rias, licen&ccedil;as ou outros afastamentos legais reconhecidos pela Ger&ecirc;ncia de Gest&atilde;o de Pessoas, com as datas; ou: n&atilde;o houve]</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Meta ajustada</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[meta sem ajuste] ou: 30 &times; dias &uacute;teis trabalhados &divide; 10, por Sprint afetada (NT n&ordm; 1/2026/SETIC-GQS, se&ccedil;&atilde;o 5.2, IV)</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Pontos realizados</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">[soma da se&ccedil;&atilde;o 2]</p>
			</td>
		</tr>
		<tr>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle;width:28%">
			<p class="Tabela_Texto_Alinhado_Esquerda"><strong>Desempenho em rela&ccedil;&atilde;o &agrave; meta</strong></p>
			</td>
			<td style="border:1px solid #000;padding:4px;vertical-align:middle">
			<p class="Tabela_Texto_Alinhado_Esquerda">Percentual da meta cumprida: [xx]% ([xx] pontos [acima/abaixo] da meta).<br>
			[Justificar o n&atilde;o atingimento da meta, quando for o caso.]</p>
			</td>
		</tr>
	</tbody>
</table>

<p class="Item_Nivel1">INFORMA&Ccedil;&Otilde;ES ADICIONAIS</p>

<p class="Texto_Justificado">[Sprints consideradas no m&ecirc;s e datas das Reviews; Sprint anterior e Sprint seguinte que ficaram de fora, com o motivo; demais informa&ccedil;&otilde;es do m&ecirc;s que n&atilde;o t&ecirc;m campo pr&oacute;prio.]</p>

<p class="Texto_Justificado_Recuo_Primeira_Linha">DECLARO que as informa&ccedil;&otilde;es aqui apresentadas s&atilde;o verdadeiras e corretas.</p>

<p class="Texto_Alinhado_Direita">Porto Velho/RO, data e hora do sistema.</p>

<p class="Tabela_Texto_Centralizado"><strong>[NOME DO SERVIDOR]</strong><br>
[Cargo]<br>
[SETIC-sigla da unidade]</p>

<p class="Texto_Justificado">&nbsp;</p>

<p class="Texto_Justificado_Recuo_Primeira_Linha">APROVO o Relat&oacute;rio de Atividades nos termos apresentados.</p>

<p class="Texto_Justificado_Recuo_Primeira_Linha">DECLARO que supervisionei a realiza&ccedil;&atilde;o das atividades durante todo o per&iacute;odo, bem como monitorei o cumprimento dos requisitos materiais para a entrada ou perman&ecirc;ncia do servidor em regime de trabalho remoto, incluindo as metas pactuadas e o comprometimento do servidor com as entregas.</p>

<p class="Texto_Alinhado_Direita">Porto Velho/RO, data e hora do sistema.</p>

<p class="Tabela_Texto_Centralizado"><strong>[NOME DO CHEFE DA UNIDADE]</strong><br>
[Cargo]<br>
[SETIC-sigla da unidade]</p>
```
