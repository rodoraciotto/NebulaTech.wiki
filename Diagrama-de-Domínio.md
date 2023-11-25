Gabriel de Souza Scopel     RA: 22.221.026-2

Murilo Carvalho Povoa     RA: 22.221.034-6 

Rodrigo Moreira Doraciotto     RA: 22.221.022-1

![](https://github.com/rodoraciotto/NebulaTech/blob/main/images/dom.png)

# Dicionário do Domínio

### Classe Usuário
A Classe Usuário é responsável por armazenar as informações de cada usuário.
| Atributos | Descrição |
| :---: | :---: |
| Nome | Nome do usuário |
| CPF | CPF cadastrado do usuário |
| Email | Email cadastrado do usuário |
| Telefone | Telefone cadastrado do usuário |
| Qtd_Máquinas| Quantidade de máquinas que o fornecedor cadastrou |

### Classe Máquinas
A Classe Máquinas é responsável por armazenar as informações das máquinas cadastradas pelos fornecedores.
| Atributos | Descrição |
| :---: | :---: |
| Config_Hardware| Especificações técnicas dos computadores |
| Valor | Preço do aluguel associado a cada máquina |
| Avaliação | Nota de avaliação associada a cada máquina |

### Classe Disponibilidade
A Classe Disponibilidade é responsável por armazenar as informações das disponibilidades das máquinas anunciadas.
| Atributos | Descrição |
| :---: | :---: |
| Data | Data disponível para aluguel |
| Horário | Quantidade de horas disponíveis para aluguel |

### Classe Agendamento
A Classe Agendamento é responsável por armazenar as informações dos agendamentos das máquinas selecionadas.
| Atributos | Descrição |
| :---: | :---: |
| Status | Possíveis status das máquinas selecionadas |
| Preço | Valor calculado com base a quantidade de horas agendada |

### Forma de Pagamento
A Classe Forma de Pagamento é responsável por armazenar as informações da forma de pagamento escolhida pelos usuários.
| Atributos | Descrição |
| :---: | :---: |
| Número do cartão | Número do cartão do usuário |
| Validade | Validade do cartão do usuário |
| Código de segurança | CVV do cartão do usuário |
| Bandeira | Bandeira do cartão do usuário |

### Classe Dados Bancários
A Classe Dados Bancários é responsável por armazenar as informações dos dados bancários de cada usuário.
| Atributos | Descrição |
| :---: | :---: |
| Agência | Agência bancária da conta dos usuário |
| Conta | Conta bancária dos usuários |
| Banco | Banco que os usuários utilizam |

### Classe Pagamento
A Classe Pagamento é responsável por armazenar as informações do pagamento das máquinas agendadas.
| Atributos | Descrição |
| :---: | :---: |
| Nota Fiscal | Nota Fiscal eletrônica do serviço |
| Data_Pagamento | Data em que o pagamento foi efetuado |
| Status | Status dos pagamento |


### Classe Ressarcimento
A Classe Ressarcimento é responsável por armazenar as informações sobre o ressarcimento de um agendamento.
| Atributos | Descrição |
| :---: | :---: |
| StatusRessarcimento | Status do ressarcimento |
| Data_Estorno | Data em que o estorno foi efetuado |
| Valor_Ressarcido | Parte do valor pago pelo agendamento |