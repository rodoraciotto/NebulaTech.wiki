Aluno: Rodrigo Moreira Doracaiotto  
RA: 22.221.022-1
***
| CSU 001 | Gerenciar agendamentos |
| ------------- | ------------- |
| Atores | Cliente |
| Sumário |  Cliente verifica agendamentos feitos, mas que ainda não fizeram o uso da máquina |
| Pré-Condições |  Cliente deve estar logado e ter feito algum agendamento |
| Pós-Condições | Os Agendamentos podem ser reagendados, sob aprovação do Fornecedor, e cancelados, sob aprovação da NebulaTech. Qualquer alteração será notificada aos Usuários |

## Fluxo Principal
<PRE>
1. O Cliente solicita a lista de agendamentos feitos, mas não fez o uso da máquina
2. O sistema apresenta uma lista das solicitações feitas, mas não concluidas, possuindo data do agendamento, máquina que será utilizada e informações adicionais.
3. O Cliente gerencia seus agendamentos
4. Fim do caso de uso

</PRE>
## Fluxo Alternativo 1 (Reagendar)
<PRE>
3.1 O cliente seleciona o agendamento qeu deseja reagendar
3.2 O sistema mostra os horários disponíveis para a máquina selecionada
3.3 O cliente informa a nova data e horário do agendamento
3.4 O sistema notifica o fornecedor sobre a alteração
3.5 O sistema notifica o cliente sobre a solicitação de reagendamento
3.6 Fim do caso de uso
</PRE>

## Fluxo Alternativo 2 (Cancelar agendamento)
<PRE>
3.1 O cliente seleciona o agendamento que deseja cancelar
3.2 O cliente informa o motivo do cancelamento
3.3 O sistema envia o pedido de cancelamento para a NebulaTech
3.4 O sistema informa o cliente sobre a solicitação do cancelamento
3.5 Fim do caso de uso
</PRE>

## Fluxo de Exceção
<PRE>

</PRE>