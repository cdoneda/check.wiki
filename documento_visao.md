# Documento de Visão  

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
26/06/2018|1.0|Documento de visão 1.0|Cassiano
  
## 1. Objetivo  
O sistema proposto tem por objetivo geral registrar os empréstimos de equipamentos feitos pelo departamento de TI do _Campus_ Alvorada. 

## 2. Descrição do Problema  
Atualmente os registros de empréstimos são realizados em planilha de papel, e os itens não são registrados corretamente ou de são registrados forma incompleta. Algumas vezes não é possível saber quem fez o empréstimo devido a caligrafia. 
Outra dificuldade é saber quantos equipamentos estão emprestados, ou se algum não foi devolvido, pois a pesquisa em papel é onerosa em questão de tempo.

O problema de|**registros de empréstimos controlados em planilha de papel dificulta o controle dos equipamentos emprestados** 
-------------|-------------------------------------
afeta|** o departamento de TI**  
cujo impacto é|**falta de informações sobre equipamentos que estão emprestados** 
uma boa solução seria|**o controle de empréstimos e devoluções via sistema computacional, possibilitando acesso e pesquisa dos mesmos.**


## 3. Definição das Partes Interessadas  


### Cliente  

Nome|Descrição|Responsabilidades
-----|------|---------
_DAP_ |_Técnicos administrativos_|_Prestar suporte aos usuários que desejam fazer o empréstimo de algum equipamento_  

### Time de Desenvolvimento

Nome|Descrição|Responsabilidades
-----|------|---------
_Cassiano_ |_Desenvolvedor JAVA_|_Especificar o sistema, implementar a solução, implementar testes unitários e automatizados, manter o banco de dados e testar o sistema._ 
_Vinicius_ |_Coordenador de TI_|_Instalar o servidor de aplicação e o servidor de banco de dados, configurar backups automatizados do banco de dados._



## 4. Descrição do Produto  
Para| **IFRS - _Campus_ Alvorada**  
----|------  
Que | **realizam o controle de equipamentos emprestados**   
O   | **Check**   
É um| **gerenciador de empréstimos e devoluções de equipamentos**   
Que | **organiza o controle dos equipamentos emprestados**   
Ao contrário| ** do controle feito por planilhas que dificulta a pesquisa e cadastro completo das operações de empréstimo e devolução**   
Nosso produto| **Garante ao Departamento de TI maior controle e histórico dos equipamentos emprestados**   

## 5. Necessidades e Funcionalidades do Produto  

### 1. Usuário: necessita fazer empréstimos e devoluções de itens.
 - **Benefício**: Critico
 - **Funcionalidades**:  
    1. Efetuar empréstimo de equipamentos
       - Atores Envolvidos: Usuário 
    2. Efetuar devoluções de equipamentos
       - Atores Envolvidos: Usuário   

### 3. DAP: Gerenciar os equipamentos disponível para empréstimos.
 - **Benefício**: Crítico
 - **Funcionalidades**:  
    1. Gerenciar itens de empréstimo
       - Atores Envolvidos: DAP.   

### 3. DAP: Necessida de um dashbord com estatísticas das operações de empréstimos e devoluções, e visualizar as últimas operações realizadas.
 - **Benefício**: Importante  
 - **Funcionalidades**:  
    1. Listar as últimas operações de empréstimos e devoluções  
       - Atores Envolvidos: DAP.   

## 6. Proposta de Solução Tecnológica Escolhida  
O sistema será desenvolvido em JAVA web, utilizando os frameworks spring-boot 2.x e thymeleaf 3.x, o banco de dados de produção será o Postgres 9.2 e o de desenvolvimento será o h2.   
O Servidor que a aplicação será hospedada estar rodando uma distribuição do Linux Ubuntu, e possuirá 2GB de memória RAM e 80GB de espaço em disco.
O computador disponível para registrar o empréstimo deverá ser disponibilizado um leitor de código de barras para facilitar a leitura do número de patrimônio.

## 7. Restrições  
**Funcionais/Negócio** - Somente o usuário que fez o empréstimo do equipamento poderá fazer a devolução. No entanto, um perfil de administrador poderá fazer a devolução de qualquer equipamento.  
**Tecnológicas** - O aplicativo poderá ser executado nos navegadores Mozilla Firefox versão 50 ou superior e Google Chrome versão 60 ou superior;  
 



