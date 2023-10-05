Aluno: Rodrigo Moreira Doracaiotto  
RA: 22.221.022-1
***
| CSU 001 | Gerenciar agendamentos |
| :--: | :--: |
| Atores | Cliente |
| Sumário |  Processo de um Cliente verificar agendamentos feitos |
| Pré-Condições |  Cliente deve estar logado e ter feito alguma solicitação que ainda não foi concluida |
| Pós-Condições | Os Agendamentos podem ser reagendados, sob aprovação do Fornecedor, e cancelados, sob aprovação da NebulaTech. Qualquer alteração será notificada aos Usuários |

## Fluxo Principal
<PRE>
1. O Cliente acessa opção de "Agendamento" no sistema do aplicativo.
2. O Sistema apresenta uma lista das solicitações feitas, mas não concluidas, possuindo data e horário do agendamento, máquian que será utilizada e informações da mesma.
3. O Sistema permite que o cliente cancela ou reagende a solicitação nas opções.
4. Caso o Cliente queira reagendar a solicitação, ele deverá clicar no ícone de lápis do agendamento
5. O Sistema verificará a disponibilidade da máquina para o cliente escolher uma nova data e um novo horário, o novo agendamento precisa ser confirmado pelo Fornecedor da máquina.
6. Caso o Cliente queira cancelar um agendamento, ele deverá clicar no icone "x" do agendamento
7. O Cliente informa o motivo do cancelamento, com isso o sistema deverá verificar o pedido de cancelamento. 

</PRE>
## Fluxo Alternativo
<PRE>
5.1 Caso o Fornecedor confirme a nova data e horário, o sistema irá remarcar a solicitação com a nova data e a data anterior ficará disponível novamente. Os usuários são notificados após a alteração do agendamento via aplicativo e e-mail
5.2 Caso o Fornecedor não aceite o reagendamento, o sistema irá manter a data e horário iniciais e notificará o Cliente sobre a não alteração do agendamento

7.1 Caso o Sistema confirme o pedido de cancelamento, o agendamento será desfeito e os usuários serão notificados sobre o cancelamento. E o Cliente receberá um reembolso
7.2 Caso o sistema negue o pedido de cancelamento, o agendamento não será desfeito e o Cliente será notificado sobre o negação do cancelamento

</PRE>
## Fluxo de Exceção
<PRE>
</PRE>