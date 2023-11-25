Aluno: Rodrigo Moreira Doraciotto  
RA: 22.221.022-1
***
| CSU 001 | Aprovação da Solicitação de Cancelamento |
| :---: | :---: |
| Atores | NebulaTech |
| Sumário | A NebulaTech aprova ou não uma solicitação de cancelamento |
| Pré-Condições | Um Cliente deve ter solicitado um cancelamento sobre algum agendamento |
| Pós-Condições | O Cliente não terá mais um agendamento marcado com a máquina, a data e horários que foram cancelados voltam a ficar disponível para novas solicitações de agendamentos. O sistema devolve uma parte do valor pago na solicitação|

## Fluxo Principal
<PRE>
1. A NebulaTech aprova o cancelamento do agendamento
2. O sistema notifica o usuário do cancelamento do agendamento
3. O sistema cancela o agendamento marcado
4. O sistema altera a disponibilidade da máquina, possibilitando a solicitação de um agendamento no horário cancelado
5. O sistema notifica o fornecedor do cancelamento do agendamento
6. O sistema ressarce uma parte do pagamento feito ao cliente
7. Fim do Caso de uso
</PRE>
## Fluxo Alternativo (Pedido de cancelamento negado)
<PRE>
1.1 A NebulaTech nega o cancelamento do agendamento
1.2 O sistema notifica o usuário sobre o não cancelamento do agendamento
1.3 O sistema mantém o agendamento marcado
1.4 Fim do Caso de uso
</PRE>
## Fluxo de Exceção
<PRE>

</PRE>