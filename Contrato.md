# Contrato

Versão atual: **1.1** (`schema/health.schema.json`). A 1.1 só acrescenta campos à 1.0
(`schema/health.v1.schema.json`); leitores da 1.0 continuam funcionando.

## Healthcheck (`schema/health.schema.json`)

```json
{
  "status": "ok",
  "version": "1.2.3",
  "timestamp": "2026-12-10T12:00:05Z",
  "contract": "1.1",
  "collected_at": "2026-12-10T12:00:00+00:00",
  "collected_age_seconds": 5,
  "collect_duration_ms": 41,
  "duration_ms": 4,
  "request_duration_ms": 18,
  "checks": {"database": {"status": "ok", "duration_ms": 3}},
  "host": {"os": "Linux", "uptime_seconds": 864000},
  "memory": {
    "process_bytes": 4194304, "process_peak_bytes": 4194304, "process_limit_bytes": 268435456,
    "system_total_bytes": 8589934592, "system_available_bytes": 2147483648,
    "system_used_bytes": 6442450944, "system_used_percent": 75.0,
    "swap_total_bytes": 2147483648, "swap_used_bytes": 0
  },
  "cpu": {"cores": 4, "load_1m": 0.42, "load_5m": 0.35, "load_15m": 0.3, "load_percent": 10.5,
          "usage_percent": 12.3, "iowait_percent": 0.4},
  "disk": {
    "total_bytes": 480101003264, "used_bytes": 458213986304, "free_bytes": 21887016960, "used_percent": 95.4,
    "read_bytes": 912345088, "write_bytes": 4823449600,
    "read_bytes_per_second": 1024, "write_bytes_per_second": 52480, "busy_percent": 1.2
  },
  "logs": {
    "total_bytes": 734003200,
    "items": {
      "app": {"bytes": 524288000, "files": 12, "largest_file_bytes": 471859200, "truncated": false},
      "nginx": {"bytes": 209715200, "files": 30, "largest_file_bytes": 52428800, "truncated": false}
    }
  }
}
```

### Regras

- `status`: `ok`, `degraded` (check não crítico falhou) ou `down` (check crítico falhou).
- HTTP **200** para `ok`/`degraded` e **503** para `down`. `Cache-Control: no-store`.
- `contract`: versão deste contrato (`"1.1"`). Ausente = 1.0.
- **Métricas do servidor** (`host`, `memory`, `cpu`, `disk`, `logs`): todos os campos estão sempre presentes
  e o valor que não dá para ler é **`null`**, nunca erro. Exemplos: Windows ou hospedagem compartilhada sem
  `/proc`; taxas na primeira coleta. Com as métricas desligadas, os blocos e o `collected_at` não aparecem.
- **Coleta fora da requisição.** As métricas vêm de um arquivo (snapshot) coletado **no máximo uma vez por
  minuto** pelo host (cron ou comando). O `/health` só lê esse arquivo, então 500 requisições não disparam 500
  coletas. Veja [[Metricas]].
- `collected_at`: data e hora da coleta, em ISO-8601 com fuso (`+00:00`). `null` quando nunca houve coleta.
  `collected_age_seconds`: idade dos dados em segundos. Se a coleta parar, o `/health` continua respondendo
  com os dados velhos e com a idade crescendo. O monitor deve tratar dados velhos (por exemplo, mais de
  5 minutos) como um alerta.
- `duration_ms`: tempo no servidor para montar o relatório. `request_duration_ms`: tempo desde que o PHP
  recebeu a requisição (inclui boot do framework); `null` fora de requisição web. `collect_duration_ms`:
  duração da última coleta de métricas, que roda depois da resposta (`null` se nunca houve coleta). Servem
  para separar lentidão do servidor de problema de rede. Veja [[Metricas]].
- Taxas (`cpu.usage_percent`, `cpu.iowait_percent`, `disk.*_per_second`, `disk.busy_percent`) são médias
  desde a coleta anterior. `disk.read_bytes`/`write_bytes` são acumulados desde o boot, do dispositivo do disco
  monitorado ou, quando ele não aparece em `/proc/diskstats` (overlay, rede), da soma dos discos físicos.
- `cpu.load_percent` = `load_1m / cores × 100` e pode passar de 100.
- `logs.items`: um item por nome configurado (veja [[Configuracao]]). O caminho nunca aparece. Item com
  `null` indica caminho inexistente ou ilegível. `truncated: true` indica que a contagem parou no limite de
  arquivos ou no tempo de 1 s, então os valores são um mínimo.
- Nunca aparecem caminhos internos, nomes de arquivos, variáveis de ambiente, segredos, mensagens de exceção
  nem versões de dependências.

### Limites sugeridos para alertas no monitor

| Campo | Atenção | Crítico |
| --- | --- | --- |
| `disk.used_percent` | ≥ 85 | ≥ 95 |
| `memory.system_used_percent` | ≥ 90 | ≥ 97 |
| `cpu.load_percent` (média de vários minutos) | ≥ 100 | ≥ 200 |
| `cpu.iowait_percent` | ≥ 20 | ≥ 50 |
| `collected_age_seconds` | ≥ 300 | ≥ 900 |
| `logs.items.*.bytes` | definido por serviço | — |

## Registro (`schema/registration.schema.json`)

`POST {monitor}/monitor/register` com `Authorization: Bearer <token do cliente>`:

```json
{
  "url": "https://api.controleonline.com/health",
  "name": "API produção",
  "client": "controleonline",
  "version": "1.2.3",
  "environment": "production",
  "sdk": {"name": "controleonline/healthcheck-sdk", "version": "1.1.0"}
}
```

Respostas: `200`/`201` `{"status":"registered","id":"..."}`, `401` token inválido, `422` payload inválido.
O registro é **idempotente**: o mesmo `client` + `url` atualiza o mesmo serviço. O token nunca vai no corpo.

Referenciado por: monitor-service (C3PO), healthcheck-wordpress e a proposta para frontends.
