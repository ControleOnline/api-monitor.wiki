# Deploy

O api-monitor roda no dd.controleonline.com em `/home/monitor/api-monitor` (clone deste repo, usuário `monitor`,
PHP-FPM como `www-data`, que está no grupo `monitor`). O nginx de `c3po.controleonline.com` serve `public/` e
`/admin` a partir de `/home/monitor/app-monitor/dist` (build do app-monitor).

Depois do merge da RC no master e da tag `vX.Y.Z`:

```sh
sudo -u monitor -H bash -c 'cd ~/api-monitor && git fetch -q --tags origin && bash <(git show vX.Y.Z:scripts/deploy.sh) vX.Y.Z'
```

O script faz checkout da tag, `composer install --no-dev` pelo `composer.lock`, migrações e cache. Segredos ficam
só no `.env.local` do servidor (permissão 640). O cron do usuário `monitor` chama `/monitor/run` a cada minuto.
O deploy automático pelo GitHub Actions depende de uma chave SSH como segredo do repositório (ainda não criada).

Tabelas de pacotes removidos em api-monitor#10 continuam no banco (sem migration de remoção).
