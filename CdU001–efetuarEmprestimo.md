# CdU001 - Empréstimo de equipamento

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|26/04/2018|1.0|Fluxo Principal para empréstimo de equipamento|Cassiano

**Resumo**: O usuário deverá registrar seus empréstimos. O usuário terá a sua disposição um leitor de código de barras para ler o número de patrimônio do equipamento. 

**Tipo**: Concreto   
**Atores**:  
 - *Primário*: Usuário

## Fluxo Principal de Eventos:
P1. O usuário solicita emprestar equipamento.   
P2. O sistema exibe os itens que o usuário possui emprestado.   
P3. O sistema solicita o número de patrimônio.   
P4. O usuário faz a leitura do código de barras do número de patrimônio do item.   
P5. O sistema valida o empréstimo. ([RNG001](./regras_mensagens#rng001), [RNG003](./regras_mensagens#rng003), [RNG004](./regras_mensagens#rng004), [RNG005](./regras_mensagens#rng005), [MSG001](./regras_mensagens#msg001), [MSG002](./regras_mensagens#msg002), [MSG003](./regras_mensagens#msg003), [MSG006](./regras_mensagens#msg006))     
P6. O sistema exibe os itens emprestados.   
P7. E exibe os detalhes do item recém adicionado.   
P8. E formulário para fazer novo empréstimo.  ([RNG002](./regras_mensagens#rng002))    
P9. O caso de uso se encerra.                 