# Requisitos Não Funcionais

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
26/06/2018|1.0|Req. não funcionais|Cassiano

# Requisitos Não Funcionais

## Usabilidade  
* O sistema será web e seu design deverá ser responsivo, podendo ser acessado por computadores, _smartphones_ ou _tablets_.
* O padrão visual do sistema deverá corresponder ao template disponível em "https://adminlte.io/themes/AdminLTE/index.html".
* os menus de navegação do sistema deverão ficar localizados na lateral esquerda da tela.

## Confiabilidade
* O sistema deverá estar disponível 24 horas por dia e 7 dias por semana, salvo durante a janela de atualização e manutenção do sistema que será às segundas-feiras às 21 horas, este processo não poderá  ultrapassar duas horas.
* Deverá ser realizado através de alguma ferramenta ou algum script próprio cópias de segurança do banco de dados da aplicação (dump), as cópias deverão ser realizadas diariamente à meia-noite.
* Em caso de falha no banco de dados, o mesmo deverá ser restaurado em no máximo 120 horas.
* Após detecção de falhas ou erros na aplicação, os mesmos deverão ser corrigidos em no máximo 72 horas. 
* Não mais do que 1 cadastro em cada 1000 podem ser perdidos devido a falhas de software.

## Performance  
* O sistema deverá trazer o resultado de pesquisas solicitadas em no máximo 2 segundos com 10 usuários simultâneos conectados.
* O sistema deverá suportar no mínimo 10 transações por segundo.

## Suportabilidade
* O sistema deverá ter uma cobertura de no mínimo 90% da regra de negócio em testes unitários.
* Os testes unitários deverão ser implementados utilizando o framework JUnit (http://junit.org/junit4/).
* O sistema deverá funcionar no navegador Google Chrome(versão 60 ou superior) e Mozilla Firefox(versão 50 ou superior).

## Interfaces com Usuário
* O sistema não deverá utilizar tamanhos de letras muito pequenas, todas as fontes deverão ter um tamanho mínimo 12 pixels.
* O sistema não deverá possuir letras em cores com baixo contraste.

## Padrão de Navegação e Leiaute
* No cabeçalho do sistema haverá menus relacionados a sessão do usuário e as configurações do mesmo.
* Todas as demais telas e funcionalidades deverão ser acessadas através de um menu lateral a esquerda.
* Cada página do sistema deverá ser acessada através do clique do mouse sobre o menu correspondente a ela.

## Consistência das Interfaces com Usuário
* O controle de navegação entre as páginas do sistema deverá ocorrer através dos menus na lateral esquerda.
* Será permitido também redirecionar o usuário entre as páginas através de links ou botões dentro do contexto da página atual, por exemplo através dos botões de editar dentro de tabelas, que deverão redirecionar o usuário para uma página de edição de registro com um formulário. 
* A resolução mínima do sistema deverá ter 350 pixels de largura(width) e o conteúdo das páginas deverão se redimensionar automaticamente em resoluções superiores.

## Interfaces com Sistemas Externos
* O sistema utilizará permitir o login por meio do protocolo LDAP.

## Interfaces de Hardware
* O servidor onde será instalado o sistema deverá ter no mínimo 2 GB de memória RAM e 80 GB de espaço em disco.

## Interfaces de Comunicação
* O servidor estará ligado a uma rede local TCP/IP com um IP estático.
* Os clientes acessarão o sistema através do protocolo HTTP na porta 80 por qualquer cliente conectado na rede local do servidor ou na internet simplesmente digitando o endereço de IP externo do servidor na barra de endereços em um dos browsers compatíveis.

## Licenciamento
* O sistema seguirá a licença Apache

## Padrões
* A linguagem de programação do back-end da aplicação será o Java 8, utilizando o framework _Spring Boot_ versão 2.1.0 (https://projects.spring.io/spring-boot/).
* Para o controle de acesso de usuários e o gerenciamento da segurança de páginas e funcionalidades restritas será utilizado o framework _Spring Security_ versão 5.0.0.
* O banco de dados utilizado deverá ser o PostgreSQL versão 9.6.2.

## Documentação do sistema
* Todo o time de desenvolvimento deverá ser responsável por manter a documentação atualizada sempre que uma funcionalidade for implementada, modificada ou atualizada.

