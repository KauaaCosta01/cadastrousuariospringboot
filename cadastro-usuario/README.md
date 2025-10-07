# Cadastro de Usuários - API REST com Spring Boot

Projeto desenvolvido com o objetivo de estudar e praticar conceitos fundamentais de **desenvolvimento backend com Spring Boot**, aplicando boas práticas de arquitetura e persistência de dados.

---

## 🚀 Funcionalidades

A API permite realizar operações básicas de CRUD (Create, Read, Update, Delete) sobre usuários.

- **Cadastrar Usuário** (`POST /usuario`)
- **Buscar Usuário por E-mail** (`GET /usuario?email=...`)
- **Atualizar Usuário** (`PUT /usuario?email=...`)
- **Deletar Usuário** (`DELETE /usuario?email=...`)

---

## 🧠 Tecnologias Utilizadas

- **Java 17+**
- **Spring Boot 3+**
- **Spring Data JPA**
- **Lombok**
- **H2 Database (em memória)**
- **Maven**
- **IntelliJ IDEA / VS Code**
- **Git & GitHub** para versionamento

---

## 🏗️ Estrutura do Projeto

com.kauadev.cadastro_usuario
├── business
│ └── UsuarioService.java
├── controller
│ └── UsuarioController.java
├── infrastructure
│ ├── entitys
│ │ └── Usuario.java
│ └── repository
│ └── UsuarioRepository.java


## 🔧 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/kauadev/cadastro-usuario.git