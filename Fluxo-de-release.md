# Fluxo de release

1. `task-N` a partir de `master` → PR para `dev`.
2. `rc/X.Y.Z-rc.N` a partir de `master` com `.release/rc-manifest.json` congelado → PR para `master`.
3. Tag anotada `vX.Y.Z` depois do merge; o Packagist lê a tag (`controleonline/healthcheck-sdk`).
4. Atualize `Version::SDK` na task junto com a versão.

Consumidores usam sempre a versão exata publicada (`"controleonline/healthcheck-sdk": "X.Y.Z"`).
