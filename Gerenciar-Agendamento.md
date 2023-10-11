Aluno: Rodrigo Moreira Doraciotto  
RA: 22.221.022-1
***
| CSU 001 | Gerenciar agendamentos |
| :--: | :--: |
| Atores | Cliente |
| Sumário |  Processo de um Cliente verificar agendamentos feitos |
| Pré-Condições |  Cliente deve estar logado e ter feito alguma solicitação de agendamento que ainda não foi realizada |
| Pós-Condições | Os Agendamentos podem ser reagendados, sob aprovação do Fornecedor, e cancelados, sob aprovação da NebulaTech. Qualquer alteração será notificada aos Usuários |

## Fluxo Principal
<PRE>
1. O Cliente acessa opção de "Agendamento" no sistema do aplicativo.
2. O Sistema apresenta uma lista das solicitações feitas, mas não concluidas, possuindo data e horário do agendamento, máquina que será utilizada e informações da mesma.
3. O Sistema permite que o cliente cancela e reagende um agendamento, e também faça uso da máquina nas opções.
4. Fim do caso de uso

</PRE>
## Fluxo Alternativo
<PRE>
</PRE>
## Fluxo de Exceção
<PRE>
2.1 Se ele não tiver agendado nenhuma máquina, o sistema irá avisar que ele não possui agendamentos para serem gerenciados
</PRE>