# MyApi — .NET 8 Minimal Web API

A lightweight REST API built with **ASP.NET Core 8 Minimal APIs**, deployed on a Linux VPS behind an **Nginx reverse proxy** and managed as a **systemd service**.


---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Framework | .NET 8 Minimal API |

---

## 📦 Run Locally

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/joshuauche/HngStageOneWebApi.git
cd HngStageOneWebApi

# 2. Restore dependencies
dotnet restore

# 3. Run the API
dotnet run
```


## 📡 Endpoints

All endpoints return `Content-Type: application/json` and HTTP `200 OK` within 500ms.

---

### `GET /`

Returns a confirmation that the API is running.

**Request**
```
GET /
```

**Response**
```json
{
  "message": "API is running"
}
```

---

### `GET /health`

Health check endpoint — useful for uptime monitors and load balancers.

**Request**
```
GET /health
```

**Response**
```json
{
  "message": "healthy"
}
```

---

### `GET /me`

Returns the developer's profile information.

**Request**
```
GET /me
```

**Response**
```json
{
  "name": "Joshua Onwuka",
  "email": "contactuche02@gmail.com",
  "github": "https://github.com/joshuauche"
}
```
