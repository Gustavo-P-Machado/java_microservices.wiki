# Requisitos Não Funcionais

Algumas funções e critérios implementados para melhorar a experiência de uso e a qualidade do projeto envolvem:

* **Escalabilidade**: O uso da arquitetura de microsserviços permite que a aplicação seja escalada de forma independente, conforme a demanda de cada serviço.

* **Resiliência**: O uso de um Circuit Breaker (Resilience4j) nos serviços `product-service` e `currency-service` garante que falhas em um serviço não se propaguem para outros, aumentando a resiliência do sistema. Além de implementar um sistema de fallback que garante algum nível de funcionalidade caso algum serviço interno ou externo deixe de funcionar por um período de tempo.

* **Manutenibilidade**: Cada microsserviço é pequeno e focado em uma única responsabilidade, o que facilita a manutenção e a evolução do código.

* **Cache**: O sistema utiliza cache (Caffeine) para armazenar temporariamente os resultados de operações, como a conversão de moedas e a consulta de produtos, reduzindo a latência e a carga nos serviços.

---
[Retornar à Home](./Home)