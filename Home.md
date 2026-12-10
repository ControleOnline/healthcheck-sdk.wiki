# healthcheck-sdk

Pacote Composer `controleonline/healthcheck-sdk`: healthcheck padrão da Controle Online, com contrato JSON
único, endpoint para Symfony e PHP puro e **auto-registro** nos monitores do
[monitor-service](https://github.com/ControleOnline/monitor-service/wiki).

- [[Instalacao]]: Symfony e PHP puro.
- [[Contrato]]: JSON do healthcheck (contrato 1.1) e do registro (JSON Schema).
- [[Metricas]]: métricas do servidor coletadas fora da requisição (snapshot, cron, `collected_at`).
- [[Configuracao]]: `healthcheck.json` (disco e pastas de log).
- [[Auto-registro]]: como e quando a aplicação se registra nos monitores.
- [[Fluxo-de-release]]: versões e Packagist.

O mesmo contrato é usado pelo plugin WordPress
([healthcheck-wordpress](https://github.com/ControleOnline/healthcheck-wordpress)) e pelos frontends.
