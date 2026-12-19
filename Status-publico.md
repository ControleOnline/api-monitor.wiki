# Status público do monitor

Dois endpoints públicos (sem login), só leitura. Nenhum dispara checagem.

## `GET /monitor/status` (página de status)

Para a página `/status` (app-community#2056). Cache de 60 s em disco e `Cache-Control: public, max-age=60`.

Mostra a lista de serviços com `name`, `status` (`ok`, `degradado`, `fora` ou `desconhecido`), `last_check_at` e `last_incident_at`. Quando o nome parece URL ou IP, ele vira "Serviço N". Não mostra empresa, URL, erro, IP, token, banco nem dados do Paperclip.

## `GET /monitor/status/public` (redundância da Muse)

Desde 0.2.11 (api-monitor#12). `Cache-Control: no-store`. É lido pelo hook de redundância (`sysadmin-c3po-watch`), que roda sem credencial. O hook descobre se o monitor está vivo, se algum serviço caiu e se cada incidente aberto virou tarefa no Paperclip.

O retorno é anônimo: não traz nome de serviço nem de empresa, URL, IP, mensagem de erro, token ou banco.

| Campo | Significado |
| --- | --- |
| `status` | `ok`, `warning`, `critical` ou `unknown`. `unknown` quer dizer que o monitor ainda não fechou nenhuma rodada. |
| `monitor.last_run_at`, `monitor.run_stale` | Fim da última rodada do `/monitor/run`, em ISO-8601 UTC. `run_stale` fica verdadeiro quando a rodada é mais velha que `MONITOR_HEARTBEAT_MAX_AGE`. |
| `monitor.paperclip_configured` | Se é falso, nenhum incidente vira tarefa. |
| `counts` | Serviços `up`, `degraded`, `down` e `unknown`, mais o total de incidentes abertos. |
| `incidents_open[]` | Um item por serviço fora do ar, com `opened_at`, `notified_at`, `notification_status`, `notification_attempts`, `notification_error` e `paperclip_identifier`. |
| `host` | Métricas do host do próprio monitor: disco (% usado e bytes livres), memória (% usada) e carga (1 min e %). |
| `warnings[]` | Itens com `code` estável, `level` e `message` curta em pt-BR. |

`notification_status` pode ser:

- `notified`: a tarefa existe.
- `failed`: o monitor tentou criar a tarefa e não conseguiu.
- `pending`: ainda não houve tentativa.
- `not_configured`: o Paperclip não está configurado.

Para o hook, qualquer valor diferente de `notified` é sinal de falha no aviso.

`notification_error` traz só uma categoria: `timeout`, `auth`, `http_5xx`, `http_4xx`, `network` ou `other`. A mensagem original nunca aparece.

## Alerta do host do próprio monitor

O host onde o C3PO roda não é um serviço monitorado. Por isso o `HostAlerts` lê as métricas desse host a cada `/monitor/run`. Os limites são os do `HealthWarnings`: disco em 85% é aviso e em 90% é crítico.

- **Abertura:** como esse host não tem canal de empresa, o aviso (85%) já abre a issue `agent:sysadmin`.
- **Escalada:** quando a condição chega a crítico, o monitor comenta na mesma issue.
- **Normalização:** para evitar oscilação, o disco só é considerado normal abaixo de 80%. Nesse ponto o monitor comenta de novo na issue.
