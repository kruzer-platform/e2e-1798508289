# e2e-1798508289

End-to-end test service (make verify-e2e)

## Endpoints

| Path | What |
|---|---|
| `GET /hello?name=<name>` | Example endpoint: replace it with the service's API |
| `GET /healthz` | Liveness: the process is up |
| `GET /readyz` | Readiness: ready to receive traffic |
| `GET /metrics` | Prometheus metrics (scraped by the platform) |
| `POST /mcp` | MCP endpoint (Streamable HTTP): tools for agents |

## Run it

```sh
make run          # on :8080
make verify       # format, vet, lint and tests
```

How to work in this repo: [AGENTS.md](https://github.com/kruzer-platform/e2e-1798508289/blob/main/AGENTS.md).
