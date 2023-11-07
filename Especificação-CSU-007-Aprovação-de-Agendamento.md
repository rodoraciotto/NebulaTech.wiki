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
1. NebulaTech enviará uma notificação ao fornecedor referente a uma solicitação de agendamento
2. Fornecedor irá verificar o pedido do usuário do solicitante e poderá confirmar ou negar o pedido de agendamento.
3. Confirmando a solicitação, o usuário solicitante será levado a tela de pagamento.
</PRE>

## Fluxo Alternativo
<PRE>
</PRE>

## Fluxo de Exceção
<PRE>
2.1 O Fornecedor rejeita a solicitação do cliente, sendo assim, o cliente precisará escolher outra máquina para solicitar.
</PRE>