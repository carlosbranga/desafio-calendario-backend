# Desafio Técnico - Calendário (Backend API)

API RESTful desenvolvida em Laravel para gerenciar os eventos de um calendário. Fornece endpoints para operações de CRUD (Criar, Ler, Atualizar, Deletar).

## Tecnologias Utilizadas
- Laravel 11
- PHP 8.1+
- Eloquent ORM
- MySQL (ou MariaDB, via XAMPP)

## Como Executar o Projeto

1.  **Clone o repositório:**
    `git clone https://github.com/carlosbranga/desafio-calendario-backend.git`

2.  **Navegue até a pasta do projeto:**
    `cd desafio-calendario-backend`

3.  **Instale as dependências do Composer:**
    `composer install`

4.  **Crie o arquivo de ambiente:**
    `cp .env.example .env`

5.  **Crie um banco de dados MySQL** (ex: via XAMPP/phpMyAdmin) com o nome `meu_calendario_ti`.

6.  **Configure suas credenciais do banco de dados** no arquivo `.env` (para XAMPP, o usuário é `root` e a senha é vazia):
    `DB_DATABASE=meu_calendario_ti`
    `DB_USERNAME=root`
    `DB_PASSWORD=`

7.  **Gere a chave da aplicação:**
    `php artisan key:generate`

8.  **Execute as migrations para criar as tabelas:**
    `php artisan migrate`

9.  **Inicie o servidor:**
    `php artisan serve`

A API estará disponível em `http://127.0.0.1:8000`.
