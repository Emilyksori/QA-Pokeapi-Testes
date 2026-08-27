# Plano de Testes — PokéAPI

Este documento descreve o planejamento, escopo, estratégia e critérios utilizados para a validação da **PokéAPI** durante o desenvolvimento deste projeto de Quality Assurance.

---

<details>
<summary><strong>🎯 1. Objetivo</strong></summary>

<br>

O objetivo deste plano de testes é definir a estratégia utilizada para validar os endpoints públicos da **PokéAPI**, verificando se os recursos disponíveis apresentam comportamento consistente diante de diferentes cenários de utilização.

Os testes buscam identificar:

* Falhas funcionais;
* Inconsistências nos dados retornados;
* Problemas no tratamento de entradas inválidas;
* Falhas no contrato da API;
* Inconsistências entre endpoints relacionados;
* Problemas relacionados à paginação;
* Tempos de resposta acima do esperado.

Além da execução manual e exploratória, os principais cenários serão automatizados para permitir a execução recorrente dos testes.

</details>

<br>

<details>
<summary><strong>🌐 2. Objeto de Teste</strong></summary>

<br>

O objeto de teste deste projeto é a **PokéAPI**, uma API REST pública que disponibiliza informações relacionadas ao universo Pokémon.

### Informações Gerais

| Campo                     | Informação                   |
| ------------------------- | ---------------------------- |
| **API**                   | PokéAPI                      |
| **Base URL**              | `https://pokeapi.co/api/v2/` |
| **Tipo**                  | REST API                     |
| **Formato das respostas** | JSON                         |
| **Autenticação**          | Não requerida                |
| **Ambiente utilizado**    | Produção                     |

### Recursos utilizados

Durante os testes serão explorados principalmente os recursos:

* `/pokemon`
* `/type`
* `/berry`
* `/evolution-chain`

Também serão utilizados parâmetros de consulta relacionados à paginação, como:

* `limit`
* `offset`

</details>

<br>

<details>
<summary><strong>📌 3. Escopo dos Testes</strong></summary>

<br>

O projeto contempla diferentes categorias de teste para avaliar tanto os fluxos esperados quanto situações inesperadas.

### 🟢 Testes Funcionais e Positivos

Validação dos principais comportamentos esperados da API utilizando informações válidas.

Serão verificados cenários como:

* Consulta de Pokémon por nome;
* Consulta de Pokémon por ID;
* Consulta de tipos;
* Consulta de berries;
* Validação das informações retornadas;
* Validação da quantidade de registros solicitados.

### 🟡 Testes Negativos

Validação do comportamento da API diante de dados inexistentes, inválidos ou inesperados.

Serão avaliados cenários como:

* Pokémon inexistente;
* ID inexistente;
* ID negativo;
* Nome em letras maiúsculas;
* Espaços codificados na URL;
* Parâmetros com valores de tipo incorreto.

### 🔎 Testes Exploratórios

Alguns cenários serão executados inicialmente sem assumir um comportamento específico.

O objetivo será:

1. Executar a requisição;
2. Observar o comportamento atual;
3. Registrar o resultado;
4. Comparar o comportamento com o esperado para o contexto;
5. Avaliar se existe uma inconsistência ou defeito.

### 📄 Testes de Paginação

Serão validados:

* `limit`;
* `offset`;
* `next`;
* `previous`;
* Mudança dos registros entre páginas;
* Valores extremos;
* Valores inválidos.

### 📑 Testes de Contrato

Será validada a estrutura dos objetos retornados pela API.

Entre os principais campos esperados para um Pokémon estão:

| Campo    | Tipo esperado |
| -------- | ------------- |
| `id`     | number        |
| `name`   | string        |
| `height` | number        |
| `weight` | number        |
| `types`  | array         |

Também será verificado se:

* Campos obrigatórios estão presentes;
* Os tipos de dados estão corretos;
* Campos essenciais não possuem valores nulos ou vazios;
* O array `types` possui pelo menos um elemento.

### 🔗 Testes de Integração

Será verificada a consistência de informações entre endpoints relacionados.

Exemplo:

```text
GET /pokemon/1
        ↓
Bulbasaur possui tipo grass
        ↓
GET /type/grass
        ↓
Bulbasaur deve aparecer na lista
```

Também será validada a cadeia de evolução:

```text
Bulbasaur → Ivysaur → Venusaur
```

### ⏱️ Teste de Tempo de Resposta

Será observado o tempo de resposta das requisições.

Como referência para este projeto, espera-se que uma requisição comum seja respondida em aproximadamente:

```text
< 2000 ms
```

Uma ocorrência isolada acima desse limite não será considerada automaticamente um defeito, pois fatores externos podem afetar uma API pública.

</details>

<br>

<details>
<summary><strong>🚫 4. Fora do Escopo</strong></summary>

<br>

Não fazem parte do escopo deste projeto:

* Testes de carga;
* Testes de stress;
* Testes de segurança;
* Testes de penetração;
* Testes de autenticação;
* Testes de autorização;
* Alteração de dados através de `POST`;
* Alteração de dados através de `PUT`;
* Alteração de dados através de `PATCH`;
* Exclusão de dados através de `DELETE`;
* Validação da infraestrutura interna da PokéAPI;
* Validação do código-fonte da PokéAPI.

Como a PokéAPI é um serviço público mantido pela comunidade, não serão realizadas execuções que gerem grandes volumes de requisições.

</details>

<br>

<details>
<summary><strong>🧪 5. Estratégia e Abordagem de Testes</strong></summary>

<br>

Os testes serão realizados progressivamente, começando pela exploração manual da API e evoluindo até a automação e integração contínua.

### Etapa 1 — Exploração da API

Inicialmente, os endpoints serão analisados através do navegador e do Postman.

Durante essa etapa serão observados:

* Status HTTP;
* Estrutura JSON;
* Headers;
* Campos retornados;
* Tipos dos dados;
* Parâmetros disponíveis;
* Tempo de resposta;
* Relacionamento entre recursos.

### Etapa 2 — Execução Manual

Os casos de teste documentados serão executados utilizando o Postman.

Para cada cenário serão comparados:

```text
Resultado Esperado
        ↓
Execução da Request
        ↓
Resultado Obtido
        ↓
Aprovado / Reprovado / Investigação
```

### Etapa 3 — Assertions no Postman

Após a validação manual, serão adicionadas verificações automatizadas às requisições do Postman.

As assertions poderão validar:

* Status HTTP;
* Valores específicos;
* Campos obrigatórios;
* Tipos de dados;
* Conteúdo de arrays;
* Quantidade de resultados;
* Tempo de resposta.

### Etapa 4 — Execução via Newman

A Collection do Postman será executada através da linha de comando utilizando **Newman**.

Essa etapa permitirá:

* Executar toda a Collection de uma vez;
* Visualizar resultados no terminal;
* Gerar relatório HTML;
* Armazenar evidências da execução.

### Etapa 5 — Automação com Playwright

Os principais cenários serão implementados utilizando **Playwright com JavaScript**.

A organização prevista será:

```text
tests/
├── pokemon.spec.js
├── paginacao.spec.js
└── tipos.spec.js
```

Os testes automatizados deverão cobrir principalmente:

* Consultas de Pokémon;
* Cenários negativos;
* Paginação;
* Contrato;
* Integração;
* Tempo de resposta.

### Etapa 6 — Integração Contínua

Os testes automatizados serão integrados ao **GitHub Actions**.

A pipeline deverá executar os testes:

* Automaticamente a cada `push` na branch principal;
* Manualmente através do GitHub quando necessário.

Os relatórios de execução poderão ser armazenados como artifacts da pipeline.

</details>

<br>

<details>
<summary><strong>🗂️ 6. Casos de Teste Planejados</strong></summary>

<br>

Foram documentados **23 casos de teste**, divididos por categoria.

### 🟢 Positivos e Funcionais

| ID    | Cenário                                  |
| ----- | ---------------------------------------- |
| CT-01 | Consultar Pokémon pelo nome              |
| CT-02 | Consultar Pokémon pelo ID                |
| CT-03 | Validar tipo do Pikachu                  |
| CT-04 | Consultar Pokémon do tipo Fire           |
| CT-05 | Consultar Berry por ID                   |
| CT-06 | Validar quantidade de Pokémon retornados |

### 🟡 Negativos e Exploratórios

| ID    | Cenário                                        |
| ----- | ---------------------------------------------- |
| CT-07 | Consultar Pokémon inexistente                  |
| CT-08 | Consultar ID inexistente                       |
| CT-09 | Consultar Pokémon utilizando letras maiúsculas |
| CT-10 | Consultar endpoint sem informar Pokémon        |
| CT-11 | Consultar Pokémon utilizando ID negativo       |
| CT-12 | Consultar Pokémon com espaço codificado        |

### 📄 Paginação

| ID    | Cenário                           |
| ----- | --------------------------------- |
| CT-13 | Consultar primeira página         |
| CT-14 | Consultar segunda página          |
| CT-15 | Utilizar limit igual a zero       |
| CT-16 | Utilizar valor elevado no limit   |
| CT-17 | Navegar utilizando o campo next   |
| CT-18 | Utilizar texto no parâmetro limit |

### 📑 Contrato

| ID    | Cenário                                |
| ----- | -------------------------------------- |
| CT-19 | Validar campos obrigatórios de Pokémon |
| CT-20 | Validar campos não nulos               |

### 🔗 Integração

| ID    | Cenário                                   |
| ----- | ----------------------------------------- |
| CT-21 | Validar consistência entre Pokémon e tipo |
| CT-22 | Validar cadeia de evolução                |

### ⏱️ Tempo de Resposta

| ID    | Cenário                   |
| ----- | ------------------------- |
| CT-23 | Validar tempo de resposta |

A descrição completa de cada cenário está disponível em:

```text
docs/casos-de-teste.md
```

</details>

<br>

<details>
<summary><strong>💻 7. Ambiente de Testes</strong></summary>

<br>

### Ambiente da aplicação

| Item             | Informação                   |
| ---------------- | ---------------------------- |
| **Aplicação**    | PokéAPI                      |
| **Ambiente**     | Produção                     |
| **Base URL**     | `https://pokeapi.co/api/v2/` |
| **Protocolo**    | HTTPS                        |
| **Formato**      | JSON                         |
| **Autenticação** | Não requerida                |

### Ambiente de execução

Os testes serão executados localmente durante o desenvolvimento e posteriormente através do GitHub Actions.

A versão das ferramentas utilizadas poderá ser registrada durante a implementação final do projeto para garantir maior rastreabilidade.

</details>

<br>

<details>
<summary><strong>🛠️ 8. Ferramentas Utilizadas</strong></summary>

<br>

| Ferramenta         | Finalidade                                       |
| ------------------ | ------------------------------------------------ |
| **Postman**        | Exploração, criação e execução dos testes de API |
| **Newman**         | Execução das Collections do Postman via terminal |
| **Playwright**     | Automação dos testes de API                      |
| **JavaScript**     | Implementação dos testes automatizados           |
| **Node.js**        | Ambiente de execução                             |
| **Git**            | Controle de versão                               |
| **GitHub**         | Hospedagem e documentação do projeto             |
| **GitHub Actions** | Integração contínua                              |
| **Markdown**       | Documentação do projeto                          |

</details>

<br>

<details>
<summary><strong>✅ 9. Critérios de Aprovação e Reprovação</strong></summary>

<br>

### ✅ Aprovado

Um caso de teste será considerado **Aprovado** quando o comportamento obtido corresponder integralmente ao resultado esperado documentado.

Exemplos:

* Status HTTP correto;
* Campo esperado presente;
* Valor retornado correto;
* Quantidade de registros correta;
* Estrutura do JSON válida;
* Consistência entre endpoints preservada.

### ❌ Reprovado

Um caso será considerado **Reprovado** quando houver divergência entre o comportamento esperado e o resultado obtido.

Exemplos:

* Status HTTP diferente do esperado;
* Campo obrigatório ausente;
* Tipo de dado incorreto;
* Valor inconsistente;
* Erro interno inesperado;
* Informação divergente entre endpoints.

Um caso reprovado **não significa automaticamente que existe um bug**.

Antes de registrar um defeito será necessário analisar:

1. Documentação da API;
2. Objetivo do cenário;
3. Comportamento observado;
4. Reprodutibilidade;
5. Possíveis limitações conhecidas.

### 🔎 Em investigação

Será utilizado quando o objetivo do cenário for descobrir como a API trata determinada entrada.

Após a investigação, o resultado deverá ser documentado e classificado adequadamente.

</details>

<br>

<details>
<summary><strong>🚪 10. Critérios de Entrada</strong></summary>

<br>

A execução dos testes poderá ser iniciada quando os seguintes requisitos estiverem atendidos:

* PokéAPI disponível;
* Acesso à internet disponível;
* Postman instalado e configurado;
* Casos de teste documentados;
* Endpoints necessários identificados;
* Ambiente de desenvolvimento configurado.

Para a etapa de automação também será necessário:

* Node.js instalado;
* Dependências do projeto instaladas;
* Playwright configurado;
* Estrutura dos testes criada.

</details>

<br>

<details>
<summary><strong>🏁 11. Critérios de Saída</strong></summary>

<br>

A execução do projeto será considerada concluída quando:

* Todos os casos de teste planejados tiverem sido executados;
* Os resultados de execução estiverem registrados;
* Cenários reprovados tiverem sido analisados;
* Bugs identificados estiverem documentados;
* Evidências relevantes estiverem armazenadas;
* Collection do Postman estiver finalizada;
* Assertions estiverem implementadas;
* Collection estiver executando através do Newman;
* Principais cenários estiverem automatizados no Playwright;
* Testes automatizados estiverem executando corretamente;
* GitHub Actions estiver configurado;
* Pipeline estiver executando com sucesso;
* README refletir o estado real do projeto.

</details>

<br>

<details>
<summary><strong>🐛 12. Gerenciamento de Defeitos</strong></summary>

<br>

Comportamentos identificados como defeitos serão registrados no arquivo:

```text
docs/bugs-encontrados.md
```

Cada defeito deverá possuir, quando aplicável:

* ID;
* Título;
* Resumo;
* Ambiente;
* Método HTTP;
* Endpoint;
* Data da execução;
* Severidade;
* Prioridade;
* Pré-condições;
* Passos para reprodução;
* Resultado esperado;
* Resultado atual;
* Impacto;
* Evidência;
* Observações.

### Classificação

Os bugs deverão utilizar identificadores sequenciais:

```text
BUG-001
BUG-002
BUG-003
```

Sempre que possível, o bug deverá estar relacionado ao caso de teste que possibilitou sua identificação.

Exemplo:

```text
CT-11 → BUG-001
```

</details>

<br>

<details>
<summary><strong>📸 13. Evidências de Teste</strong></summary>

<br>

As evidências relevantes serão armazenadas no diretório:

```text
evidencias/
```

Poderão ser utilizadas como evidência:

* Capturas do Postman;
* Corpo das respostas;
* Status HTTP;
* Relatórios do Newman;
* Relatórios do Playwright;
* Capturas de bugs;
* Execuções do GitHub Actions.

### Padrão sugerido de nomenclatura

```text
ct-01-pikachu-200.png
ct-07-pokemon-inexistente.png
bug-001.png
relatorio-newman.png
relatorio-playwright.png
github-actions-success.png
```

Não será necessário armazenar screenshots de todas as requisições.

As evidências serão priorizadas para:

* Falhas;
* Bugs;
* Casos exploratórios relevantes;
* Relatórios de execução;
* Resultado final da automação;
* Pipeline de CI.

</details>

<br>

<details>
<summary><strong>⚠️ 14. Riscos e Limitações</strong></summary>

<br>

Como os testes são realizados contra uma API pública em ambiente de produção, existem fatores externos que podem afetar os resultados.

### Indisponibilidade da API

A PokéAPI pode apresentar indisponibilidade temporária.

Antes de registrar um defeito deverá ser confirmado se o problema está relacionado ao cenário testado ou à disponibilidade do serviço.

### Oscilação no tempo de resposta

O tempo de resposta pode variar devido a fatores como:

* Rede;
* Localização;
* Volume de usuários;
* Infraestrutura do serviço;
* Instabilidades temporárias.

Por esse motivo, uma única requisição acima do limite definido não deverá ser considerada automaticamente uma falha de performance.

### Mudanças na API

A estrutura ou comportamento dos endpoints poderá ser alterada pelos responsáveis pela PokéAPI.

Caso um teste anteriormente aprovado deixe de funcionar, deverá ser verificado se houve alteração na API antes de classificar o comportamento como defeito.

### Uso justo

Os testes deverão respeitar o uso responsável da API.

Não serão executados grandes volumes de requisições, loops excessivos, testes de carga ou stress.

</details>

<br>

<details>
<summary><strong>📦 15. Entregáveis</strong></summary>

<br>

Ao final do projeto deverão estar disponíveis no repositório:

### 📚 Documentação

* `README.md`
* `docs/plano-de-testes.md`
* `docs/casos-de-teste.md`
* `docs/bugs-encontrados.md`

### 📮 Postman

* Collection com os endpoints utilizados;
* Assertions implementadas;
* Collection exportada em JSON.

```text
postman/PokeAPI.postman_collection.json
```

### 🖥️ Newman

* Execução da Collection através da CLI;
* Relatório de execução.

### 🎭 Playwright

* Testes automatizados;
* Organização dos arquivos por domínio;
* Relatório HTML.

### 📸 Evidências

* Evidências de falhas relevantes;
* Evidências de bugs;
* Evidência dos relatórios;
* Evidência da execução CI.

### 🔄 Integração Contínua

Workflow localizado em:

```text
.github/workflows/testes.yml
```

### 🌐 GitHub

O repositório final deverá possuir:

* Histórico de commits organizado;
* Documentação completa;
* Instruções de execução;
* Pipeline funcionando;
* Resultados reais do projeto.

</details>

<br>

<details>
<summary><strong>📊 16. Status do Planejamento</strong></summary>

<br>

| Item                               | Status      |
| ---------------------------------- | ----------- |
| Objetivo definido                  | ✅ Concluído |
| Objeto de teste definido           | ✅ Concluído |
| Escopo definido                    | ✅ Concluído |
| Fora do escopo definido            | ✅ Concluído |
| Estratégia definida                | ✅ Concluído |
| Casos de teste planejados          | ✅ Concluído |
| Ambiente documentado               | ✅ Concluído |
| Ferramentas documentadas           | ✅ Concluído |
| Critérios de aprovação/reprovação  | ✅ Concluído |
| Critérios de entrada               | ✅ Concluído |
| Critérios de saída                 | ✅ Concluído |
| Gerenciamento de defeitos definido | ✅ Concluído |
| Estratégia de evidências definida  | ✅ Concluído |
| Riscos documentados                | ✅ Concluído |
| Entregáveis definidos              | ✅ Concluído |

> **Status do Plano de Testes:** ✅ Planejamento concluído — aguardando execução dos casos de teste.

</details>