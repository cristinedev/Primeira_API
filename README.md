## Estrutura e explicação das classes

Este projeto implementa uma API minimal em .NET 10 para gerenciar pessoas (CRUD). A seguir estão as principais classes/arquivos e suas responsabilidades.

### `Program.cs`
Ponto de entrada da aplicação. Configura serviços e pipeline:
- Registra serviços do ASP.NET (Swagger, controllers).
- Registra o `DbContext` (deve usar `AddDbContext<Person.Data.PersonContext>` para integração correta com EF Core).
- Mapeia rotas definidas em `PersonRoutes` e executa a aplicação.

### `Routes/PersonRoutes.cs`
Define as rotas HTTP em grupo `person` usando minimal APIs:
- `POST /person` — cria uma nova pessoa a partir do body (`PersonRequest`).
- `GET /person` — retorna a lista de pessoas.
- `PUT /person/{id:guid}` — altera o nome de uma pessoa existente.
- `DELETE /person/{id:guid}` — remove uma pessoa.
Cada endpoint injeta `PersonContext` para acessar o banco.

### `Models/PersonModel.cs`
Modelo de domínio persistido pelo EF Core. Provê:
- Propriedades (ex.: `Id`, `Name`, timestamps se houver).
- Lógica de negócio simples (ex.: método `ChangeName` para alterar o nome).

### `Models/PersonRequest.cs`
DTO usado nas requisições HTTP (entrada). Contém os campos esperados pelo cliente (por exemplo, `name`) e validações simples, quando aplicável.

### `Data/PersonContext.cs`
`DbContext` do EF Core que expõe o `DbSet<PersonModel>` (`People`).
- Atualmente usa `OnConfiguring` como fallback para `UseSqlite("Data Source=person.sqlite")`.
- Recomenda-se expor um construtor público `PersonContext(DbContextOptions<PersonContext> options)` e registrar via `AddDbContext` no `Program.cs` para que as ferramentas de design (migrations) funcionem corretamente.

### `Data/PersonFactory.cs` (fábrica de design-time)
Implementa `IDesignTimeDbContextFactory<PersonContext>` (fábrica para tempo de design). Isso permite que o `dotnet ef` crie o contexto quando a aplicação usa minimal APIs ou quando o EF não consegue inicializar o `Program.cs`.

### `Migrations/`
Contém as migrations geradas (ex.: `20251127011427_Init.cs`). Representam o histórico de alterações do esquema do banco.

## Endpoints (resumo e exemplos)

- POST `/person`  
  Body JSON: `{ "name": "Nome da Pessoa" }`  
  Exemplo cURL:curl -X POST http://localhost:5000/person -H "Content-Type: application/json" -d '{"name":"Maria"}'
- 
- GET `/person`  
  Retorna: `200 OK` com lista de pessoas (JSON).

- PUT `/person/{id}`  
  Body JSON: `{ "name": "Nome Atualizado" }`  
  Exemplo cURL: curl -X PUT http://localhost:5000/person/123e4567-e89b-12d3-a456-426614174000 -H "Content-Type: application/json" -d '{"name":"Joana"}'

- DELETE `/person/{id}`  
  Exemplo cURL: curl -X DELETE http://localhost:5000/person/123e4567-e89b-12d3-a456-426614174000

