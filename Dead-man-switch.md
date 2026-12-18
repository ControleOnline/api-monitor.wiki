# Dead-man switch (monitor morto ou cron parado)

Quem avisa que o C3PO parou de checar não pode ser o próprio C3PO nem o Paperclip. Por isso há dois sinais, e o aviso sai de **fora** deste host.

## Sinal do api-monitor: `GET /monitor/heartbeat`

- Público (sem token), só devolve horário e idade; `Cache-Control: no-store`.
- Cada volta completa de `/monitor/run` grava o horário. Volta pulada pelo lock não conta.
- Resposta `200` com `{"ok":true,"last_run_at":<epoch>,"age_seconds":N,"max_age_seconds":600}` enquanto a última volta tem no máximo `MONITOR_HEARTBEAT_MAX_AGE` segundos (padrão 600).
- Resposta `503` com `"ok":false` quando a última volta é mais velha (cron parado, volta travada) ou nunca houve volta.
- Se o php-fpm ou o host caírem, o nginx devolve 502/timeout: para o checador externo tudo isso é "não 200".

## Como o checador externo deve conferir

1. Chamar `GET https://<host-do-c3po>/monitor/heartbeat` a cada 5 min, de uma máquina **fora** do host do C3PO (o r2d2 ou um cron no gateway; o workflow `c3po-deadman-switch` do GitHub Actions já faz isso a partir do heartbeat do cron do host).
2. Considerar falha qualquer resposta diferente de 200 (inclui timeout e 5xx). Para não alarmar por um tropeço, exigir 2 falhas seguidas.
3. Na falha, abrir (ou comentar na mesma) issue com labels `agent:sysadmin` e `c3po:deadman`, uma só por queda; ao voltar a 200, comentar o fim e deixar a issue aberta para o SysAdmin registrar a causa.
4. Exemplo mínimo de verificação: `curl -fsS -m 20 https://<host>/monitor/heartbeat >/dev/null || echo FALHA`.

## Sinal do cron do host (api-monitor#14)

O wrapper do cron grava em `/cron-heartbeat.json` o horário do último HTTP 200 de `/monitor/run`; o workflow `c3po-deadman-switch` lê esse arquivo a cada 5 min e abre a issue. Os dois sinais se complementam: o do cron prova que o agendador chama; o `/monitor/heartbeat` prova que o ciclo termina.

A configuração do checador externo (onde ele roda, credenciais) é feita pela operação, não pelo código do api-monitor.
