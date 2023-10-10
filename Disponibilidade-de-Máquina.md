Aluno: Gabriel de Souza Scopel
RA: 22.221.026-2
***
| CSU | Disponibilidade de Máquina|
| ------------- | ------------- |
| Atores | Fornecedor |
| Sumário | Fornecedor altera os horários disponíveis de sua máquina |
| Pré-Condições | O fornecedor já deve ser cadastrado no sistema e ter cadastrado uma máquina |
| Pós-Condições | Terá o horário de disponibilidade de sua máquina alterado |


## Fluxo Principal
<PRE>
1. O fornecedor seleciona a opção para editar os horários de disponibilidade de uma máquina cadastrada.
2. O sistema irá mostrar a disponibilidade atual da máquina cadastrada
3. O sistema permite que o fornecedor adicione, edite ou exclua horários de disponibilidade conforme necessário.
4. O fornecedor coloca os horários que ficarão disponíveis para agendamento na máquina
5. O sistema altera e salva a nova disponibilidade de máquina
6. O sistema notifica o fornecedor sobre a alteração da disponibilidade
</PRE>

## Fluxo Alternativo (Máquina sem Disponibilidade)
<PRE>
2.1 Caso a máquina tenha acabado de ser cadastrada ela não terá disponibilidade
2.2 O sistema informa que a máquina não tem disponibilidade pois é nova no sistema
2.3 O fornecedor coloca os horários que ficarão disponíveis para agendamento na máquina
2.4 O sistema altera e salva a nova disponibilidade de máquina
2.5 O sistema notifica o fornecedor sobre a alteração da disponibilidade
</PRE>

## Fluxo de Exceção
<PRE>
5.1 Caso a máquina tenha um agendamento marcado e o fornecedor editar a disponibilidade da máquina de tal forma que afete o agendamento marcado
5.2 O sistema deixará o agendamento marcado e não fará as modificações que afetam esse agendamento
5.3 O sistema avisa o fornecedor sobre aalteração parcial da disponibilidade, por já existir um agendamento feito naquele horário e data
</PRE>