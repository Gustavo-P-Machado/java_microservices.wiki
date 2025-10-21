# Arquitetura do Sistema

A arquitetura do sistema é baseada em microsserviços, com os seguintes componentes principais:

* **Discovery Service (Eureka Server)**: Responsável pelo registro e descoberta de serviços. Todos os outros microsserviços se registram no Eureka para que possam se encontrar e se comunicar dinamicamente.

* **Config Service**: Um servidor de configuração centralizado que fornece as configurações para os outros microsserviços. Ele utiliza um repositório GitHub para armazenar os arquivos de configuração.

* **Greeting Service**: Um serviço simples que retorna uma saudação. Ele demonstra como a configuração é carregada do Config Service e como um serviço se registra no Eureka.

* **Product Service**: Gerencia as informações dos produtos. Ele se comunica com o `currency-service` para converter os preços dos produtos para diferentes moedas.

* **Currency Service**: Responsável por converter valores entre diferentes moedas. Ele pode consultar uma API externa (Banco Central do Brasil) ou utilizar dados de um banco de dados local.

Cada serviço é conteinerizado e gerenciado de forma independente, promovendo a resiliência e a escalabilidade do sistema como um todo.

---
[Retornar à Home](./Home)

