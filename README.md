# 🧪 QA PokéAPI

QA PokéAPI é um projeto de **Quality Assurance** desenvolvido para praticar e demonstrar testes de API REST utilizando a [PokéAPI](https://pokeapi.co/).

O projeto contempla a criação e documentação de cenários de teste, testes exploratórios no Postman, validações automatizadas, testes de contrato e integração entre endpoints, além da execução automática dos testes através de CI.

---

## 🌟 Cobertura de Testes

Os testes foram elaborados para validar diferentes comportamentos da API, incluindo:

* ✅ Caminhos felizes
* ❌ Caminhos alternativos e cenários de erro
* 🔢 Busca de Pokémon por nome e ID
* 📄 Paginação e navegação entre resultados
* 🔎 Validação de dados retornados
* 📑 Validação de contrato da API
* 🔗 Consistência entre diferentes endpoints
* 🧬 Validação de cadeias de evolução
* ⏱️ Tempo de resposta
* 🐛 Identificação e documentação de bugs e inconsistências

---

## 💫 Tecnologias Utilizadas

* 📮 **Postman** – Criação, organização e execução dos testes de API
* 🧪 **Playwright** – Automação dos testes de API utilizando JavaScript
* 🖥️ **Newman** – Execução das collections do Postman via linha de comando
* 🟢 **Node.js** – Ambiente utilizado para execução das ferramentas de automação
* 🔄 **GitHub Actions** – Execução automática dos testes através de CI
* 🐙 **Git & GitHub** – Versionamento e documentação do projeto

---

## 🎯 Cenários de Teste

Os cenários foram divididos em diferentes níveis para explorar progressivamente o comportamento da API.

### 🟢 Caminho Feliz

Validação dos principais fluxos esperados da aplicação, como:

* Busca de Pokémon por nome
* Busca de Pokémon por ID
* Validação dos tipos de um Pokémon
* Consulta de tipos
* Consulta de berries
* Validação de quantidade de resultados

### 🟡 Caminho Alternativo e Erros

Validação do comportamento da API ao receber dados inválidos ou inesperados, como:

* Pokémon inexistente
* ID inexistente
* Nome utilizando letras maiúsculas
* Parâmetros vazios
* IDs negativos
* Caracteres codificados na URL

### 📄 Paginação

Validação dos parâmetros utilizados para navegar pelos resultados da API:

* `limit`
* `offset`
* `next`
* `previous`

Também são avaliados valores inválidos e limites dos parâmetros.

### 🔴 Contrato e Integração

Validações relacionadas à estrutura e consistência dos dados retornados pela API:

* Presença dos campos obrigatórios
* Tipos corretos dos campos
* Campos que não devem ser nulos
* Consistência entre Pokémon e seus tipos
* Cadeias de evolução
* Tempo de resposta das requisições

---

## 📁 Estrutura do Projeto

```text
qa-pokeapi-testes/
├── README.md
├── docs/
│   ├── plano-de-testes.md
│   ├── casos-de-teste.md
│   └── bugs-encontrados.md
├── postman/
│   └── PokeAPI.postman_collection.json
├── tests/
│   ├── pokemon.spec.js
│   ├── paginacao.spec.js
│   └── tipos.spec.js
├── evidencias/
├── .github/
│   └── workflows/
│       └── testes.yml
└── package.json
```

---

## 🪄 Como Executar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/QA-Pokeapi-Testes.git
```

### 2. Acesse a pasta do projeto

```bash
cd QA-Pokeapi-Testes
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Execute os testes automatizados

```bash
npx playwright test
```

### 5. Gere o relatório HTML

```bash
npx playwright test --reporter=html
```

Para visualizar o relatório:

```bash
npx playwright show-report
```

---

## 📮 Testes com Postman

Os testes exploratórios e funcionais também são organizados em uma Collection do Postman.

A Collection contém requisições e assertions para validar:

* Status HTTP
* Conteúdo das respostas
* Tipos dos Pokémon
* Paginação
* Tempo de resposta
* Tratamento de dados inválidos

A Collection utilizada no projeto pode ser encontrada em:

```text
postman/PokeAPI.postman_collection.json
```

---

## 🖥️ Execução com Newman

A Collection do Postman também pode ser executada através do terminal utilizando Newman.

```bash
newman run postman/PokeAPI.postman_collection.json
```

---

## 🐛 Bugs e Inconsistências

Durante a execução dos testes, comportamentos inesperados encontrados na API são documentados contendo:

* Descrição do problema
* Severidade
* Prioridade
* Ambiente
* Passos para reprodução
* Resultado esperado
* Resultado obtido
* Impacto
* Evidências

Os registros podem ser encontrados em:

```text
docs/bugs-encontrados.md
```

---

## 📸 Evidências

As evidências das execuções dos testes e dos comportamentos encontrados durante o projeto são armazenadas na pasta:

```text
evidence/
```

---

## 🔄 Integração Contínua

O projeto utiliza **GitHub Actions** para executar automaticamente os testes.

A pipeline é executada a cada `push` realizado na branch principal e também pode ser iniciada manualmente pelo GitHub.

Ao final da execução, o relatório do Playwright é armazenado como artefato da pipeline.

---

## 🌸 Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de praticar e demonstrar conhecimentos de **Quality Assurance aplicados a testes de API REST**.

Durante o desenvolvimento são exploradas diferentes etapas do processo de testes, desde a análise dos endpoints e criação dos cenários até a automação e integração contínua.

O projeto utiliza a PokéAPI como objeto de estudo, permitindo trabalhar com diferentes recursos, parâmetros, estruturas JSON e relacionamentos entre endpoints enquanto são aplicadas técnicas de testes funcionais, negativos, de integração, contrato e paginação.
