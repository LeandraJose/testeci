# AGENTS

## Visão geral do projeto

Projeto Java 21 criado pela harness.

Tecnologias usadas: 

- Java 21 
- Maven 
- JUnit 5 
- Docker
- GitHub Actions

## Estrutura do projeto

- src/main/java: Contém o código-fonte principal do projeto.
- src/test/java: Contém os testes unitários do projeto.
- pom.xml: Arquivo de configuração do Maven, que gerencia as dependências e plugins do projeto.
- Dockerfile: Arquivo de configuração para criar a imagem Docker do projeto.
- .github/workflows: Contém os arquivos de configuração do GitHub Actions para integração contínua e entrega contínua (CI/CD).  

## Comandos principais

Execute os seguintes comandos antes de concluir uma tarefa: 
 
`mvn test` - Executa os testes unitários do projeto.
`mvn package` - Compila o projeto, executa os testes e gera o JAR.


Comando opcional: 

`mvn clean` - Limpa os arquivos gerados pelo Maven, como classes compiladas e arquivos temporários.

## Padrões de código 

- Seguir as convenções de código Java.
- Utilizar nomes claros para classes, métodos e variáveis.
- Evitar duplicação de código, buscando sempre a reutilização.
- Manter métodos curtos e com uma única responsabilidade. 
- Adicionar Javadoc quando apropriado.
- Utilizar tratamento de exceções adequado.

## Regras e Limites 

- Não alterar a estrutura Maven do projeto. 
- Não adicionar dependências sem necessidade.
- Não introduzir código que impeça a compilação do projeto.
- Não apagar, desativar ou alterar testes existentes para os fazer passar.

## Fluxo de trabalho esperado

1. Ler os ficheiros relacionados antes de efetuar qualquer alteração.
2. Fazer alterações pequenas e focadas apenas no objetivo pedido.
3. Corrigir erros antes de considerar a tarefa concluída. 
4. Executar `mvn test` para garantir que todos os testes passam.
5. Executar `mvn package` para garantir que o projeto compila corretamente.
6. Atualizar ou criar testes quando necessário.

## Definição de concluído

Uma tarefa é considerada concluída quando:

- O código implementado atende aos requisitos especificados.
- Existem testes para o comportamento novo e todos os testes passam com sucesso.
- O projeto compila corretamente sem erros.
- Não existem ficheiros temporários ou de configuração desnecessários no repositório.
- A estrutura do projeto permanece consistente.

Se o `mvn test` ou `mvn package` falhar, lê a mensagem de erro, corrige o problema e
volta a correr. Não declare sucesso até que todos os testes passem e o projeto compile corretamente.

## Quando tiver dúvidas

Se o pedido for ambíguio ou não estiver claro, peça esclarecimentos antes de começar a implementar. 
Evite fazer suposições sobre o que é esperado.