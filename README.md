<!-- ProKPI Backend - README -->
# 📌 ProKPI Backend

![Laravel 11](https://img.shields.io/badge/Laravel-11.x-red)
![PHP 8.2](https://img.shields.io/badge/PHP-8.2-blue)
![Sanctum](https://img.shields.io/badge/Sanctum-Auth-green)
![SQLite](https://img.shields.io/badge/Database-SQLite-lightgrey)

API REST construída com Laravel 11, usando autenticação por tokens com Laravel Sanctum e banco SQLite para desenvolvimento leve. Projetada com foco em clareza, boas práticas e fácil extensão para módulos de KPI.

---

## 📋 Sumário
- [Recursos](#-recursos)
- [Stack Tecnológica](#-stack-tecnologica)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação Rápida](#-instalação-rápida)
- [Configuração do Banco (SQLite)](#-configuração-do-banco-sqlite)
- [Migrations](#-migrations)
- [Endpoints Principais](#-endpoints-principais)
- [Autenticação](#-autenticação)
- [Padrão de Commits](#-padrão-de-commits)
- [Roadmap](#-roadmap)
- [Contribuição](#-contribuição)
- [Autor e Licença](#-autor-e-licença)

---

## ⭐ Recursos
- Autenticação com Laravel Sanctum (tokens pessoais)
- Estrutura para gerenciar usuários
- Preparado para adicionar módulos de Indicadores (KPI)

## 🔧 Stack Tecnológica
- **PHP** 8.2
- **Laravel** 11.x
- **Laravel Sanctum** 3.x
- **SQLite** (para desenvolvimento)
- **Composer** para dependências

## ✅ Pré-requisitos
- PHP >= 8.2
- Composer
- Extensões PHP necessárias para Laravel (p. ex. PDO, mbstring, OpenSSL)

## 🚀 Instalação Rápida
No terminal (PowerShell):

```powershell
git clone https://github.com/SEU_USUARIO/ProKPI_Back.git
cd ProKPI_Back
composer install
cp .env.example .env
php artisan key:generate
```

## 🗄️ Configuração do Banco (SQLite)
No arquivo `.env` defina o driver e o caminho:

```
DB_CONNECTION=sqlite
DB_DATABASE=database/database.sqlite
```

Se o arquivo não existir, crie-o:

```powershell
New-Item -ItemType File -Path database\database.sqlite
```

## 🔁 Rodando as Migrations

```powershell
php artisan migrate
```

## 📡 Endpoints Principais (Exemplos)

- Registrar usuário
  - URL: `POST /api/register`
  - Body JSON:

```json
{
  "name": "Haroldo",
  "email": "haroldo@example.com",
  "password": "123456",
  "password_confirmation": "123456"
}
```

- Login
  - URL: `POST /api/login`
  - Body JSON:

```json
{
  "email": "haroldo@example.com",
  "password": "123456"
}
```

Resposta de sucesso (exemplo):

```json
{
  "message": "Login realizado",
  "token": "1|asdj9823u1298...",
  "user": { "id": 1, "name": "Haroldo", "email": "haroldo@example.com" }
}
```

- Logout
  - URL: `POST /api/logout`
  - Header necessário: `Authorization: Bearer SEU_TOKEN`

Resposta de sucesso:

```json
{ "message": "Logout realizado com sucesso" }
```

## 🔐 Autenticação e Rotas Protegidas
Use middleware Sanctum em suas rotas protegidas:

```php
Route::middleware('auth:sanctum')->group(function () {
    // Rotas protegidas aqui
});
```

Envie o token no header:

```
Authorization: Bearer SEU_TOKEN_AQUI
```

## 🧪 Testes e Ferramentas
- Recomendado usar Postman ou Insomnia para testar a API.
- Envie Body como `raw` → `application/json`.

## ✍️ Padrão de Commits (Convencional)

- `feat`: nova funcionalidade
- `fix`: correção de bug
- `refactor`: melhoria interna
- `docs`: mudanças em documentação
- `chore`: tarefas menores
- `BREAKING CHANGE`: alterações que quebram compatibilidade

Exemplo:

```bash
git commit -m "feat(auth): adiciona login com Sanctum"
```

## 🎯 Roadmap (Próximos Passos)

- Criar endpoints CRUD para indicadores (KPI)
- Implementar controle de papéis (Admin / User)
- Documentação Swagger/OpenAPI
- Logging com Monolog
- Adicionar testes automatizados (Pest ou PHPUnit)

## 🤝 Contribuição
Contribuições são bem-vindas! Abra uma issue ou envie um pull request com uma descrição clara das mudanças.

## 👨‍💻 Autor
Haroldo Alcobaças — Backend Developer, Engenharia de Software — Belo Horizonte, MG

## 📄 Licença
Este projeto está licenciado sob a MIT License.

---