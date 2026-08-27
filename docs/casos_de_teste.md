# 🧪 Casos de Teste — PokéAPI

## Informações Gerais

**API:** PokéAPI
**Base URL:**

```text
https://pokeapi.co/api/v2/
```

**Método principal utilizado:** `GET`
s
---

# 🟢 Testes Positivos

<details>
<summary><strong>CT-01 — Consultar Pokémon pelo nome</strong></summary>

<br>

### Cenário

Validar a consulta de um Pokémon existente utilizando seu nome.

### Pré-condições

* PokéAPI disponível.
* Cliente HTTP configurado.

### Massa de Teste

| Campo   | Valor     |
| ------- | --------- |
| Pokémon | `pikachu` |

### Passos

1. Enviar uma requisição:

```text
GET /pokemon/pikachu
```

2. Verificar o código de resposta.
3. Analisar o corpo da resposta.

### Resultado Esperado

* Status HTTP `200 OK`.
* O campo `name` deve possuir o valor `pikachu`.

</details>

<br>

<details>
<summary><strong>CT-02 — Consultar Pokémon pelo ID</strong></summary>

<br>

### Cenário

Validar a consulta de um Pokémon existente através de seu identificador.

### Massa de Teste

| Campo | Valor |
| ----- | ----- |
| ID    | `25`  |

### Passos

1. Enviar:

```text
GET /pokemon/25
```

2. Verificar o código HTTP.
3. Comparar o Pokémon retornado com a consulta realizada no CT-01.

### Resultado Esperado

* Status HTTP `200 OK`.
* O Pokémon retornado deve ser Pikachu.
* O resultado deve representar o mesmo Pokémon consultado através do nome.

</details>

<br>

<details>
<summary><strong>CT-03 — Validar tipo do Pikachu</strong></summary>

<br>

### Cenário

Validar se os dados retornados para Pikachu contêm o tipo correto.

### Passos

1. Enviar:

```text
GET /pokemon/pikachu
```

2. Localizar o array `types`.
3. Verificar os tipos retornados.

### Resultado Esperado

O array `types` deve conter:

```text
electric
```

</details>

<br>

<details>
<summary><strong>CT-04 — Consultar Pokémon do tipo Fire</strong></summary>

<br>

### Cenário

Validar a consulta de um tipo existente.

### Massa de Teste

| Campo | Valor  |
| ----- | ------ |
| Tipo  | `fire` |

### Passos

1. Enviar:

```text
GET /type/fire
```

2. Verificar o status HTTP.
3. Verificar o conteúdo da lista `pokemon`.

### Resultado Esperado

* Status HTTP `200 OK`.
* A lista `pokemon` não deve estar vazia.

</details>

<br>

<details>
<summary><strong>CT-05 — Consultar Berry por ID</strong></summary>

<br>

### Cenário

Validar a consulta de uma berry existente.

### Massa de Teste

| Campo | Valor |
| ----- | ----- |
| ID    | `1`   |

### Passos

1. Enviar:

```text
GET /berry/1
```

2. Verificar o status HTTP.
3. Analisar o campo `name`.

### Resultado Esperado

* Status HTTP `200 OK`.
* O campo `name` deve possuir o valor:

```text
cheri
```

</details>

<br>

<details>
<summary><strong>CT-06 — Validar quantidade de Pokémon retornados</strong></summary>

<br>

### Cenário

Validar se o parâmetro `limit` controla corretamente a quantidade de resultados.

### Massa de Teste

| Campo | Valor |
| ----- | ----- |
| limit | `20`  |

### Passos

1. Enviar:

```text
GET /pokemon?limit=20
```

2. Verificar o array `results`.
3. Contar a quantidade de itens retornados.

### Resultado Esperado

O array `results` deve possuir exatamente **20 itens**.

</details>

<br>

---

# 🟡 Testes Negativos e Exploratórios

<details>
<summary><strong>CT-07 — Consultar Pokémon inexistente</strong></summary>

<br>

### Cenário

Validar o comportamento ao consultar um nome de Pokémon inexistente.

### Massa de Teste

| Campo   | Valor                 |
| ------- | --------------------- |
| Pokémon | `pokemonquenaoexiste` |

### Passos

1. Enviar:

```text
GET /pokemon/pokemonquenaoexiste
```

2. Verificar o status HTTP.

### Resultado Esperado

Status HTTP:

```text
404 Not Found
```

</details>

<br>

<details>
<summary><strong>CT-08 — Consultar ID inexistente</strong></summary>

<br>

### Cenário

Validar o comportamento da API ao consultar um identificador inexistente.

### Massa de Teste

| Campo | Valor    |
| ----- | -------- |
| ID    | `999999` |

### Passos

1. Enviar:

```text
GET /pokemon/999999
```

2. Verificar a resposta.

### Resultado Esperado

Status HTTP:

```text
404 Not Found
```

</details>

<br>

<details>
<summary><strong>CT-09 — Consultar Pokémon utilizando letras maiúsculas</strong></summary>

<br>

### Cenário

Investigar o comportamento da API quando o nome do Pokémon é enviado utilizando somente letras maiúsculas.

### Massa de Teste

| Campo   | Valor     |
| ------- | --------- |
| Pokémon | `PIKACHU` |

### Passos

1. Enviar:

```text
GET /pokemon/PIKACHU
```

2. Registrar o status HTTP.
3. Registrar o corpo da resposta.
4. Comparar o comportamento com a consulta utilizando `pikachu`.

### Resultado Esperado

**Investigação:** registrar se a API aceita o valor em letras maiúsculas ou retorna erro.

</details>

<br>

<details>
<summary><strong>CT-10 — Consultar endpoint sem informar Pokémon</strong></summary>

<br>

### Cenário

Investigar o comportamento do endpoint quando nenhum Pokémon é informado após `/pokemon/`.

### Passos

1. Enviar:

```text
GET /pokemon/
```

2. Registrar o status HTTP.
3. Analisar o conteúdo retornado.

### Resultado Esperado

**Investigação:** registrar o comportamento apresentado pela API.

</details>

<br>

<details>
<summary><strong>CT-11 — Consultar Pokémon utilizando ID negativo</strong></summary>

<br>

### Cenário

Investigar como a API trata um identificador negativo.

### Massa de Teste

| Campo | Valor |
| ----- | ----- |
| ID    | `-1`  |

### Passos

1. Enviar:

```text
GET /pokemon/-1
```

2. Registrar o código HTTP.
3. Registrar a resposta retornada.

### Resultado Esperado

**Investigação:** verificar se a API retorna um erro de recurso inexistente ou apresenta uma falha interna.

</details>

<br>

<details>
<summary><strong>CT-12 — Consultar Pokémon com espaço codificado</strong></summary>

<br>

### Cenário

Investigar o comportamento da API quando o nome contém um espaço codificado no final.

### Massa de Teste

| Campo   | Valor        |
| ------- | ------------ |
| Pokémon | `pikachu%20` |

### Passos

1. Enviar:

```text
GET /pokemon/pikachu%20
```

2. Registrar o status HTTP.
3. Registrar a resposta.

### Resultado Esperado

**Investigação:** registrar o tratamento realizado pela API.

</details>

<br>

---

# 🟡 Testes de Paginação

<details>
<summary><strong>CT-13 — Consultar primeira página</strong></summary>

<br>

### Cenário

Validar a primeira página da listagem utilizando `limit` e `offset`.

### Massa de Teste

| Campo  | Valor |
| ------ | ----- |
| limit  | `10`  |
| offset | `0`   |

### Passos

1. Enviar:

```text
GET /pokemon?limit=10&offset=0
```

2. Verificar a quantidade de itens.
3. Verificar o campo `previous`.

### Resultado Esperado

* `results` deve possuir 10 itens.
* `previous` deve possuir valor `null`.

</details>

<br>

<details>
<summary><strong>CT-14 — Consultar segunda página</strong></summary>

<br>

### Cenário

Validar a navegação para a página seguinte utilizando `offset`.

### Massa de Teste

| Campo  | Valor |
| ------ | ----- |
| limit  | `10`  |
| offset | `10`  |

### Passos

1. Enviar:

```text
GET /pokemon?limit=10&offset=10
```

2. Verificar os resultados.
3. Comparar os dados com o CT-13.

### Resultado Esperado

* Devem ser retornados 10 itens.
* Os itens devem ser diferentes dos retornados no CT-13.

</details>

<br>

<details>
<summary><strong>CT-15 — Utilizar limit igual a zero</strong></summary>

<br>

### Cenário

Investigar o comportamento da paginação quando `limit=0`.

### Passos

1. Enviar:

```text
GET /pokemon?limit=0
```

2. Registrar o status HTTP.
3. Registrar a quantidade de resultados.
4. Analisar o corpo da resposta.

### Resultado Esperado

**Investigação:** verificar se a API retorna uma lista vazia ou uma resposta de erro.

</details>

<br>

<details>
<summary><strong>CT-16 — Utilizar valor elevado no limit</strong></summary>

<br>

### Cenário

Investigar se existe limite máximo para a quantidade de registros retornados.

### Massa de Teste

| Campo | Valor   |
| ----- | ------- |
| limit | `99999` |

### Passos

1. Enviar:

```text
GET /pokemon?limit=99999
```

2. Registrar o status HTTP.
3. Registrar a quantidade de resultados retornados.

### Resultado Esperado

**Investigação:** identificar se a API possui limite máximo para o parâmetro `limit`.

</details>

<br>

<details>
<summary><strong>CT-17 — Navegar utilizando o campo next</strong></summary>

<br>

### Cenário

Validar a navegação entre páginas utilizando a URL disponibilizada pela própria API.

### Passos

1. Enviar uma requisição de listagem:

```text
GET /pokemon?limit=10&offset=0
```

2. Localizar o campo `next`.
3. Copiar a URL retornada.
4. Enviar uma nova requisição utilizando essa URL.
5. Verificar os resultados.

### Resultado Esperado

* A URL presente em `next` deve ser válida.
* A requisição deve ser realizada com sucesso.
* A API deve retornar a próxima página de resultados.

</details>

<br>

<details>
<summary><strong>CT-18 — Utilizar texto no parâmetro limit</strong></summary>

<br>

### Cenário

Investigar o tratamento da API quando o parâmetro `limit` recebe um valor de tipo inválido.

### Massa de Teste

| Campo | Valor |
| ----- | ----- |
| limit | `abc` |

### Passos

1. Enviar:

```text
GET /pokemon?limit=abc
```

2. Registrar o status HTTP.
3. Registrar o corpo da resposta.

### Resultado Esperado

**Investigação:** registrar como a API trata um valor textual enviado para um parâmetro numérico.

</details>

<br>

---

# 🔴 Validações de Contrato

<details>
<summary><strong>CT-19 — Validar campos obrigatórios de Pokémon</strong></summary>

<br>

### Cenário

Validar a estrutura mínima retornada no objeto de um Pokémon.

### Passos

1. Consultar um Pokémon existente.
2. Analisar o objeto JSON retornado.
3. Verificar os campos obrigatórios.

### Resultado Esperado

O objeto deve possuir:

| Campo    | Tipo esperado |
| -------- | ------------- |
| `id`     | number        |
| `name`   | string        |
| `height` | number        |
| `weight` | number        |
| `types`  | array         |

O array `types` deve possuir pelo menos um item.

</details>

<br>

<details>
<summary><strong>CT-20 — Validar campos não nulos</strong></summary>

<br>

### Cenário

Validar se os principais campos de identificação de Pokémon possuem valores válidos.

### Resultado Esperado

* `id` não deve ser `null`.
* `name` não deve ser vazio.

</details>

<br>

---

# 🔗 Testes de Integração

<details>
<summary><strong>CT-21 — Validar consistência entre Pokémon e tipo</strong></summary>

<br>

### Cenário

Validar se o tipo informado no endpoint de Pokémon corresponde ao conteúdo do endpoint de tipos.

### Massa de Teste

| Campo   | Valor     |
| ------- | --------- |
| Pokémon | Bulbasaur |
| ID      | `1`       |
| Tipo    | `grass`   |

### Passos

1. Enviar:

```text
GET /pokemon/1
```

2. Identificar o tipo do Pokémon.
3. Enviar:

```text
GET /type/grass
```

4. Localizar Bulbasaur na lista de Pokémon.

### Resultado Esperado

Bulbasaur deve:

* possuir o tipo `grass` no endpoint `/pokemon/1`;
* estar presente na lista retornada por `/type/grass`.

</details>

<br>

<details>
<summary><strong>CT-22 — Validar cadeia de evolução</strong></summary>

<br>

### Cenário

Validar a consistência dos dados da cadeia de evolução.

### Massa de Teste

| Campo           | Valor |
| --------------- | ----- |
| Evolution Chain | `1`   |

### Passos

1. Enviar:

```text
GET /evolution-chain/1
```

2. Analisar a cadeia retornada.
3. Verificar a sequência das evoluções.

### Resultado Esperado

A cadeia deve representar corretamente:

```text
Bulbasaur → Ivysaur → Venusaur
```

</details>

<br>

---

# ⏱️ Teste de Tempo de Resposta

<details>
<summary><strong>CT-23 — Validar tempo de resposta</strong></summary>

<br>

### Cenário

Validar se uma requisição comum à API é concluída dentro do tempo definido para o projeto.

### Passos

1. Realizar uma consulta a um Pokémon existente.
2. Registrar o tempo de resposta.

### Resultado Esperado

O tempo de resposta deve ser inferior a aproximadamente:

```text
2000 ms
```

</details>

<br>

---

# 📊 Controle de Execução

| ID    | Cenário                          | Tipo         | Status        |
| ----- | -------------------------------- | ------------ | ------------- |
| CT-01 | Consultar Pokémon pelo nome      | Positivo     | Não executado |
| CT-02 | Consultar Pokémon pelo ID        | Positivo     | Não executado |
| CT-03 | Validar tipo do Pikachu          | Funcional    | Não executado |
| CT-04 | Consultar Pokémon do tipo Fire   | Positivo     | Não executado |
| CT-05 | Consultar Berry por ID           | Positivo     | Não executado |
| CT-06 | Validar quantidade de resultados | Paginação    | Não executado |
| CT-07 | Pokémon inexistente              | Negativo     | Não executado |
| CT-08 | ID inexistente                   | Negativo     | Não executado |
| CT-09 | Nome em letras maiúsculas        | Exploratório | Não executado |
| CT-10 | Endpoint sem Pokémon             | Exploratório | Não executado |
| CT-11 | ID negativo                      | Exploratório | Não executado |
| CT-12 | Espaço codificado                | Exploratório | Não executado |
| CT-13 | Primeira página                  | Paginação    | Não executado |
| CT-14 | Segunda página                   | Paginação    | Não executado |
| CT-15 | Limit igual a zero               | Exploratório | Não executado |
| CT-16 | Limit elevado                    | Exploratório | Não executado |
| CT-17 | Navegação por next               | Paginação    | Não executado |
| CT-18 | Limit com tipo inválido          | Exploratório | Não executado |
| CT-19 | Campos obrigatórios              | Contrato     | Não executado |
| CT-20 | Campos não nulos                 | Contrato     | Não executado |
| CT-21 | Consistência Pokémon × Tipo      | Integração   | Não executado |
| CT-22 | Cadeia de evolução               | Integração   | Não executado |
| CT-23 | Tempo de resposta                | Performance  | Não executado |
