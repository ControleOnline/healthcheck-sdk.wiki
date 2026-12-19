# Instalação

```bash
composer require controleonline/healthcheck-sdk
```

Requer PHP 8.1+ e Guzzle 7. A integração Symfony funciona com Symfony 6.4, 7 e 8.

## Variáveis de ambiente (auto-registro)

| Variável | Exemplo | Uso |
| --- | --- | --- |
| `HEALTHCHECK_MONITORS` | `https://c3po.controleonline.com,https://r2d2.controleonline.com` | Monitores onde se registrar. |
| `HEALTHCHECK_TOKEN` | (segredo) | Token de registro do cliente, gerado no admin do monitor. Só em `.env.local`/secrets. |
| `HEALTHCHECK_URL` | `https://api.controleonline.com/health` | URL pública do healthcheck desta aplicação. |
| `HEALTHCHECK_CLIENT` | `controleonline` | Identificador do cliente (empresa) no monitor. |
| `HEALTHCHECK_NAME` | `API produção` | Nome exibido (padrão: host da URL). |
| `HEALTHCHECK_VERSION` | `1.2.3` | Versão exibida no healthcheck. |
| `HEALTHCHECK_ENVIRONMENT` | `production` | Opcional. |

Sem `HEALTHCHECK_MONITORS`/`TOKEN`/`URL`/`CLIENT`, o healthcheck funciona normalmente e o registro é ignorado.

## Symfony

```php
// config/bundles.php
ControleOnline\Healthcheck\Bridge\Symfony\HealthcheckBundle::class => ['all' => true],
```

```yaml
# config/routes/healthcheck.yaml
healthcheck:
    resource: '@HealthcheckBundle/config/routes.php'   # GET|HEAD /health

# config/packages/healthcheck.yaml (tudo opcional)
healthcheck:
    version: '%env(default::HEALTHCHECK_VERSION)%'
    metrics: true                    # host, memória, CPU, disco/I-O e logs (snapshot, veja Metricas)
    config_file: '%kernel.project_dir%/healthcheck.json'   # disco e logs medidos (veja Configuracao)
    metrics_file: '%kernel.project_dir%/var/healthcheck-metrics.json'
    metrics_interval: 60             # segundos mínimos entre coletas
    refresh_on_terminate: true       # coleta vencida roda depois da resposta do /health (kernel.terminate)
    refresh_on_request: false        # legado: coletar dentro da requisição (só sem refresh_on_terminate)
    doctrine_connections: [default]  # SELECT 1 em cada conexão (check crítico "database")
    register_on_terminate: true      # auto-registro depois da resposta, quando devido
```

Cron opcional (a cada minuto), para manter as métricas atualizadas mesmo sem chamadas ao `/health`:

```cron
* * * * * cd /caminho/do/projeto && php bin/console healthcheck:metrics --no-debug -q
```

Libere `^/health` no firewall (`PUBLIC_ACCESS`). Checks próprios: serviços que implementam
`ControleOnline\Healthcheck\Check\CheckInterface` entram sozinhos (autoconfigure).
Comandos: `bin/console healthcheck:register [--force]` e `bin/console healthcheck:metrics [--force]`.

## PHP puro

```php
require 'vendor/autoload.php';

use ControleOnline\Healthcheck\Healthcheck;
use ControleOnline\Healthcheck\Metrics\MetricsStore;

// Lê ./healthcheck.json e o snapshot ./var/healthcheck-metrics.json (não coleta por requisição).
(new Healthcheck('1.2.3', MetricsStore::fromConfigFile(__DIR__ . '/healthcheck.json')))
    ->addCheck('database', fn () => $pdo->query('SELECT 1') !== false)
    ->addCheck('cache', fn () => is_writable(__DIR__ . '/cache'), critical: false)
    ->respond();
```

Métricas (cron a cada minuto): `vendor/bin/healthcheck-metrics [--force] [--config=healthcheck.json] [--file=var/healthcheck-metrics.json]`.

Registro: `vendor/bin/healthcheck-register [--force] [--state=var/healthcheck-registration.json]` (no deploy).
