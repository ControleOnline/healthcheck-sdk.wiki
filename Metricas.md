# Métricas do servidor

Para o `/health` não derrubar o servidor em ataques, a coleta (disco, I/O, memória, CPU, logs) **não acontece
na requisição**:

1. O coletor (`SystemMetrics`) roda **no máximo uma vez por minuto** e grava um JSON com escrita atômica:
   grava em um arquivo temporário e renomeia. Também guarda os contadores usados para calcular as taxas.
2. O `/health` só **lê** esse arquivo e repassa `collected_at` e `collected_age_seconds`.
3. A atualização acontece **depois que a resposta foi enviada**, nunca dentro dela:
   - **Symfony (padrão):** `refresh_on_terminate: true`. No `kernel.terminate` da rota `/health`, depois que
     a resposta já saiu (PHP-FPM chama `fastcgi_finish_request`), o listener verifica pela data dos
     arquivos (`stat`) se a coleta está vencida e só então coleta. Cron opcional:
     `* * * * * php bin/console healthcheck:metrics` (ou uma tarefa do Symfony Scheduler). Arquivo:
     `var/healthcheck-metrics.json`.
   - **PHP puro:** `respond()` faz o mesmo sozinho quando o SAPI permite fechar a resposta antes
     (`fastcgi_finish_request`/`litespeed_finish_request`). Sem isso, ou com `report()`, use o cron
     `* * * * * cd /app && vendor/bin/healthcheck-metrics` (lê `./healthcheck.json` e grava
     `./var/healthcheck-metrics.json`). `new Healthcheck($versao, $store, null, true)` nunca coleta no
     relatório; `$healthcheck->refreshMetrics()` faz a coleta vencida.
   - **WordPress:** WP-Cron a cada minuto ou cron do sistema. Veja a wiki do plugin.
4. **Por que fora da resposta (CON-1256):** a coleta lê o disco (`disk_free_space` no volume medido,
   `/proc/diskstats`, varredura de logs). Em hospedagem compartilhada esse storage pode travar por dezenas de
   segundos, e o `/health` travava junto, com o monitor dando timeout. Agora a coleta trava só o worker que já
   respondeu. Ela continua com lock não bloqueante e limitada a **uma tentativa por intervalo**, mesmo que
   falhe. O modo antigo (coletar dentro da requisição) só existe com `refresh_on_terminate: false` +
   `refresh_on_request: true`, e não é recomendado.
5. Se a coleta parar, o `/health` continua respondendo com os dados antigos e a idade crescendo.

## Tempo no servidor

Para separar lentidão do servidor de problema de rede, o relatório traz:

- `duration_ms`: tempo para montar o relatório (checks + leitura do snapshot).
- `request_duration_ms`: tempo desde que o PHP recebeu a requisição até o relatório ficar pronto (inclui o
  boot do framework). `null` fora de requisição web.
- `collect_duration_ms`: quanto durou a última coleta (que roda fora da resposta).

Se o monitor medir 30 s e `request_duration_ms` vier baixo, o atraso está antes do PHP (fila do FPM, Apache,
rede). Se `collect_duration_ms` crescer, o storage do host está lento.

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
