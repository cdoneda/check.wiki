# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
26/06/2018|1.0|Regras para empréstimos e devoluções|Cassiano

## 1. Regras de Negócio
### RNG001  
O sistema deverá validar se o item está cadastrado. Caso não, deverá informar o usuário.
### RNG002  
O perfil de usuário poderá devolver somente os itens que emprestou. 
Um perfil administrador poderá devolver itens de qualquer usuário.
### RNG003 
O sistema deverá validar se o item está emprestado. Caso não, deverá informar o usuário.
### RNG004
O sistema deve validar se o usuário tentar o empréstimo do item mais de uma vez.
### RNG005
O item somente poderá ser emprestado se estiver como ativo. Se estiver com qualquer outro status não poderá ser emprestado.

***

## 2. Mensagens do Sistema  
### MSG001:  
O Item não está disponível para empréstimo
### MSG002:  
O item já está emprestado.
### MSG003:  
Você já retirou este item.
### MSG004:
Você não possui nenhum item emprestado.
### MSG005:
Item  foi devolvido: {Número de patrimônio}
### MSG006:
A pesquisa não retornou resultados.
### MSG007:
Você não tem permissão para devolver este item. Solicite para um administrador.
### MSG008:
O item não está emprestado.