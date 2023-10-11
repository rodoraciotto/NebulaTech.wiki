| CSU 002 | Solicitação |
| ------------- | ------------- |
| Atores | Cliente |
| Sumário | Processo onde o cliente solicita máquina  |
| Pré-Condições | Cliente deve ter acesso a uma conta e os fornecedores precisam ter cadastrados todas as máquinas disponíveis para uso. |
| Pós-Condições | Após a solicitação do cliente ser aceita pelo fornecedor, o sistema precisará fornecer o acesso da máquina escolhida para o cliente poder utiliza-la, ele conseguirá ter acesso completo a máquina, somente pelo período contratado. |

## Fluxo Principal
<PRE>
1. O usuário deve acessar o NebulaTech buscando alugar um computador.
2. O usuário entra na tela de solicitação de máquinas para selecionar um computador disponível, de acordo com as especificações de hardware.
3. O sistema enviará uma notificação ao fornecedor da máquina informando a solicitação de um usuário.
4. Com o aceite do fornecedor, o sistema solicita o pagamento do cliente.
5. O sistema registra o pagamento.
6. O usuário solicitante conseguirá utilizar o computador seleciondado pelo tempo contratado.
</PRE>

## Fluxo Alternativo
<PRE>
</PRE>

## Fluxo de Exceção
<PRE>
4.1 O Fornecedor rejeita a solicitação do cliente, sendo assim, o cliente precisará escolher outra máquina para solicitar.
</PRE>
