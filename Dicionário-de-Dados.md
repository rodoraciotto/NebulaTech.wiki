# Dicionário de Dados

## Atores do Sistema

| Ator  | Descrição |
| ------------- | ------------- |
| Cliente | O cliente é uma pessoa que deseja agendar um horário para utilizar um computador remotamente. Ele pode selecionar a máquina e um horário disponível para utiliza-la, editar e cancelar esse agendamento. Além disso ele pode avaliar os serviços usados anteriormente |
| Fornecedor  | O fornecedor é o proprietário da máquina, responsável por cadastrar os dados pertinentes a máquina, como: configuração da cpu e agenda disponível. Ele também é capaz de avaliar os últimos clientes   |

## Casos de Uso

| Caso  | Processo | Ator | Descrição |
| ------------- | ------------- | ------------- | ------------- |
| CSU 001 | Cadastro | Cliente/Fornecedor | Os autores se cadastram na plataforma para que possam utilizar seus serviços |
| CSU 002 | Agendamento | Cliente | O cliente solicita as máquinas disponíveis e faz um agendamento da que mais lhe agrada |
| CSU 003 | Avalia Cliente  | Fornecedor  | O fornecedor avalia o cliente que utilizou sua máquina |
| CSU 004 | Pagamento  | Cliente | O cliente efetua o pagamento necessário para utilização da máquina |
| CSU 005 | Avaliação Máquina  | Cliente | O cliente da uma nota para a máquina que utilizou |
| CSU 006 | Disponibilidade da Máquina | Fornecedor | O fornecedor informa quais horários a máquina estará disponível para uso externo  |
| CSU 007 | Cancelar Agendamento | Cliente | Content Cell  |
| CSU 008 | Editar Agendamento  | Cliente | Content Cell  |

