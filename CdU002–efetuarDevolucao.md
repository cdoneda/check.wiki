# CdU001 - Devolução de equipamentos

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|26/04/2018|1.0|Fluxo Principal para devolução de equipamentos|Cassiano

**Resumo**: O usuário deverá registrar as devoluções de equipamentos. O usuário terá a sua disposição um leitor de código de barras para ler o número de patrimônio do equipamento. 

**Tipo**: Concreto   
**Atores**:  
 - *Primário*: Usuário

## Fluxo Principal de Eventos:
P1. O usuário solicita devolver um equipamento.   
P2. O sistema exibe os itens que o usuário possui emprestado.   
P3. O sistema solicita o número de patrimônio.   
P4. O usuário faz a leitura do código de barras do número de patrimônio do item.   
P5. O sistema valida a devolução. ([RNG001](./regras_mensagens#rng001), [RNG002](./regras_mensagens#rng002), [RNG003](./regras_mensagens#rng003), [MSG006](./regras_mensagens#msg006), [MSG007](./regras_mensagens#msg007), [MSG008](./regras_mensagens#msg008))     
P6. O sistema apresenta uma mensagem de confirmação com o número de patrimônio do equipamento. ([MSG006](./regras_mensagens#msg006))     
P7. E exibe atualiza os itens pendentes para devoluação.   
P8. E formulário para fazer nova devolução.  ([RNG002](./regras_mensagens#rng002))    
P9. O caso de uso se encerra.    

## Fluxos de Exceção:  

<a name="e1"/>

### E1. O usuário tenta devolver um item que foi retirado por outro usuário.   
E1.1. Em P5, os sistema verifica que o item foi retirado por outro usuário.          
E1.2. O sistema exibe mensagem para que um administrador devolva o item.             
E1.3. O caso de uso se encerra.              