# Guia de Uso

Este guia descreve os pré-requisitos, o processo de build e a execução dos microsserviços do projeto.

## Pré-requisitos de Ambiente

Para compilar e executar este projeto, você precisará ter os seguintes softwares instalados em seu ambiente de desenvolvimento:

* **Java Development Kit (JDK)**: Versão 17 ou superior.
* **Apache Maven**: Para gerenciamento de dependências e build dos projetos. Alternativamente, você pode usar o Maven Wrapper (`mvnw`) incluído em cada serviço, que fará o download da versão correta do Maven automaticamente.
* **Git**: Necessário para que o `config-service` possa acessar o repositório de configurações.
* **IDE (Opcional)**: Uma IDE como IntelliJ IDEA ou Eclipse com suporte a Spring Boot facilita o desenvolvimento e a execução.

## Configuração

1.  **Clone o Repositório**: Se ainda não o fez, clone o repositório que contém os microsserviços.
2.  **Repositório de Configuração**: O `config-service` está configurado para buscar arquivos de configuração de um repositório Git. Certifique-se de que o repositório (definido no `application.properties` do `config-service`) esteja acessível. Para testes locais, este projeto inclui uma pasta `configs`.

## Build dos Microsserviços

Cada microsserviço é um projeto Maven independente. Para construir cada serviço, navegue até o diretório raiz de cada serviço (ex: `config_service/`, `discovery-service/`, etc.) e execute o comando Maven para gerar o pacote (arquivo .jar):

```bash
# Exemplo para um serviço (repita para todos)
cd <diretorio-do-servico>
./mvnw clean package  
```
---  

[Retornar à Home](./Home)

