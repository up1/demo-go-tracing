# Demo with observability
* Distributed tracing
  * [OpenTelemetry](https://opentelemetry.io/)
  * [Jaeger](https://www.jaegertracing.io/)
* Application metric

## Build images
```
$docker compose build
```

## Start all containers
```
$docker compose up -d
$docker compose ps
```

## Call service
```
$curl http://localhost:8081/call-b
```

## Open Jaeger UI
* http://localhost:16686/search