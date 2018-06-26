# CdU001 - Empréstimo e Devolução de equipamentos

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|26/04/2018|1.0|Fluxo Principal para empréstimo de equipamento|Cassiano

**Resumo**: O usuário deverá registrar seus empréstimos e as devoluções de equipamentos. O usuário terá a sua disposição um leitor de código de barras para ler o número de patrimônio do equipamento. 

**Tipo**: Concreto   
**Atores**:  
 - *Primário*: Usuário

## Fluxo Principal de Eventos:
P1. O usuário solicita emprestar equipamento.   
P2. O sistema exibe os itens que o usuário possui emprestado.   
P3. O sistema solicita o número de patrimônio.   
P4. O usuário faz a leitura do código de barras do número de patrimônio do item.   
P5. O sistema valida o empréstimo. ([RNG001](./regras_mensagens#rng001), [MSG001](./regras_mensagens#msg001))     
P6. O sistema exibe os itens emprestados.   
P7. E exibe os detalhes do item recém adicionado.   
P8. E formulário para fazer novo empréstimo.  ([RNG002](./regras_mensagens#rng002))    
P9. O caso de uso se encerra.    

## Fluxos Alternativos:  

<a name="a1"/>    

### A1. Usuário deseja fazer a devolução de um item   
A1.1 O caso de uso se encerra.   

## Fluxos de Exceção:  

<a name="e1"/>

### E1. O usuário tenta devolver um item que foi retirado por outro usuário.   
E1.1. Em XX, os sistema verifica que o item foi retirado por outro usuário.          
E1.2. O sistema exibe mensagem para que um administrador devolva o item.             
E1.3. O caso de uso se encerra.              