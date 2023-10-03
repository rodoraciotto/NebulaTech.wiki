## Atores do Sistema

| Ator  | Descrição |
| ------------- | ------------- |
| Cliente | O cliente é uma pessoa que deseja agendar um horário para utilizar um computador remotamente. Ele pode selecionar a máquina e um horário disponível para utiliza-la, editar e cancelar esse agendamento. Além disso ele pode avaliar os serviços usados anteriormente |
| Fornecedor  | O fornecedor é o proprietário da máquina, responsável por cadastrar os dados pertinentes a máquina, como: configuração da cpu e agenda disponível. Ele também é capaz de avaliar os últimos clientes   |

## Casos de Uso

| Caso  | Processo | Ator | Descrição |
| ------------- | ------------- | ------------- | ------------- |
| CSU 001 | Cadastro | Cliente/Fornecedor | Os autores se cadastram na plataforma para que possam utilizar seus serviços |
| CSU 002 | Solicitação | Cliente | O cliente solicita as máquinas disponíveis em uma determinada data e horário para que possa ser utilizada |
| CSU 003 | Avalia Cliente  | Fornecedor  | O fornecedor avalia o cliente que utilizou sua máquina |
| CSU 004 | Edição de Máquina  | Fornecedor | O Fornecedor edita as configurações de máquinas já cadastradas |
| CSU 005 | Avaliação Máquina  | Cliente | O cliente da uma nota para a máquina que utilizou |
| CSU 006 | Disponibilidade da Máquina | Fornecedor | O fornecedor informa quais horários a máquina estará disponível para uso externo |
| CSU 007 | Cadastrar Máquina | Fornecedor | O Fornecedor cadastra uma máquina que poderá ser solicitada por um usuário |
| CSU 008 | Cancelar Agendamento  | Cliente | O cliente pode pedir um cancelamento de agendamento feito previamente, no qual a será avaliado e, caso seja efetuado o cancelamento, o cliente será ressarcido |
| CSU 009 | Editar Agendamento  | Cliente | O cliente pode editar um agendamento feito previamente, no qual o fornecedor deverá concordar com a edição |

