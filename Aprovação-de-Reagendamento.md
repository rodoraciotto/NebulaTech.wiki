Aluno: Rodrigo Moreira Doracaiotto  
RA: 22.221.022-1
***
| CSU 003 | Aprovação de Reagendamento |
| :---: | :---: |
| Atores | Fornecedor |
| Sumário | Fornecedor aprova ou não uma solicitação de reagendamento |
| Pré-Condições | Fornecedor deve estar cadastrado na plataforma e um cliente fez uma solicitação de reagemento de uma máquina do fornecedor |
| Pós-Condições | O Cliente terá o agendamento marcado com o novo horário, e o antigo horário ficará disponível para novos agendamentos |

## Fluxo Principal
<PRE>
1. O fornecedor recebe o pedido de reagendamento de um máquina
2. O fornecedor aprova a nova data de agendamento
3. O sistema notifica o cliente sobre a aprovação do reagendamento
4. O sistema altera o agendamento para a nova data e horário informado
5. O sistema altera a disponibilidade da máquina possibilitando a solicitação de um agendamento no antigo horário
6. Fim do caso de uso
</PRE>
## Fluxo Alternativo (Fornecedor nega o Reagendamento)
<PRE>
1.1 O fornecedor nega o novo agendamento
1.2 O sistema notifica o cliente sobre a a negação do reagendamento
1.3 O sistema mantém o agendamento na data e horário antigo
1.4 Fim do caso de uso
</PRE>
## Fluxo de Exceção
<PRE>

</PRE>