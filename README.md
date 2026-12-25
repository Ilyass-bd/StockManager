# StockManager

A REST API in .NET 8 for following stocks: browse and manage stocks, comment on them and keep a personal portfolio.

**Built with:** ASP.NET Core Web API, Entity Framework Core, SQL Server, ASP.NET Core Identity, JWT and Swagger.

## Features

- Registration and login that return a JWT
- Stock list with filtering by symbol or company name, sorting and pagination
- Comments attached to a stock
- A portfolio for each signed-in user
- Repository pattern with DTOs and mappers

## Run it

You need the .NET 8 SDK and SQL Server (Express is enough).

1. Clone the repository and go to the API folder.

```powershell
git clone https://github.com/Ilyass-bd/StockManager.git
cd StockManager/api
```

2. In `appsettings.json`, set `ConnectionStrings:DefaultConnection` to your own SQL Server.

3. Set a signing key: any random text of at least 64 characters. Do not commit it.

```powershell
$env:JWT__SigningKey = "<your random key>"
```

4. Create the database and start the API.

```powershell
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run --launch-profile http
```

Then open http://localhost:5150/swagger.

## API routes

| Method | Route | Purpose | Token needed |
|---|---|---|---|
| POST | `/api/account/register` | Create an account (password of 12+ characters with upper case, lower case, digit and symbol) | No |
| POST | `/api/account/login` | Sign in | No |
| GET | `/api/stock` | List stocks | Yes |
| GET | `/api/stock/{id}` | One stock | No |
| POST | `/api/stock` | Add a stock | Yes |
| PUT | `/api/stock/{id}` | Update a stock | Yes |
| DELETE | `/api/stock/{id}` | Delete a stock | Yes |
| GET | `/api/comment` | List comments | No |
| GET | `/api/comment/{id}` | One comment | No |
| POST | `/api/comment/{stockId}` | Comment on a stock | Yes |
| PUT | `/api/comment/{id}` | Edit a comment | Yes |
| DELETE | `/api/comment/{id}` | Delete a comment | Yes |
| GET | `/api/controller` | Your portfolio | Yes |
| POST | `/api/controller?symbol=ABC` | Add a stock to your portfolio | Yes |
| DELETE | `/api/controller?symbol=ABC` | Remove a stock from your portfolio | Yes |

This is a learning project: any signed-in user can edit or delete any stock or comment, since there are no role or ownership checks yet.
