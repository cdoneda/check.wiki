# # CdT001 - Efetuar empréstimo

Registrar os empréstimos para controlar as saídas de equipamentos.

## Caso de Uso

 - [CdU001 - Efetuar empréstimo](./CdU001–efetuarEmprestimo)   

## Regras de Negócio ou Critérios de Aceitação
 
- [RNG001](./regras_mensagens#rng001)
- [RNG003](./regras_mensagens#rng003)
- [RNG004](./regras_mensagens#rng004)
- [RNG005](./regras_mensagens#rng005)

 
 ## Cenário 1 (Fluxo Principal) - [RNG001](./regras_mensagens#rng001) [RNG003](./regras_mensagens#rng003) [RNG005](./regras_mensagens#rng005)
```gherkin
Cenário: O usuário faz um empréstimo com sucesso
 
Dado que o usuário solicite efetuar empréstimo
 e que o item 103 exista no cadastro
 e que o item está ativo
 e que o item não está emprestado para nenhum usuário
Quando o usuário informar o código de barras do item 103
 e pressionar o botão adicionar
Então o sistema realizará o empréstimo
 e apresentará os detalhes do item
 e exibe na listagem de item emprestados o item recém adicionado
```

 ## Cenário 2 (Fluxo Principal) - [RNG004](./regras_mensagens#rng004) 
```gherkin
Cenário: O usuário tenta fazer do empréstimo do mesmo item mais de uma vez
 
Dado que o usuário solicite efetuar empréstimo
 e que o item 100 exista no cadastro
 e que o item está ativo
 e que o item já está emprestado para o usuário logado
Quando o usuário informar o código de barras do item 100
 e pressionar o botão adicionar
Então o sistema NÃO realizará o empréstimo
 e exibira a mensagem "Você já retirou este item."
 e não irá duplicar o item a listagem de empréstimos
```


 ## Cenário 3 (Fluxo Principal) - [RNG005](./regras_mensagens#rng005) 
```gherkin
Cenário: O usuário tenta fazer o empréstimo de um equipamento que não está liberado para empréstimo
 
Dado que o usuário solicite efetuar empréstimo
 e que o item 107 exista no cadastro
 e que o item está BLOQUEADO
Quando o usuário informar o código de barras do item 107
 e pressionar o botão adicionar
Então o sistema NÃO realizará o empréstimo
 e exibira a mensagem "O Item não está disponível para empréstimo."
 e não irá adicionar o item a listagem de empréstimos
```

 ## Cenário 4 (Fluxo Principal) - [RNG003](./regras_mensagens#rng003) 
```gherkin
Cenário: O usuário tenta fazer o empréstimo de um equipamento que já está emprestado para outro usuário
 
Dado que o usuário solicite efetuar empréstimo
 e que o item 101 exista no cadastro
 e que o item está ativo
 e o item está emprestado para outro usuário
Quando o usuário informar o código de barras do item 101
 e pressionar o botão adicionar
Então o sistema NÃO realizará o empréstimo
 e exibira a mensagem "O item já está emprestado."
 e não irá adicionar o item a listagem de empréstimos
```

 ## Cenário 5 (Fluxo Principal) - [RNG001](./regras_mensagens#rng001) 
```gherkin
Cenário: O usuário tenta fazer o empréstimo de um equipamento que não está cadastrado no sistema
 
Dado que o usuário solicite efetuar empréstimo
 e que o item 33 não exista no cadastro
Quando o usuário informar o código de barras do item 33
 e pressionar o botão adicionar
Então o sistema NÃO realizará o empréstimo
 e exibira a mensagem "A pesquisa não retornou resultados."
 e não irá adicionar o item a listagem de empréstimos
```