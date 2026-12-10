# Métricas do servidor

Para o `/health` não derrubar o servidor em ataques, a coleta (disco, I/O, memória, CPU, logs) **não acontece
na requisição**:

1. O coletor (`SystemMetrics`) roda **no máximo uma vez por minuto** e grava um JSON com escrita atômica:
   grava em um arquivo temporário e renomeia. Também guarda os contadores usados para calcular as taxas.
2. O `/health` só **lê** esse arquivo e repassa `collected_at` e `collected_age_seconds`.
3. A atualização vem do host:
   - **Symfony:** cron a cada minuto `* * * * * php bin/console healthcheck:metrics` ou uma tarefa
     recorrente do Symfony Scheduler que rode o mesmo comando. Arquivo: `var/healthcheck-metrics.json`.
   - **PHP puro:** `* * * * * cd /app && vendor/bin/healthcheck-metrics` (lê `./healthcheck.json` e grava
     `./var/healthcheck-metrics.json`).
   - **WordPress:** WP-Cron a cada minuto ou cron do sistema. Veja a wiki do plugin.
4. **Fallback:** se o arquivo não existir ou tiver mais de um intervalo de idade, uma requisição pode disparar
   **uma** coleta, protegida por lock não bloqueante e limitada a **uma tentativa por intervalo**, mesmo que
   falhe. As outras requisições continuam lendo o arquivo atual. Para desligar, use
   `refresh_on_request: false`.
5. Se a coleta parar, o `/health` continua respondendo com os dados antigos e a idade crescendo.

O comando não faz nada se o snapshot ainda estiver fresco. Use `--force` para coletar mesmo assim. O comando
sempre sai com código 0.

## Fontes (Linux)

| Bloco | Fonte |
| --- | --- |
| `host` | `PHP_OS_FAMILY`, `/proc/uptime` |
| `memory` | `memory_get_usage()`, `memory_limit`, `/proc/meminfo` |
| `cpu` | `sys_getloadavg()`, `/proc/cpuinfo`, `/proc/stat` (delta entre coletas) |
| `disk` | `disk_total_space()`/`disk_free_space()`, `/proc/diskstats` (delta entre coletas) |
| `logs` | Tamanho dos arquivos das entradas do [[Configuracao]], com limite de arquivos e 1 s no total |

Sem `/proc`, como no Windows ou em hospedagem restrita, os campos voltam `null`.
