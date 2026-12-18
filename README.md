# Order Management API

API REST de gestão de pedidos desenvolvida com **Java** e **Spring Boot**, criada como evolução do projeto de console em Java puro + JDBC (`order-management-system`).

O objetivo deste projeto é consolidar fundamentos de desenvolvimento back-end — arquitetura em camadas, APIs REST, boas práticas de código e, nas próximas etapas, persistência relacional com PostgreSQL.

## Tecnologias utilizadas

- **Java 17**
- **Spring Boot 4.2.0**
- **Spring Web** (API REST, Tomcat embutido e serialização JSON com Jackson)
- **Maven** (via Maven Wrapper)

## Estrutura atual

```text
src/main/java/br/com/italo/order_management_api
├── controller
│   ├── ClienteController.java
│   └── ProdutoController.java
├── domain
│   ├── Cliente.java
│   └── Produto.java
└── OrderManagementApiApplication.java
```

## Endpoints disponíveis

Com a aplicação em execução na porta padrão (`8080`):

| Método | Endpoint    | Descrição                                      |
| :----- | :---------- | :--------------------------------------------- |
| `GET`  | `/produtos` | Retorna a lista de produtos (dados em memória) |
| `GET`  | `/clientes` | Retorna a lista de clientes (dados em memória) |

## Como executar localmente

### Pré-requisitos

- **Java 17** ou superior instalado
- **Git**

### Passo a passo

1. Clone o repositório:

```bash
git clone [https://github.com/italoesilva/order-management-api.git](https://github.com/italoesilva/order-management-api.git)
cd order-management-api
```

2. Execute a aplicação usando o Maven Wrapper:

- **Windows (PowerShell ou CMD):**

```bash
.\mvnw.cmd spring-boot:run
```

- **Linux / macOS:**

```bash
./mvnw spring-boot:run
```

3. Acesse no navegador (ou via Postman / Insomnia):

- `http://localhost:8080/produtos`
- `http://localhost:8080/clientes`

*(Também é possível rodar diretamente pelo IntelliJ IDEA executando a classe `OrderManagementApiApplication`.)*

## Roadmap

- [x] Configuração inicial com Spring Initializr e Maven Wrapper
- [x] Endpoints iniciais de leitura (`GET /produtos` e `GET /clientes`) com dados em memória
- [ ] Entidades `Pedido` e `ItemPedido` com regras de negócio
- [ ] Operações REST completas (`POST`, `PUT`, `DELETE`) e tratamento de status HTTP
- [ ] Persistência com Spring Data JPA e PostgreSQL
- [ ] DTOs, validação de entrada e tratamento global de exceções
- [ ] Testes automatizados e execução com Docker