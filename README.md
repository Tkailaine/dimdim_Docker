# DimDim - Sistema de Controle Financeiro (CP2 - Java & Docker)

Este projeto é uma API REST desenvolvida em **Spring Boot** para controle de transações financeiras, utilizando **Docker** e **Docker Compose** para orquestração de microserviços.

## 🚀 Tecnologias Utilizadas
* **Java 21** (JDK)
* **Spring Boot  4.x**
* **Spring Data JPA** (Hibernate)
* **MySQL 8.0**
* **Docker & Docker Compose**

---

## 🛠️ Scripts de Implementação (Docker)

A solução utiliza o Docker Compose para automatizar a infraestrutura. Abaixo estão os comandos que equivalem à criação manual de cada recurso:

### 1. Criação da Rede (Network)
A rede é do tipo `bridge`, permitindo a comunicação interna entre a API e o Banco de Dados.
* **Comando:** `docker network create dimdim-net` (Automatizado pelo Compose).

### 2. Criação do Volume (Persistência)
O volume garante que os dados do MySQL não sejam perdidos ao reiniciar os containers.
* **Comando:** `docker volume create mysql_data` (Automatizado pelo Compose).

### 3. Criação dos Containers
Os containers são criados com base nas imagens oficial (MySQL) e customizada (Java API).
* **Comando:** `docker-compose up -d --build`

---

## 📖 How To: Como implementar a solução

Siga os passos abaixo para rodar o projeto em sua máquina:

### Pré-requisitos
* Docker Desktop instalado e rodando.
* Maven instalado (ou via IDE Eclipse/IntelliJ).

### Passo a Passo

1.  **Gerar o pacote da aplicação:**
    Na raiz do projeto, execute o comando para gerar o arquivo `.jar`:
    ```bash
    mvn clean install -DskipTests
    ```

2.  **Subir a infraestrutura Docker:**
    Execute o comando do Compose para criar a rede, o volume e os containers:
    ```bash
    docker-compose up -d --build
    ```

3.  **Verificar o status:**
    Certifique-se de que os containers estão rodando:
    ```bash
    docker ps
    ```

4.  **Acessar a aplicação:**
    A API estará disponível no endereço:
    `http://localhost:8081/transacoes`
    (foi mudada a rota para evitar conflito com containers/aplicações locais existentes)

---

## 📡 Endpoints da API (CRUD)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| **GET** | `/transacoes` | Lista todas as transações |
| **POST** | `/transacoes` | Cria uma nova transação |
| **PUT** | `/transacoes/{id}` | Atualiza uma transação pelo ID |
| **DELETE** | `/transacoes/{id}` | Remove uma transação pelo ID |

**Exemplo de JSON para POST:**
```json
{
  "descricao": "Venda de Mentoria",
  "valor": 250.0,
  "tipo": "RECEITA"
}
```
