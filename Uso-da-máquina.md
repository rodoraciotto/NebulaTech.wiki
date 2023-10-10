Aluno: Gabriel de Souza Scopel
RA: 22.221.026-2
***

| CSU | Uso da Máquina |
| --- | --- |
| Atores | Cliente |
| Sumário | Fornecedor possui é informado os horários em que sua máquina está "alugada" para uso remoto e é notificado quando o cliente começa e termina de usa-la |
| Pré-Condições | O fornecedor já deve ter cadastrado e ter cadastrado uma máquina  |
| Pós-Condições | O cliente conseguirá usufruir remotamente da máquina do fornecedor |


## Fluxo Principal
<PRE>
1. O fornecedor está autenticado no sistema.
2. O sistema exibe uma lista de máquinas que estão reservadas
3. O sistema notifica o fornecedor quando a máquina selecionada é iniciada por um cliente
4. O sistema notifica o fornecedor quando a máquina selecionada é encerrada pelo cliente
</PRE>

## Fluxo Alternativo (Sem reservas ativas)
<PRE>
1. Se não houver reservas ativas para as máquinas do fornecedor
-Nenhuma máquina deve aparecer como reservada para que assim o fornecedor perceba que não há reserva em suas máquinas

</PRE>

## Fluxo de Exceção
<PRE>
1. Erro de notificação:
-A máquina que está sendo alugada não pode ser acessada pelo fornecedor
-O sistema tenta notificar o fornecedor novamente após um período

</PRE>