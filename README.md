# 🛒 Mini Projeto Loja — C# e MySQL

## 📌 Sobre o Projeto

O **Mini Projeto Loja** consiste no desenvolvimento de um software simples para gerenciamento de produtos de mercado, utilizando **C#** com **Windows Forms** e banco de dados **MySQL**.

A aplicação permite cadastrar produtos por meio de um código e nome, consultar os produtos registrados no banco de dados e realizar baixas de unidades do estoque.

O sistema possui uma interface gráfica dividida em três telas principais: cadastro, venda e pesquisa de produtos.

Na tela de cadastro, o usuário pode informar o código e o nome de um produto. Ao realizar o cadastro, o sistema verifica se o produto já existe na base de dados e, caso seja um novo registro, armazena suas informações e atualiza sua quantidade no estoque.

Na tela de venda, é possível informar o código e o nome do produto para realizar uma baixa. O sistema verifica se o produto está cadastrado e se existe quantidade disponível antes de efetuar a operação.

A tela de pesquisa permite localizar produtos utilizando o código, o nome ou ambos simultaneamente.

O objetivo principal do projeto é demonstrar, na prática, a integração entre uma aplicação desktop desenvolvida em C# e um banco de dados MySQL, explorando operações de cadastro, consulta, exclusão e atualização de informações.

---

## 🛠️ Tecnologias Utilizadas

- **C#**: Linguagem de programação utilizada no desenvolvimento da aplicação.
- **.NET Framework**: Plataforma utilizada para execução e desenvolvimento do software.
- **Windows Forms**: Tecnologia utilizada para criação da interface gráfica.
- **MySQL**: Sistema gerenciador de banco de dados responsável pelo armazenamento das informações.
- **MySql.Data**: Biblioteca utilizada para estabelecer conexões e executar comandos SQL no MySQL.
- **SQL**: Linguagem utilizada para criação e manipulação das tabelas do banco de dados.

---

## ⚙️ Funcionalidades

### 📝 Cadastro de Produtos
- Cadastro de produtos utilizando código e nome.
- Verificação de produtos já cadastrados.
- Armazenamento dos produtos no banco de dados MySQL.
- Conversão dos dados informados para letras minúsculas.
- Remoção de espaços desnecessários antes e depois dos valores.
- Atualização automática da quantidade quando um produto já possui registro no estoque.
- Criação de um registro de quantidade quando o produto ainda não possui um.

### 🛒 Baixa de Produtos
- Consulta do produto pelo código e nome.
- Verificação da existência do produto no banco de dados.
- Verificação da quantidade disponível no estoque.
- Exclusão do registro correspondente na tabela de produtos.
- Redução de uma unidade na quantidade armazenada.
- Exibição de mensagens informando o resultado da operação.
- Identificação de produtos com quantidade igual a zero.

### 🔎 Pesquisa de Produtos
- Pesquisa utilizando o código do produto.
- Pesquisa utilizando o nome do produto.
- Pesquisa utilizando código e nome simultaneamente.
- Consulta diretamente no banco de dados MySQL.
- Exibição dos resultados na interface gráfica.
- Retorno das informações de código e nome dos produtos encontrados.

### 🗄️ Gerenciamento de Dados
- Armazenamento dos produtos cadastrados.
- Controle da quantidade de produtos.
- Atualização das quantidades no banco de dados.
- Consulta dos registros armazenados.
- Utilização de comandos SQL parametrizados.
- Separação das informações entre as tabelas `produtos` e `quantidade`.

---

## 🔄 Como Funciona?

O funcionamento da aplicação é dividido principalmente entre cadastro, baixa e pesquisa de produtos.

### 1. Processo de Cadastro
1. O usuário inicia a aplicação e acessa a tela principal.
2. O sistema disponibiliza campos para informar o código e o nome do produto.
3. O usuário preenche as informações necessárias.
4. O sistema remove espaços desnecessários e converte os valores para letras minúsculas.
5. Uma consulta é realizada no banco de dados para verificar se o produto já está cadastrado.
6. Caso o produto já exista, uma mensagem informando o problema é apresentada.
7. Caso seja um novo cadastro, o produto é inserido na tabela `produtos`.
8. O sistema consulta a tabela `quantidade` para verificar se já existe um registro daquele produto.
9. Se existir, a quantidade é incrementada em uma unidade.
10. Caso contrário, um novo registro é criado com quantidade inicial igual a `1`.
11. A quantidade atualizada é apresentada na tela.

### 2. Processo de Baixa
1. O usuário acessa a tela de venda.
2. Informa o código e o nome do produto.
3. O sistema verifica se o produto está cadastrado.
4. Uma consulta é realizada para identificar a quantidade disponível.
5. Caso a quantidade seja maior que zero, o sistema permite continuar.
6. O registro correspondente é removido da tabela `produtos`.
7. A quantidade armazenada na tabela `quantidade` é reduzida em uma unidade.
8. Caso a quantidade chegue a zero, uma mensagem de alerta é apresentada.
9. Ao final, o sistema informa se as operações foram realizadas corretamente.

### 3. Processo de Pesquisa
1. O usuário acessa a tela de pesquisa.
2. Pode informar o código, o nome ou ambos.
3. O sistema verifica quais campos foram preenchidos.
4. Uma consulta SQL é executada conforme os dados informados.
5. Os produtos encontrados são apresentados na interface.
6. Caso nenhum produto corresponda à pesquisa, uma mensagem de erro é exibida.

### 4. Consulta de Estoque
Na tela principal, existe a opção de visualizar os produtos cadastrados e suas respectivas quantidades.

Ao utilizar essa funcionalidade, o sistema consulta a tabela `quantidade` e apresenta os nomes dos produtos acompanhados de suas quantidades disponíveis.

---

## 📊 Fluxo de Funcionamento

```text
┌─────────────────────────────────┐
│          APLICAÇÃO C#           │
│                                 │
│          Windows Forms          │
│                                 │
│  ┌───────────────────────────┐  │
│  │      TELA DE CADASTRO     │  │
│  │                           │  │
│  │  Informar código          │  │
│  │  Informar nome            │  │
│  │  Verificar cadastro       │  │
│  │  Registrar produto        │  │
│  │  Atualizar quantidade     │  │
│  └─────────────┬─────────────┘  │
│                │                │
│  ┌─────────────▼─────────────┐  │
│  │       TELA DE VENDA       │  │
│  │                           │  │
│  │  Informar código          │  │
│  │  Informar nome            │  │
│  │  Verificar estoque        │  │
│  │  Realizar baixa           │  │
│  │  Atualizar quantidade     │  │
│  └─────────────┬─────────────┘  │
│                │                │
│  ┌─────────────▼─────────────┐  │
│  │      TELA DE PESQUISA     │  │
│  │                           │  │
│  │  Pesquisa por código      │  │
│  │  Pesquisa por nome        │  │
│  │  Consulta de produtos     │  │
│  │  Exibição dos resultados  │  │
│  └─────────────┬─────────────┘  │
└────────────────┼────────────────┘
                 │
                 │ MySql.Data
                 │
                 ▼
┌─────────────────────────────────┐
│          BANCO MYSQL            │
│                                 │
│  ┌───────────────────────────┐  │
│  │         produtos          │  │
│  │                           │  │
│  │  Código dos produtos      │  │
│  │  Nome dos produtos        │  │
│  └───────────────────────────┘  │
│                                 │
│  ┌───────────────────────────┐  │
│  │        quantidade         │  │
│  │                           │  │
│  │  Nome dos produtos        │  │
│  │  Quantidade em estoque    │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

---

## 📂 Estrutura do Projeto

```text
📁 mini_projeto_loja/
│
├── 📄 Program.cs
│
├── 📄 Conn.cs
│
├── 📄 Form1.cs
├── 📄 Form1.Designer.cs
│
├── 📄 Form2.cs
├── 📄 Form2.Designer.cs
│
├── 📄 Form3.cs
├── 📄 Form3.Designer.cs
│
└── 📁 Banco de Dados/
    └── 📄 loja_andre.sql
```

### Descrição dos Arquivos

| Arquivo | Descrição |
| :--- | :--- |
| `Program.cs` | Contém o ponto de entrada da aplicação e inicializa a tela principal. |
| `Conn.cs` | Centraliza as configurações e a string de conexão com o banco de dados MySQL. |
| `Form1.cs` | Implementa a tela principal, responsável pelo cadastro de produtos e consulta das quantidades em estoque. |
| `Form1.Designer.cs` | Contém os componentes visuais e a configuração da interface de cadastro. |
| `Form2.cs` | Implementa a tela de baixa de produtos, verificando os registros e atualizando as quantidades. |
| `Form2.Designer.cs` | Contém os componentes visuais da tela de baixa de produtos. |
| `Form3.cs` | Implementa a tela de pesquisa, permitindo localizar produtos pelo código e pelo nome. |
| `Form3.Designer.cs` | Contém os componentes visuais da tela de pesquisa. |
| `loja_andre.sql` | Script SQL responsável pela criação do banco de dados e das tabelas utilizadas pela aplicação. |

---

## 🗄️ Estrutura do Banco de Dados

O projeto utiliza um banco de dados MySQL chamado `loja_andre`, composto por duas tabelas principais.

### Tabela: `produtos`
Responsável pelo armazenamento dos produtos cadastrados.

| Campo | Descrição |
| :--- | :--- |
| `cd_id` | Identificador único e incremental do registro. |
| `cd_produto` | Código utilizado para identificar o produto. |
| `nm_produto` | Nome do produto cadastrado. |

### Tabela: `quantidade`
Responsável pelo armazenamento das quantidades disponíveis dos produtos.

| Campo | Descrição |
| :--- | :--- |
| `cd_id` | Identificador único e incremental do registro. |
| `nm_produto` | Nome do produto relacionado à quantidade. |
| `qt_produto` | Quantidade disponível do produto. |

### Relacionamento lógico
As duas tabelas utilizam o campo `nm_produto` para relacionar os produtos com suas respectivas quantidades.

> **Nota:** É importante observar que o banco de dados original não implementa uma chave estrangeira entre essas tabelas. O relacionamento é realizado diretamente pelas consultas SQL executadas pela aplicação.

---

## 💻 Como Executar o Projeto

### Pré-requisitos
Antes de executar a aplicação, é necessário possuir:

- Windows com suporte ao .NET Framework utilizado pelo projeto.
- Visual Studio com suporte a Windows Forms.
- Servidor MySQL instalado e em execução.
- MySQL Workbench ou outra ferramenta para gerenciamento do banco de dados.
- Biblioteca `MySql.Data` instalada no projeto.

> **Importante:** O servidor MySQL precisa estar ativo e o banco de dados deve estar configurado corretamente. Sem essa conexão, a aplicação não conseguirá realizar operações de cadastro, pesquisa e atualização.

### 1. Clone o repositório

```bash
git clone https://github.com/Raulnss/mini_projeto_loja.git
```

### 2. Entre na pasta do projeto

```bash
cd mini_projeto_loja
```

### 3. Configure o banco de dados
Abra o MySQL Workbench ou outra ferramenta de gerenciamento MySQL.

Execute o script SQL disponibilizado no projeto para criar o banco de dados `loja_andre` e suas respectivas tabelas.

O script utilizado é:

```sql
CREATE DATABASE IF NOT EXISTS `loja_andre`;

USE `loja_andre`;

DROP TABLE IF EXISTS `produtos`;

CREATE TABLE IF NOT EXISTS `produtos` (
    `cd_id` int NOT NULL AUTO_INCREMENT,
    `cd_produto` varchar(140) NOT NULL,
    `nm_produto` varchar(140) NOT NULL,
    PRIMARY KEY (`cd_id`, `cd_produto`)
);

DROP TABLE IF EXISTS `quantidade`;

CREATE TABLE IF NOT EXISTS `quantidade` (
    `cd_id` int NOT NULL AUTO_INCREMENT,
    `nm_produto` varchar(140) NOT NULL,
    `qt_produto` varchar(140) NOT NULL,
    PRIMARY KEY (`cd_id`)
);

COMMIT;
```

> **Atenção:** O script utiliza `DROP TABLE IF EXISTS`, portanto, executá-lo novamente poderá apagar os dados existentes nas tabelas.

### 4. Configure a conexão
Abra o arquivo `Conn.cs` e verifique as configurações de conexão:

```csharp
static private string servidor = "localhost";
static private string bancoDados = "loja_andre";
static private int porta = 3306;
static private string usuario = "root";
static private string senha = "";
```

Caso seu servidor MySQL utilize outras credenciais, altere os valores de usuário e senha conforme sua configuração.

### 5. Configure as dependências
Verifique se a biblioteca `MySql.Data` está instalada e referenciada no projeto.

Caso necessário, instale-a pelo **NuGet Package Manager** do Visual Studio.

### 6. Abra o projeto
Abra a solução ou o arquivo de projeto no Visual Studio.

Restaure as dependências necessárias e verifique se a conexão com o banco de dados está configurada corretamente.

### 7. Execute o sistema
Após realizar as configurações, compile e execute o projeto pelo Visual Studio.

A tela principal de cadastro será apresentada.

---

## ⚠️ Observações Importantes

- O projeto depende de um servidor MySQL ativo para funcionar.
- O banco de dados `loja_andre` precisa ser criado antes da execução.
- As credenciais de conexão devem corresponder à configuração do servidor MySQL.
- O sistema utiliza o nome do produto como referência para atualizar as quantidades.
- O cadastro e a baixa são realizados por meio de operações SQL independentes.
- A aplicação possui uma estrutura simples e não implementa um controle completo de transações entre as operações.
- Os campos de quantidade foram definidos como `VARCHAR` no banco de dados original. Em aplicações reais, seria mais adequado utilizar `INT`.
- O sistema não possui uma interface administrativa avançada.
- As credenciais do banco de dados estão diretamente no código-fonte e devem ser protegidas em aplicações de produção.
- O projeto possui finalidade educacional e demonstra conceitos básicos de gerenciamento de produtos e integração com bancos de dados.

---

## 🎯 Objetivo de Aprendizado

Este projeto foi desenvolvido com o propósito de praticar conceitos fundamentais do desenvolvimento de software, especialmente:

- Desenvolvimento de aplicações desktop utilizando C#.
- Criação de interfaces gráficas com Windows Forms.
- Integração entre C# e MySQL.
- Estabelecimento de conexões com bancos de dados.
- Execução de comandos SQL utilizando `MySql.Data`.
- Operações CRUD (Create, Read, Update e Delete).
- Cadastro e consulta de produtos.
- Controle básico de quantidades em estoque.
- Pesquisa de registros utilizando diferentes critérios.
- Utilização de parâmetros SQL.
- Manipulação de dados com C#.
- Tratamento básico de exceções.
- Separação de funcionalidades em diferentes formulários.

---

## 👨‍💻 Autor

Desenvolvido por **Raulnss** como projeto de estudo para praticar desenvolvimento desktop com C#, integração com MySQL, cadastro de produtos, controle básico de estoque e operações de consulta e manipulação de dados.

🔗 **Repositório:** [https://github.com/Raulnss/mini_projeto_loja](https://github.com/Raulnss/mini_projeto_loja)

⭐ Se este projeto foi útil para seus estudos, considere deixar uma estrela no repositório!
