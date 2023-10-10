Aluno: Gabriel de Souza Scopel
RA: 22.221.026-2
***
| CSU | Disponibilidade de Máquina|
| ------------- | ------------- |
| Atores | Fornecedor |
| Sumário | Fornecedor altera os horários disponíveis de sua máquina |
| Pré-Condições | O fornecedor já deve ter cadastrado e ter cadastrado uma máquina |
| Pós-Condições | Terá o horário alterado de disponibilidade de sua máquina alterado |



## Fluxo Principal
<PRE>
1. O fornecedor está autenticado no sistema.
2. O fornecedor tem pelo menos uma máquina registrada no sistema.
3. Existem horários de disponibilidade previamente configurados para a máquina.
</PRE>

## Fluxo Alternativo (Erro)
<PRE>
1. O fornecedor seleciona a opção para editar os horários de disponibilidade.

2. O sistema permite que o fornecedor adicione, edite ou exclua horários de disponibilidade conforme necessário.

3. O fornecedor pode especificar os seguintes detalhes para cada horário de disponibilidade:

Data e hora de início.
Data e hora de término.

4.Se o fornecedor tentar editar um horário de disponibilidade que entra em conflito com outro horário existente:

- O sistema não permite que seja possível passar para o próximo passo
- Fica disponível apenas a janela já apresentada para que o fornecedor insera dados válidos
</PRE>

## Fluxo de Exceção
<PRE>
1.Após fazer as edições desejadas, o fornecedor salva as alterações.
2.Fluxo de Exceções: Se ocorrerem erros de validação ao inserir informações, como formatos de data e hora inválidos ou campos obrigatórios em branco:
- O sistema não permite que as alterações sejam salvas (dessa forma informando que há algum tipo de incongruência nas informações fornecidas) até que os problemas sejam corrigidos.
- O fornecedor deve corrigir os erros de validação antes de prosseguir.
</PRE>