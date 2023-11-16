Aluno: Murilo Carvalho Povoa da Silva
RA: 22.221.034-6
***
| CSU 007 | Aprovação de Agendamentos |
| ------------- | ------------- |
| Atores | Fornecedor |
| Sumário | Processo onde o fornecedor confirmará a liberação da máquina para o usuário. |
| Pré-Condições |  O usuário solicitante precisará ter realizado uma solicitação de agendamento através do NebulaTech.  |
| Pós-Condições |  O usuário irá realizar o pagamento do serviço.  |

## Fluxo Principal
<PRE>
1. Fornecedor recebe notificação da solicitação de agendamento de uma máquina.
2. Fornecedor irá verificar aprovar o pedido de agendamento.
3. Sistema irá notificar o usuário sobre aprovação do agendamento.
</PRE>

## Fluxo Alternativo
<PRE>
2.1 O Fornecedor rejeita a solicitação do usuário.
3.1 Sistema irá notificar o usuário sobre rejeição do agendamento.
3.2 O Sistema mostrará outras máquinas disponíveis para o usuário com base os filtros selecionados anteriormente.
</PRE>
