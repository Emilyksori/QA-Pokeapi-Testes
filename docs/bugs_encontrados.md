
#  Modelo:


# 🐛 BUG-001 — Retorno de erro interno ao consultar Pokémon com ID negativo

<details>
<summary><strong>Resumo</strong></summary>

Ao realizar uma requisição utilizando um ID negativo no endpoint de consulta de Pokémon, a API retorna um erro interno do sservidor em vez de tratar a entrada inválida de forma controlada.

## Ambienteaa

| Campo                | Informação             |
| -------------------- | ---------------------- |
| **API**              | PokéAPI                |
| **Endpoint**         | `/api/v2/pokemon/{id}` |
| **Ambiente**         | Produção               |
| **Método HTTP**      | `GET`                  |
| **Data da execução** | 12/08/2026             |

## Classificação

| Campo          | Valor  |
| -------------- | ------ |
| **Severidade** | Média  |
| **Prioridade** | Baixa  |
| **Status**     | Aberto |

## Pré-condições

* PokéAPI disponível e acessível.
* Cliente HTTP configurado para realizar requisições à API.

## Passos para Reproduzir

1. Acessar o endpoint da PokéAPI.
2. Enviar a seguinte requisição:

```http
GET https://pokeapi.co/api/v2/pokemon/-1
```

3. Observar o status HTTP retornado pela API.

## Resultado Atual

A API retorna:

```http
500 Internal Server Error
```

indicando uma falha interna durante o processamento da requisição.

## Resultado Esperado

A API deveria tratar o identificador negativo como um recurso inválido ou inexistente e retornar um erro controlado, como:

```http
404 Not Found
```

## Impacto

O retorno de `500 Internal Server Error` indica que uma entrada inválida não está sendo tratada adequadamente pela aplicação.

Esse comportamento pode:

* gerar registros de erro desnecessários no servidor;
* dificultar a identificação de falhas realmente internas;
* reduzir a previsibilidade do contrato da API;
* fornecer ao consumidor da API uma resposta inadequada para o tipo de erro ocorrido.

## Evidências

![Evidência do BUG-001](../evidencias/bug-001.png)

## Observações

O problema foi identificado durante a execução de testes negativos utilizando valores fora do domínio esperado para o identificador de Pokémon.

</details>