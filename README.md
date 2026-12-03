# teste-ci

Projeto Java criado pela Harness.

Inclui build com Maven, testes automatizados, ambiente reproduzível e isolado (Docker) 
e integração contínua.

## Requisitos  

- Java 21 
- Maven 
- Docker, para usar o ambiente isolado

## Comandos úteis

```bash 
mvn package  # compila o projeto, corre os testes e gera o jar na pasta target 
mvn test     # executa todos os testes JUnit do projeto 
mvn clean    # Remove os ficheiros gerados pelo Maven
```

## Executar em contentor

```bash
docker build -t teste-ci .  # Construir a imagem docker do projeto
docker run --rm teste-ci  # executa o contentor e compila o projeto utilizando maven
```

## Estrutura 

```
teste-ci/
├── src/main/java/       código-fonte
├── src/test/java/       testes (JUnit 5)
├── pom.xml              build e dependências
├── Dockerfile           ambiente reproduzível
├── AGENTS.md            instruções para agentes de IA
└── .github/workflows/   integração contínua (ci.yml)
```

## Qualidade

O projeto é compilado e testado com Maven. Os testes são executados durante o processo 
de build e pela integração contínua em cada push e pull request.

## Trabalhar com um agente de IA

Leia o ficheiro `AGENTS.md`. Este descreve como compilar, testar e contribuir para o 
projeto, bem como as regras que os agentes de IA devem seguir.

## Contribuir 

- Commits pequenos com mensagens claras. 
- Alterações integradas por PR, com CI a verde.

