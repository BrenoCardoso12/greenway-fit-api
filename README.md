# Greenway Fit API 🏋️‍♀️

![Java](https://img.shields.io/badge/Java-17-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-success)
![License](https://img.shields.io/badge/license-MIT-informational)

API REST para gestão de academia **Greenway Fit** (alunos, planos, treinos e pagamentos), seguindo **arquitetura em camadas** (Controller → Service → Repository), **DTOs**, **JPA/Hibernate** e **documentação automática** com Swagger/OpenAPI.

## Sumário
- [Stack](#stack)
- [Requisitos](#requisitos)
- [Como rodar](#como-rodar)
- [Ambiente (variáveis)](#ambiente-variáveis)
- [Testes](#testes)
- [Swagger/OpenAPI](#documentação-swaggeropenapi)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Padrões adotados](#padrões-adotados)
- [Endpoints principais](#endpoints-principais)
- [Versionamento de API](#versionamento-de-api)
- [Contribuição](#contribuição)
- [Licença](#licença)

## Stack
- Java 17+
- Spring Boot 3.x
- Spring Web, Spring Data JPA, Validation
- Banco: H2/PostgreSQL/MySQL (ajuste no `application.yml`/`application.properties`)
- Swagger/OpenAPI (springdoc-openapi)
- Testes com JUnit/Jupiter e Mockito

## Requisitos
- Java 17+ instalado
- Maven 3.9+
- Git

## Como rodar

### Com Maven
1. Instale o **Java 17+** e **Maven 3.9+**.
2. No terminal, na raiz do projeto:
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```
3. Para rodar testes:
   ```bash
   mvn test
   ```
4. Gerar JAR:
   ```bash
   mvn -DskipTests package
   java -jar target/*.jar
   ```


## Ambiente (variáveis)
Crie um arquivo `src/main/resources/application-local.yml` (ou use `application.properties`) para configurar porta, banco etc. Exemplo (H2):
```yaml
spring:
  datasource:
    url: jdbc:h2:mem:greenwaydb;DB_CLOSE_DELAY=-1;MODE=PostgreSQL
    username: sa
    password: ""
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
server:
  port: 8081
```

Para PostgreSQL:
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/greenwayfit
    username: postgres
    password: postgres
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
server:
  port: 8081
```

## Testes
- Unitários e de serviço: `mvn test` / `./gradlew test`  
- Testes de integração (se aplicável): perfis `test` + banco em memória.  
- Cobertura: plug-in Jacoco (opcional).


### Documentação (Swagger/OpenAPI)
Depois de subir a aplicação, acesse:
- **Swagger UI**: `http://localhost:8080/swagger-ui/index.html`
- **OpenAPI (JSON)**: `http://localhost:8080/v3/api-docs`

> Se a UI estiver em inglês, você pode internacionalizar as descrições dos endpoints/DTOs usando `@Operation`, `@Schema` e mensagens do `messages.properties`.


## Estrutura de pastas
```
br.com.greenwayfit  # pacote base (src/main/java)
├─ controller/             # Controllers REST (v1)
├─ service/                # Regras de negócio
├─ repository/             # Interfaces JPA
├─ domain/model/           # Entidades (@Entity)
├─ domain/dto/             # DTOs de entrada/saída
└─ config/                 # CORS, i18n, OpenAPI, etc.

src/test/java/...          # Testes
```

## Padrões adotados
- **Arquitetura em camadas** (Controller → Service → Repository)
- **DTOs** para requests/responses; **MapStruct**/manual mapping
- **Validações** com `jakarta.validation` (`@NotNull`, `@Size`, etc.)
- **Tratamento de erros** centralizado com `@ControllerAdvice`
- **Paginação/ordenação** com `Pageable`
- **CORS** habilitado (se front consumir diretamente)

## Endpoints principais
> Ajuste de acordo com o projeto. Exemplos (versão **/api/v1**):
- `POST /api/v1/alunos` — cria aluno
- `GET /api/v1/alunos` — lista (paginado)
- `GET /api/v1/alunos/<built-in function id>` — detalha
- `PUT /api/v1/alunos/<built-in function id>` — atualiza
- `DELETE /api/v1/alunos/<built-in function id>` — remove

- `POST /api/v1/planos` — cria plano
- `POST /api/v1/treinos` — cria treino
- `POST /api/v1/pagamentos` — registra pagamento

## Versionamento de API
- Prefixo de versão: `/api/v1/...`
- Evolução: `v2`, `v3` quando houver breaking changes.

## Contribuição
1. Faça um fork e crie uma branch: `feat/minha-feature`
2. Rode os testes antes do commit
3. Abra um PR descrevendo a motivação e screenshots (se aplicável)

## Licença
MIT — veja `LICENSE`.
