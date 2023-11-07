Aluno: Murilo Carvalho Povoa da Silva
RA: 22.221.034-6
***
| CSU 006 | Solicitação de Agendamento |
| ------------- | ------------- |
| Atores | Cliente e Fornecedor||
| Sumário | Processo onde o cliente solicita o agendamento da máquina  selecionada|
| Pré-Condições | Cliente deve ter acesso a uma conta e os fornecedores precisam ter cadastrados todas as máquinas disponíveis para uso. |
| Pós-Condições | Após a solicitação do cliente ser aceita pelo fornecedor, o sistema precisará fornecer o acesso da máquina escolhida para o cliente poder utiliza-la, ele conseguirá ter acesso completo a máquina, somente pelo período contratado. |

## Fluxo Principal
<PRE>
1. O usuário deve acessar o NebulaTech buscando alugar um computador.
2. O usuário entra na tela de solicitação de máquinas para selecionar um computador disponível, de acordo com as especificações de hardware.
3. O usuário selecionará o período que pretende utilizar a máquina selecionada.
4. O sistema enviará uma notificação ao fornecedor da máquina informando a solicitação do usuário.
5. Com o aceite do fornecedor, o sistema solicita o pagamento do cliente.
6. O sistema registra o pagamento.
7. O usuário solicitante conseguirá utilizar o computador selecionado pelo tempo contratado.
</PRE>

## Fluxo Alternativo
<PRE>
</PRE>

## Fluxo de Exceção
<PRE>
4.1 O Fornecedor rejeita a solicitação do cliente, sendo assim, o cliente precisará escolher outra máquina para solicitar.
</PRE>
