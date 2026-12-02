# Instrumentar um novo serviço

Padrão atual: **backend** (`jiffy-backend`) e **compartilhador** (`jiffy-compartilhador`).
O Alloy e o Grafana já estão prontos para um terceiro app — não altere o pipeline por serviço.
Siga este checklist no repositório da aplicação e, se precisar, clone dashboards/alertas aqui.

## Identidade (não misturar)

| Sinal | Campo | Quem define | Para que serve |
| --- | --- | --- | --- |
| Prometheus | `job` = `{namespace}/{name}` | `OTEL_SERVICE_NAMESPACE` + `OTEL_SERVICE_NAME` | Métricas HTTP, alertas, dashboards de saúde |
| Loki | `service` | Label Docker `logging.service` (Alloy promove em **todas** as linhas) | Filtrar logs do app (erro, access, qualquer coisa) |
| Loki | `event` | JSON `eventName` (só no access log) | Distinguir `http_access` do restante |
| Loki | `empresa` | JSON `empresa` (só no access log autenticado) | Tráfego por tenant |
| Prometheus / OTEL | `service.instance.id` | `OTEL_SERVICE_INSTANCE_ID` (Compose, **não** o `.env` compartilhado) | Réplica (blue/green). Não é o produto |
| Loki | `container_name` | Nome do container Docker | Debug. **Não** filtrar produto |

Valores canônicos hoje:

- Backend: `OTEL_SERVICE_NAME=jiffy-backend`, namespace `backend` → `job=backend/jiffy-backend`, Loki `service=jiffy-backend`
- Compartilhador: `OTEL_SERVICE_NAME=jiffy-compartilhador`, namespace `compartilhador` → `job=compartilhador/jiffy-compartilhador`, Loki `service=jiffy-compartilhador`

`logging.service` **tem que ser igual** a `OTEL_SERVICE_NAME`.

## 1. Docker Compose

Na rede, o Alloy OTLP está em `observability-sources` (`http://alloy:4318`). Sem essa rede o SDK não exporta.

```yaml
hostname: meu-servico          # vira fallback de instance id
networks:
  - observability-sources      # além das redes da app
labels:
  - "logging.enable=true"      # sem isso o Loki ignora o container
  - "logging.service=jiffy-meu-servico"  # identidade Loki; = OTEL_SERVICE_NAME
environment:
  OTEL_EXPORTER_OTLP_ENDPOINT: ${OTEL_EXPORTER_OTLP_ENDPOINT:-http://alloy:4318}
  OTEL_SERVICE_NAME: jiffy-meu-servico
  OTEL_SERVICE_NAMESPACE: meu-servico
  OTEL_SERVICE_INSTANCE_ID: meu-servico   # único por réplica (blue/green)
```

`observability-sources` é rede **external**. Não coloque `OTEL_SERVICE_INSTANCE_ID` no `.env` compartilhado se houver mais de um container do mesmo app.

Referência: `backend/docker-compose.yml` (blue/green/scheduler/consumers) e `compartilhador-pdv/docker-compose.yaml`.

Label Docker só vale depois de **recriar** o container (`compose up -d --force-recreate`). Reiniciar o processo sem recreate não aplica label nova.

## 2. OpenTelemetry (métricas; traces vêm no mesmo SDK)

- Copiar o padrão de `backend/src/infrastructure/observability/instrumentation.ts` ou `compartilhador-pdv/src/infra/observability/instrumentation.ts`.
- Resource: `service.name`, `service.namespace`, `service.instance.id`, `deployment.environment.name`.
- Export OTLP HTTP: `/v1/metrics` e `/v1/traces` no endpoint do Alloy.
- `getNodeAutoInstrumentations` com `fs` desligado.
- Se houver Socket.IO, `ignoreIncomingRequestHook` no HTTP para o path (`/ws`). Handshake websocket infla latência HTTP.
- Preload **antes** da app: ESM `node --import ./dist/instrumentation.js ./dist/index.js`; CJS `node --require ./dist/instrumentation.js dist/server.js`. Bundlar a instrumentação junto da app quebra o monkey-patch. tsup: entry separado, `bundle: false`.
- Produção: o `CMD`/script `start` precisa desse preload. `dev` local também, se for apontar para a stack. Com `tsx` e arquivo `.ts`, use `--import` (não `--require`: o Node tenta parsear TypeScript e quebra no `?`).

## 3. Logs da aplicação

- Pino **JSON em produção**. Pretty só com `NODE_ENV=development`. Loki não extrai `event`/`empresa` de log bonito.
- Access log estruturado, um por request HTTP, `eventName: "http_access"`, campos: `empresa`, `method`, `route` (template, não URL crua), `statusCode`, `durationMs`, `traceId`. Express: middleware `on finish`; Fastify: hook `onResponse`. Skip `/health` e `/ws` (e `/docs` se existir).
- Não ligar request-log interno do framework em paralelo (Fastify: `disableRequestLogging`).
- Não emita `service` no JSON do access log. A **label Loki `service`** vem só do Docker (`logging.service`), em todas as linhas — inclusive warn/error.

## 4. Grafana e alertas (este repositório)

Não adicione regra no Alloy por nome de container. O collector já:

1. Mantém só `logging.enable=true`
2. Copia `logging.service` → label `service`
3. Se a linha for JSON com `empresa` / `eventName`, promove `empresa` e `event`

Por app, clone o par já existente:

- Saúde HTTP + erros Loki: `grafana/provisioning/dashboards/application/backend-monitoring.json` (Prometheus `job` + Loki `{service="jiffy-..."}`). Sem misturar apps no mesmo dashboard.
- Tráfego por empresa: `.../backend-traffic-by-tenant.json` com `{event="http_access", service="jiffy-..."}`.
- Alertas HTTP em `grafana/provisioning/alerting/application-alerts.yml`, seletor `job="{namespace}/{name}"`.

Overview (`system-overview.json`): clone os três stats HTTP (req/s, 5xx, p95) com `job="{namespace}/{name}"`. Não some no mesmo painel do backend.

## 5. Ordem para validar

1. Recreate do container da app (labels Docker).
2. Reiniciar **só o Alloy** (pipeline novo). Logs antigos não ganham `service`.
3. Métricas: `http_server_duration_milliseconds_count{job="meu-servico/jiffy-meu-servico"}`.
4. Logs: `{service="jiffy-meu-servico"}` (qualquer linha) e `{service="jiffy-meu-servico", event="http_access"}` (tenant).

## O que não fazer

- Filtrar produto por `container_name` (`.*backend.*`). O nome muda entre local, compose project e produção.
- Um dashboard “Application” misturando jobs.
- Segundo esquema de labels no Alloy para o app novo.
- `OTEL_SERVICE_INSTANCE_ID` igual em blue e green.
- Pretty log em `NODE_ENV=production`.
