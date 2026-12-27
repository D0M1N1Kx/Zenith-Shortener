# Zenith Shortener

A simple URL shortener (like bit.ly) built as a single ASP.NET Core application combining a **Blazor Interactive Server** web UI and a **REST API** backed by **SQLite** and **Entity Framework Core**.

## Features

- **Web UI (Blazor Server)** — Paste a long URL (auto-prefixes `https://` if missing), generate a short link, and copy it to the clipboard with one click.
- **REST API** — Create short URLs programmatically via `POST /api/short` and resolve them via `GET /{shortCode}`.
- **6-Character Short Codes** — Randomly generated alphanumeric codes (`a-z`, `A-Z`, `0-9`) with a unique database index.
- **URL Deduplication** — Shortening a URL that already exists returns its existing short code.
- **Click Analytics** — Every redirect logs a record with timestamp (UTC), `User-Agent`, and `Referrer`.
- **Configurable Expiration** — Stores an expiration date per link (1–30 days, defaulting to 30 days).

## Tech Stack

- **.NET 10** (`net10.0`)
- **ASP.NET Core** (Controllers + Blazor Interactive Server)
- **Entity Framework Core 10** (`Microsoft.EntityFrameworkCore.Sqlite`)
- **SQLite** (local file database: `shortener.db`)
- **Bootstrap** (styling for the Blazor UI)

## Project Structure

```text
Zenith-Shortener/
└── ZenithShortener/
    ├── Components/
    │   ├── Layout/            # MainLayout and styles
    │   └── Pages/
    │       ├── Home.razor     # Main URL shortener page ("/")
    │       ├── NotFound.razor # 404 page
    │       └── Error.razor    # Error page
    ├── Controllers/
    │   └── RedirectController.cs  # API endpoints (POST /api/short, GET /{shortCode})
    ├── Data/
    │   └── AppDbContext.cs        # EF Core DbContext
    ├── Migrations/                # EF Core database migrations
    ├── Models/
    │   ├── ShortenedLink.cs       # Shortened URL entity
    │   └── ClickAnalytics.cs      # Click tracking entity
    ├── Requests/
    │   └── CreateShortUrlRequest.cs # API request DTO with validation
    ├── Services/
    │   └── UrlShortenerService.cs   # Short code generation and persistence
    ├── Program.cs
    ├── appsettings.json
    ├── ZenithShortener.csproj
    └── ZenithShortener.sln
```

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [EF Core CLI tool](https://learn.microsoft.com/en-us/ef/core/cli/dotnet) (for applying migrations):
  ```bash
  dotnet tool install --global dotnet-ef
  ```

### Setup & Run

1. **Navigate to the project directory:**
   ```bash
   cd ZenithShortener
   ```

2. **Apply database migrations** (creates `shortener.db`):
   ```bash
   dotnet ef database update
   ```

3. **Run the application:**
   ```bash
   dotnet run
   ```
   Or with HTTPS enabled:
   ```bash
   dotnet run --launch-profile https
   ```

4. **Open in your browser:**
   - HTTP: `http://localhost:5179`
   - HTTPS: `https://localhost:7036`

## API Reference

### Create a Short URL

`POST /api/short`

**Request Body:**

| Field | Type | Required | Constraints | Default |
| :--- | :--- | :--- | :--- | :--- |
| `url` | `string` | Yes | Valid URL, max 500 characters | — |
| `expireDays` | `integer` | No | Range `1`–`30` | `30` |

```json
{
  "url": "https://example.com/some/very/long/path?foo=bar",
  "expireDays": 30
}
```

**Response (`200 OK`):**

```json
{
  "shortCode": "aB3xY9",
  "shortUrl": "http://localhost:5179/aB3xY9"
}
```

**Example using `curl`:**

```bash
curl -X POST http://localhost:5179/api/short \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/some/very/long/path", "expireDays": 7}'
```

### Redirect to Original URL

`GET /{shortCode}`

- Looks up the `shortCode` in the database.
- Records a `ClickAnalytics` entry (`ClickedAt`, `UserAgent`, `Referrer`).
- Returns **`302 Found`** redirecting to the original URL.
- Returns **`404 Not Found`** (`"Code not exists or expired"`) if the code does not exist.

## Database Schema

### `ShortenedLinks`

| Column | Type | Notes |
| :--- | :--- | :--- |
| `Id` | `Guid` | Primary key |
| `ShortCode` | `string` (max 10) | Required, unique index |
| `OriginalUrl` | `string` (max 500) | Required |
| `CreatedAt` | `DateTime` | UTC timestamp |
| `ExpiresAt` | `DateTime?` | Nullable UTC expiration timestamp |

### `ClickAnalytics`

| Column | Type | Notes |
| :--- | :--- | :--- |
| `Id` | `Guid` | Primary key |
| `ShortenedLinkId` | `Guid` | Foreign key to `ShortenedLinks.Id` |
| `ClickedAt` | `DateTime` | UTC timestamp |
| `UserAgent` | `string` (max 500) | Required |
| `Referrer` | `string?` (max 2000) | Nullable |

## Configuration

The SQLite connection string is configured in `ZenithShortener/appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=shortener.db"
  }
}
```
