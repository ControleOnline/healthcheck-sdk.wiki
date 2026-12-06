# Contrato

## Healthcheck (`schema/health.schema.json`)

```json
{
  "status": "ok",
  "version": "1.2.3",
  "timestamp": "2026-12-06T12:00:00Z",
  "checks": {"database": {"status": "ok", "duration_ms": 3}},
  "memory": {"process_bytes": 4194304, "process_peak_bytes": 4194304, "process_limit_bytes": 268435456,
             "system_total_bytes": 8589934592, "system_available_bytes": 2147483648},
  "cpu": {"load_1m": 0.42, "load_5m": 0.35, "load_15m": 0.3, "cores": 4},
  "disk": {"free_bytes": 21887016960, "total_bytes": 480101003264, "used_percent": 95.4}
}
```

- `status`: `ok`, `degraded` (check não crítico falhou) ou `down` (check crítico falhou).
- HTTP **200** para `ok`/`degraded` e **503** para `down`. `Cache-Control: no-store`.
- `checks`, `memory`, `cpu` e `disk` são opcionais: o bloco **some** quando não dá para ler (sem erro).
- Nunca há caminhos internos, segredos, mensagens de exceção nem versões de dependências.

## Registro (`schema/registration.schema.json`)

`POST {monitor}/monitor/register` com `Authorization: Bearer <token do cliente>`:

```json
{
  "url": "https://api.controleonline.com/health",
  "name": "API produção",
  "client": "controleonline",
  "version": "1.2.3",
  "environment": "production",
  "sdk": {"name": "controleonline/healthcheck-sdk", "version": "1.0.0"}
}
```

Respostas: `200`/`201` `{"status":"registered","id":"..."}`, `401` token inválido, `422` payload inválido.
O registro é **idempotente**: o mesmo `client` + `url` atualiza o mesmo serviço. O token nunca vai no corpo.

Referenciado por: monitor-service (endpoint de registro, #1855), healthcheck-wordpress (#1857) e a proposta
para frontends (#1858).
