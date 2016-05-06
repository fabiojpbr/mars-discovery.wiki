# Mars Discovery
## O Desenvolvimento do sistema seguiu as seguintes regras:
* Haverá somente um Planalto e este deverá ter um identificador, o id será o nome do Planalto
* Cada sonda deverá ter um identificador, o id será o nome da sonda
* Duas ou mais Sondas não poderão ocupar o mesmo espaço
* A Sonda não deverá ultrapassar o limite da área determinada

## Desenvolvimento

### Linguagem, Ferramentas e alguns Framework Utilizados
* Java 8
* Spring Boot
* Swagger
* Maven

### Estrutura
O Projeto foi dividido em modulos:
mars-discovery: Projeto pai
mars-discovery-core: Projeto que tem as funcionalidades principais do sistema.
mars-discovery-rest: Expõe os serviços REST

### Execução
 Na pasta mars-discovery, execute o comando maven:
    mvn clean package

