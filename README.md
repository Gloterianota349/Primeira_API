# 🚀 Primeira API em PHP

Este projeto é uma **API RESTful** desenvolvida em **PHP**, com o objetivo de fornecer uma estrutura básica para operações CRUD (Criar, Ler, Atualizar e Deletar) em uma aplicação. A API serve como ponto de partida para quem deseja aprender sobre desenvolvimento de APIs utilizando PHP.

## 🛠️ Tecnologias Utilizadas

* **PHP**: Linguagem de programação utilizada para o desenvolvimento da API.
* **MySQL**: Banco de dados para armazenamento das informações.
* **Composer**: Gerenciador de dependências para PHP.
* **Apache**: Servidor web utilizado para hospedar a aplicação.

## 📁 Estrutura do Repositório

O repositório contém os seguintes diretórios e arquivos:

* `Config/`: Contém arquivos de configuração do banco de dados.
* `Controller/`: Controladores responsáveis pela lógica de negócios e interação com o banco de dados.
* `Model/`: Modelos que representam as entidades do sistema.
* `vendor/`: Dependências do Composer.
* `.htaccess`: Configurações do servidor Apache.
* `composer.json`: Arquivo de configuração do Composer.
* `index.php`: Ponto de entrada da aplicação.

## 🚀 Como Executar

1. Clone este repositório:

   ```bash
   git clone https://github.com/Gloterianota349/Primeira_API.git
   ```
2. Acesse o diretório do projeto:

   ```bash
   cd Primeira_API
   ```
3. Instale as dependências do Composer:

   ```bash
   composer install
   ```
4. Configure o banco de dados no arquivo `Config/database.php`.
5. Inicie o servidor Apache:

   ```bash
   php -S localhost:8000
   ```
6. Acesse a API através do navegador ou ferramentas como Postman em:

   ```
   http://localhost:8000
   ```

## 📚 Endpoints Disponíveis

A API oferece os seguintes endpoints:

* `GET /itens`: Retorna todos os itens.
* `GET /itens/{id}`: Retorna um item específico pelo ID.
* `POST /itens`: Cria um novo item.
* `PUT /itens/{id}`: Atualiza as informações de um item existente.
* `DELETE /itens/{id}`: Deleta um item pelo ID.

Se desejar, posso adicionar mais informações, como exemplos de requisições e respostas da API, ou detalhes sobre a estrutura do banco de dados. Gostaria de incluir algo mais?
