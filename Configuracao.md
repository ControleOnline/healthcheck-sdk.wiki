# Configuração (`healthcheck.json`)

Arquivo JSON opcional que define o disco medido e as pastas ou arquivos de log que aparecem no `/health`.
O schema fica em `schema/config.schema.json`.

```json
{
  "$schema": "https://raw.githubusercontent.com/ControleOnline/healthcheck-sdk/master/schema/config.schema.json",
  "disk": ".",
  "logs": {
    "app": "var/log",
    "nginx": "/var/log/nginx",
    "php": "/var/log/php8.3-fpm.log"
  },
  "logs_max_files": 2000
}
```

| Chave | Padrão | O que faz |
| --- | --- | --- |
| `disk` | raiz do projeto (SDK) / raiz do WordPress (plugin) | Caminho cujo disco é medido. |
| `logs` | `{"app": "<kernel.logs_dir>"}` (Symfony), `{"app": "var/log"}` (PHP puro), `{"debug": "<wp-content>/debug.log"}` (plugin) | Nome → pasta ou arquivo. As pastas são somadas recursivamente, sem seguir links simbólicos. **Substitui** o padrão; use `{}` para desligar. Até 20 itens. |
| `logs_max_files` | `2000` | Máximo de arquivos contados por item. Ao passar o limite, o item sai com `truncated: true`. |

- Caminhos relativos partem da pasta do arquivo.
- Nomes seguem `[a-z0-9_.-]{1,40}`. Nomes inválidos são ignorados.
- Arquivo ausente, ilegível ou inválido usa o padrão, sem erro.
- Os caminhos só servem para medir. **Nunca** aparecem no `/health`; só o nome aparece.

## Onde fica

- **Symfony:** `healthcheck.json` na raiz do projeto, ou `healthcheck.config_file`.
- **PHP puro:** o caminho passado para `MetricsStore::fromConfigFile()` e `vendor/bin/healthcheck-metrics --config=`.
- **WordPress:** constante `COHC_CONFIG_FILE` no `wp-config.php` ou, sem ela, `wp-content/healthcheck.json`.
  Prefira a constante apontando para fora da pasta pública.
