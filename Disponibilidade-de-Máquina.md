Aluno: Gabriel de Souza Scopel
RA: 22.221.026-2
***
| CSU 004 | Disponibilidade de Máquina|
| :--: | :--: |
| Atores | Fornecedor |
| Sumário | Fornecedor altera os horários disponíveis de sua máquina |
| Pré-Condições | O fornecedor já deve ser cadastrado no sistema e ter cadastrado uma máquina |
| Pós-Condições | Terá o horário de disponibilidade de sua máquina alterado |


## Fluxo Principal
<PRE>
1. O fornecedor solicita a editação dos horários de disponibilidade de uma máquina cadastrada.
2. O sistema irá mostrar a disponibilidade atual da máquina cadastrada
3. O fornecedor coloca os horáriose datas que ficarão disponíveis para agendamento na máquina
4. O sistema altera e salva a nova disponibilidade de máquina
5. O sistema notifica o fornecedor sobre a alteração da disponibilidade
</PRE>

## Fluxo Alternativo
<PRE>

</PRE>

## Fluxo de Exceção
<PRE> 
Caso a máquina tenha um agendamento marcado e o fornecedor editar a disponibilidade da máquina de tal forma que afete o agendamento marcado
4.1 O sistema deixará o agendamento marcado e não fará as modificações que afetam esse agendamento
4.1 O sistema avisa o fornecedor sobre a alteração parcial da disponibilidade, por já existir um agendamento feito naquele horário e data
</PRE>