# Deploy

O api-monitor roda em uma VM própria e pequena (1 GB), separada dos servidores que ele vigia, em
`/home/monitor/api-monitor` (usuário `monitor`, pool PHP-FPM próprio). O nginx de `c3po.controleonline.com` e
`r2d2.controleonline.com` serve `public/` e `/admin` a partir de `/home/monitor/app-monitor/dist` (build do
app-monitor). SSH só pelo gateway.

## Publicação

O workflow `Deploy C3PO API` monta a release no GitHub Actions e envia ao host, onde `c3po-deploy`
(`scripts/host/c3po-deploy.sh`) troca a pasta, roda migrações e cache e confere a versão no `/health`. Se não
responder, a release anterior volta sozinha (`api-monitor.old`). `.env.local` e `var/monitor` nunca vêm na release.

Só publica commit que já está em master e só com a variável `C3PO_DEPLOY=on` no repositório. Enquanto estiver
desligada, a mesma release (tar.gz) é enviada à mão para `c3po-deploy api` como usuário `monitor`.

O cron do usuário `monitor` chama `/monitor/run` a cada minuto. Só um host pode ter esse cron ativo: dois abrem
alertas em dobro.

Tabelas de pacotes removidos em api-monitor#10 continuam no banco (sem migration de remoção).
