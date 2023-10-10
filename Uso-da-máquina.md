Aluno: Gabriel de Souza Scopel
RA: 22.221.026-2
***

| CSU | Uso da Máquina |
| :--: | :--: |
| Atores | Cliente |
| Sumário | O cliente irá realizar o uso de uma máquina agendada|
| Pré-Condições | O cliente deve estar cadastrado na plataforma, e ter solicitado um agendamento de uma máquina|
| Pós-Condições | O cliente avalia a máquina e o fornecedor recebe o pagamento |


## Fluxo Principal
<PRE>
1. O cliente acessa os seus agendamentos
2. O cliente clica para usar a máquina
3. O sistema notifica o fornecedor sobre o começo do uso da máquina agendada
4. O cliente usa a máquina até o horário final do seu agendamento
5. O cliente finaliza o uso da máquina
6. O sistema notifica o fornecedor do fim do uso da máquina
7. O sistema irá enviar o pagamento ao fornecedor da máquina
8. O sistema deixa a máquina disponível para o próximo agendamento 
</PRE>

## Fluxo Alternativo ()
<PRE>
4.1 Caso o cliente finalize o uso da máquina antes do horário final
4.2 O cliente finaliza o uso da máquina antes do horário final
4.3 O sistema notifica o fornecedor sobre o fim do uso da máquina 
4.4 O sistema irá enviar o pagamento ao fornecedor da máquina
4.5 O sistema deixa a máquina disponível para o próximo agendamento 

</PRE>

## Fluxo de Exceção
<PRE>
2.1 Caso o cliente tente acessar uma máquina em um horário diferente do agendamento
2.2 o sistema informará que a máquina ainda não está disponivel para uso, pois não chegou a data do agendamento
</PRE>