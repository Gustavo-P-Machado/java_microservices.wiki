# Funcionalidades do Software

## Greeting Service

* **Saudação Simples**: Retorna uma saudação. O nome do usuário pode ser passado como parâmetro na URL, no corpo da requisição (JSON) ou simplesmente omitido para usar um nome padrão.
* **Configuração Externalizada**: As mensagens de saudação são configuráveis e gerenciadas pelo `config-service`.
---
## Product Service

* **Consulta de Produtos**: Permite a consulta de informações de um produto específico através de seu ID.
* **Conversão de Preços**: Ao consultar um produto, é possível especificar uma moeda de destino, e o serviço irá se comunicar com o `currency-service` para obter o preço convertido.
---
## Currency Service

* **Conversão de Moedas**: Converte um valor de uma moeda de origem para uma moeda de destino.
* **Consulta à API Externa**: Para obter as taxas de conversão, o serviço pode consultar a API do Banco Central do Brasil.
* **Fallback e Cache**: Em caso de falha na comunicação com a API externa, o serviço pode utilizar dados de um banco de dados local. Além disso, utiliza cache para melhorar o desempenho.
---
[Retornar à Home](./Home)