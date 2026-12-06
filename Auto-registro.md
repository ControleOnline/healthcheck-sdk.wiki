# Auto-registro

Sem processo longo: o SDK guarda um arquivo de estado (`var/healthcheck-registration.json`) com, por monitor,
o último sucesso e a próxima tentativa.

## Quando dispara

1. **Deploy**: `vendor/bin/healthcheck-register` (PHP puro) ou `bin/console healthcheck:register` (Symfony).
   Sempre sai com código 0: monitor fora não quebra o deploy.
2. **Depois das respostas** (Symfony, `kernel.terminate`): a maioria das requisições só lê o arquivo de estado;
   quando um monitor está devido, registra depois que a resposta já foi enviada.

## Regras

- Sucesso: renova a cada 24 h (ou na hora, se a URL, o nome, a versão ou o token mudarem).
- Falha: nova tentativa com espera crescente (5 min, 10 min, 20 min... até 6 h).
- Timeout curto (2 s conexão, 4 s total) e uma nova tentativa por monitor; erro 4xx (exceto 429) não é repetido.
- Cada monitor é independente: um fora não afeta o outro nem a aplicação.
- O estado não guarda o token (só um hash para detectar troca).
