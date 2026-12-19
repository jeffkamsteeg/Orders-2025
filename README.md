# Orders-2025

Aplicación de gestión de pedidos construida con .NET. Proyecto en desarrollo: por ahora contiene la base del backend (API REST con acceso a datos) y la estructura inicial de un frontend en Blazor.

## Estructura de la solución

| Proyecto | Descripción |
|---|---|
| `Orders.Backend` | API REST en ASP.NET Core (.NET 8) con Entity Framework Core y SQL Server. Documentada con Swagger. |
| `Orders.Frontend` | Interfaz web en Blazor con MudBlazor. Hoy tiene la estructura base. |
| `Orders.Shared` | Entidades y respuestas compartidas (`Category`, `Country`, `ActionResponse`). |

## Lo que ya incluye

- CRUD genérico para catálogos de **categorías** y **países** (`GET`, `GET {id}`, `POST`, `PUT`, `DELETE`) mediante un controlador genérico reutilizable.
- Patrón **Repository** y **Unit of Work** genéricos para el acceso a datos.
- Migraciones de Entity Framework Core (base inicial y categorías).
- Carga inicial de datos (`SeedDb`) para países y categorías.
- Documentación interactiva de la API con Swagger.

## Tecnologías

C# · .NET · ASP.NET Core Web API · Entity Framework Core · SQL Server · Swagger · Blazor · MudBlazor

## Cómo ejecutarlo

1. Requisitos: SDK de .NET y una instancia de SQL Server.
2. Configura la cadena de conexión en `Orders/Orders.Backend/appsettings.json`.
3. Desde la carpeta `Orders/Orders.Backend`, aplica las migraciones: `dotnet ef database update`.
4. Ejecuta el backend con `dotnet run` y abre Swagger en el navegador.
5. Para el frontend, ejecuta `dotnet run` en `Orders/Orders.Frontend`.

## Autor

Jeffry Kamsteeg Rodiño, Ingeniero de Software. LinkedIn: linkedin.com/in/jeffrykamsteeg
