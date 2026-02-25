# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is an ASP.NET Core microservices solution (`aspnetcore-microservices/`) containing multiple services (Product, Customer, Basket, Ordering, Inventory, Hangfire), an Ocelot API Gateway, and shared building blocks. All projects target `net8.0`.

### Prerequisites

- **.NET 8 SDK** installed at `/usr/share/dotnet`
- **Docker** with Docker Compose for infrastructure containers (databases, RabbitMQ)

### Building

```
cd /workspace/aspnetcore-microservices && dotnet build
```

### Infrastructure (Docker Compose)

Start Docker daemon first (`sudo dockerd &>/tmp/dockerd.log &`), then fix permissions (`sudo chmod 666 /var/run/docker.sock`).

Start core infrastructure containers:
```
cd /workspace/aspnetcore-microservices/src
docker compose -f docker-compose.yml -f docker-compose.override.yml up -d productdb customerdb basketdb inventorydb orderdb rabbitmq
```

Optional services (elasticsearch, kibana, pgadmin, portainer) can be added to the `up` command if needed.

### Running Services

Services are currently scaffolded (WeatherForecast controllers). Run any service with:
```
cd /workspace/aspnetcore-microservices/src/Services/<ServiceName>
dotnet run
```

Port assignments are defined in each service's `Properties/launchSettings.json`. Key ports:
- Product.API: HTTP 5176, HTTPS 7032
- See `README.md` for full port list (development vs Docker container ports)

**Gotcha**: All services use `app.UseHttpsRedirection()`, so HTTP requests redirect to HTTPS. Use `curl -sk https://localhost:<port>/...` or access via HTTPS.

### Linting / Testing

- No dedicated lint tool (e.g., `dotnet format`) is configured; `dotnet build` with warnings is the primary check.
- No test projects exist yet (the `test/` solution folder is empty).
- Run `dotnet build` to verify compilation with 0 warnings/errors.

### Docker Compose `version` warning

Docker Compose files use `version: '3.8'` which produces a deprecation warning. This is harmless and can be ignored.
