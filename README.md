# 🧪 Rick and Morty API — Java & Maven

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![API REST](https://img.shields.io/badge/API-REST-4CAF50?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)

Projeto acadêmico desenvolvido em **Java com Maven**, com o objetivo de consumir a [Rick and Morty API](https://rickandmortyapi.com/) por meio de requisições HTTP, permitindo consultar informações de personagens, localizações e episódios diretamente pelo terminal.

---

## 📌 Sobre o projeto

O projeto consiste em uma aplicação Java que realiza consultas a uma API REST externa, utilizando endpoints específicos para recuperar informações do universo da série Rick and Morty.

A aplicação apresenta um menu interativo no terminal, no qual o usuário pode selecionar o tipo de informação que deseja consultar e informar o identificador (ID) correspondente.

As respostas recebidas em formato JSON são convertidas em objetos Java por meio da biblioteca Gson, permitindo apresentar os dados de maneira organizada e facilitar sua manipulação dentro da aplicação.

O desenvolvimento foi realizado como parte de uma atividade acadêmica do curso de **Análise e Desenvolvimento de Sistemas — FIAP**, com foco na integração de aplicações Java com serviços externos.

## 🚀 Funcionalidades

- **Consulta de personagens:** busca informações como nome, status, espécie, tipo e gênero.
- **Consulta de localizações:** recupera nome, tipo e dimensão de determinada localização.
- **Consulta de episódios:** apresenta informações como nome, data de exibição e código do episódio.
- **Menu interativo:** permite selecionar o tipo de consulta diretamente pelo terminal.
- **Validação de opções:** verifica as opções informadas pelo usuário e permite realizar uma nova escolha quando necessário.
- **Conversão de JSON:** transforma as respostas da API em objetos Java utilizando Gson.

## 🛠️ Tecnologias e bibliotecas

| Tecnologia | Finalidade |
|---|---|
| Java | Linguagem utilizada no desenvolvimento. |
| Maven | Gerenciamento do projeto e de suas dependências. |
| Apache HttpClient | Realização das requisições HTTP à API. |
| Gson | Conversão dos dados JSON em objetos Java. |
| Rick and Morty API | Serviço externo responsável por fornecer os dados. |

## 📂 Estrutura do projeto

A aplicação foi organizada em pacotes para separar as responsabilidades e facilitar a manutenção do código.

```text
src/
└── main/
    └── java/
        └── br/
            └── com/
                └── fiap/
                    ├── api/
                    │   ├── Personagem.java
                    │   ├── Localizacao.java
                    │   └── Episodio.java
                    │
                    ├── services/
                    │   └── RickMortyService.java
                    │
                    └── main/
                        └── TesteRickMortyService.java

pom.xml
```

### Organização dos pacotes

- **`br.com.fiap.api`:** contém as classes de modelo responsáveis por representar os dados recebidos da API.
- **`br.com.fiap.services`:** contém a classe `RickMortyService`, responsável pelas requisições HTTP e consultas aos endpoints.
- **`br.com.fiap.main`:** contém a classe principal `TesteRickMortyService`, responsável pela execução da aplicação e interação com o usuário.
- **`pom.xml`:** arquivo de configuração do Maven, responsável pelo gerenciamento das dependências e configurações do projeto.

## ⚙️ Como executar o projeto

### Pré-requisitos

Antes de executar a aplicação, certifique-se de possuir:

- [Java JDK](https://www.oracle.com/java/technologies/downloads/) instalado.
- [Apache Maven](https://maven.apache.org/download.cgi) instalado e configurado.
- Conexão com a internet para acessar a API externa.

### 1. Clone o repositório

```bash
git clone https://github.com/igorblacconaro/RickAndMortyApi-java.git
```

### 2. Acesse a pasta do projeto

```bash
cd RickAndMortyApi-java
```

### 3. Compile o projeto

```bash
mvn clean package
```

O Maven ficará responsável por resolver as dependências configuradas no projeto e realizar a compilação.

### 4. Execute a aplicação

A execução pode ser realizada diretamente pela sua IDE, selecionando a classe principal:

```text
br.com.fiap.main.TesteRickMortyService
```

> **Observação:** a execução pelo terminal utilizando Maven também pode ser disponibilizada caso o plugin de execução esteja configurado no `pom.xml`.

## 💻 Como utilizar

Após iniciar a aplicação, um menu será apresentado no terminal para que o usuário escolha o tipo de informação que deseja consultar.

O funcionamento segue as seguintes etapas:

1. Selecione a opção correspondente à consulta desejada.
2. Informe o ID do personagem, localização ou episódio.
3. A aplicação realiza a requisição HTTP ao endpoint correspondente.
4. A API retorna os dados solicitados em formato JSON.
5. O Gson converte a resposta em um objeto Java.
6. As informações são apresentadas diretamente no terminal.

## 🌐 API e endpoints utilizados

O projeto utiliza a [Rick and Morty API](https://rickandmortyapi.com/documentation), uma API REST pública que disponibiliza informações sobre personagens, localizações e episódios da série.

Os endpoints utilizados são:

| Consulta | Endpoint |
|---|---|
| Personagens | `https://rickandmortyapi.com/api/character/{id}` |
| Localizações | `https://rickandmortyapi.com/api/location/{id}` |
| Episódios | `https://rickandmortyapi.com/api/episode/{id}` |

O parâmetro `{id}` deve ser substituído pelo identificador do registro que deseja consultar.

**Exemplo de requisição:**

```http
GET https://rickandmortyapi.com/api/character/1
```

Essa requisição retorna os dados do personagem correspondente ao ID informado.

Documentação oficial: https://rickandmortyapi.com/documentation

## 🔄 Funcionamento técnico

O fluxo de execução da aplicação foi desenvolvido utilizando a integração entre Java, Apache HttpClient e Gson.

De maneira simplificada, o processo acontece da seguinte forma:

```text
Usuário
   |
   v
Menu interativo no terminal
   |
   v
Escolha do tipo de consulta e ID
   |
   v
RickMortyService
   |
   v
Requisição HTTP (HttpClient)
   |
   v
Rick and Morty API
   |
   v
Resposta em formato JSON
   |
   v
Conversão com Gson
   |
   v
Objeto Java correspondente
   |
   v
Exibição dos dados no terminal
```

Essa organização permite separar a interação com o usuário, a comunicação com a API e a representação dos dados, tornando o código mais organizado e facilitando futuras evoluções.

## 🎓 Objetivos de aprendizagem

O desenvolvimento deste projeto proporcionou a aplicação prática de conceitos importantes para o desenvolvimento de software, como:

- Consumo de APIs REST.
- Realização de requisições HTTP.
- Manipulação e conversão de dados JSON.
- Programação orientada a objetos com Java.
- Organização de projetos utilizando Maven.
- Separação de responsabilidades por meio de pacotes e classes.
- Integração com serviços e fontes de dados externas.

## ⚖️ Licença e créditos

Este projeto foi desenvolvido exclusivamente para **fins acadêmicos e educacionais**, como parte das atividades do curso de Análise e Desenvolvimento de Sistemas da FIAP.

A aplicação utiliza a [Rick and Morty API](https://rickandmortyapi.com/), um serviço externo e independente deste projeto. Os dados, personagens e demais conteúdos relacionados à série pertencem aos seus respectivos titulares.

Este repositório não possui vínculo oficial, parceria ou afiliação com os criadores da série Rick and Morty ou com os responsáveis pela API.

O projeto não possui finalidade comercial e tem como único objetivo demonstrar conhecimentos técnicos adquiridos durante o desenvolvimento acadêmico.

---

**Desenvolvido por [Igor Blacconaro Santos](https://github.com/igorblacconaro)**

*FIAP — Análise e Desenvolvimento de Sistemas*
