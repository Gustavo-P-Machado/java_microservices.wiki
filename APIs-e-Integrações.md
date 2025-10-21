# APIs e Integrações

As URLs abaixo mostram como cada endpoint definido pode ser usado, e o resultado esperado  

Também há uma definição das integrações entre os serviços, e as APIs utilizadas no projeto

## Greeting Service

* `GET /greeting`: Retorna uma saudação. Aceita um parâmetro `name`.
* `GET /greeting/{name}`: Retorna uma saudação com o nome passado na URL.
* `POST /greeting`: Retorna uma saudação. O nome do usuário é passado no corpo da requisição em formato JSON.

## Product Service

* `GET /product/{idProduct}/{targetCurrency}`: Retorna os detalhes de um produto, com o preço convertido para a moeda de destino.

## Currency Service

* `GET /currency/{value}/{source}/{target}`: Retorna o valor convertido da moeda de origem para a de destino.

## Integrações Externas

* **Banco Central do Brasil**: O `currency-service` se integra com a API do Banco Central do Brasil para obter as cotações de moedas.
---
[Retornar à Home](./Home)