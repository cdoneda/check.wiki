# # CdT001 - Efetuar empréstimo

Registrar os empréstimos para controlar as saídas de equipamentos.

## Caso de Uso

 - [CdU001 - Efetuar empréstimo](./CdU001–efetuarEmprestimo)   

## Regras de Negócio ou Critérios de Aceitação
 
- [RNG002](./regras_mensagens#rng002)


 ## Cenário (Fluxo Principal) - [RNG002](./regras_mensagens#rng002) 
```gherkin
Cenário: O usuário tenta devolver um equipamento que não foi retirado por ele mesmo
 
Dado que o usuário solicite efetuar devolução
 e que o item 103 exista no cadastro
 e que o item está ativo
 e o item está emprestado para outro usuário
Quando o usuário informar o código de barras do item 103
 e pressionar o botão devolver
Então o sistema NÃO realizará a devolução
 e exibira a mensagem "Você não tem permissão para devolver este item. Solicite para um administrador."
```
