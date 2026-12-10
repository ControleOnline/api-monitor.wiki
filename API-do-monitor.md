# API do monitor

Autenticação: a mesma do api-community (login do ui-login, `POST /token`, cabeçalho `API-TOKEN`/`API-KEY` ou
OAuth no MCP).

Acesso: vem do modelo de pessoas e empresas da CO (`people_link`, regras do `PeopleRoleService`). Cada empresa
monitorada (`monitor_companies.people_id`) é uma empresa (people) da cadeia da empresa principal do C3PO:

| Vínculo da pessoa | Vê | Altera |
| --- | --- | --- |
| owner/manager da empresa principal (super) | todas as empresas | tudo, inclusive empresas e Paperclip |
| outro vínculo humano com a empresa principal (ex.: employee) | todas as empresas (cadeia comercial) | nada |
| owner/manager da empresa monitorada | a empresa | serviços avulsos, política, canais, IAs, banco |
| outro vínculo humano com a empresa monitorada | a empresa | nada |

Pessoas e vínculos são geridos pelas telas e rotas de pessoas/funcionários da CO (ui-employee, `/people_links`).
Sem nenhuma empresa visível a resposta é `403`; empresa de outro cliente responde `404`.

## Rotas

Leitura:

- `GET /monitor/me`: pessoa, se é super, empresas visíveis (com `manage`) e o que o app pode mostrar.
- `GET /monitor/companies[?q=]`: empresas com total de serviços e quantos estão fora do ar.
- `GET /monitor/companies/{id}/services[?tab=unmonitored]`: serviços checados (status, tipo, frequência em minutos,
  último check, avisos do servidor) ou os não monitorados (`tenancies.monitored = 0`).
- `GET /monitor/companies/{id}/services/{serviceId}`: detalhe, com `health` (dados do `/health` 1.1: host,
  memória, CPU, disco, I/O, logs, `collected_age_seconds`), `warnings`, `limits`, histórico, alertas e incidente.
- `POST /monitor/companies/{id}/services/{serviceId}/check`: checa agora (o estado e os alertas seguem no próximo
  ciclo).
- `GET /monitor/companies/{id}/incidents`: incidentes do Paperclip da empresa.

Gestão (admins):

- `GET /monitor/companies/{id}/settings`; `PUT .../policy` (inclui `health_thresholds`);
  `POST|PUT|DELETE .../monitors|ais|channels[/{code}]`; `POST .../registration-token`;
  `DELETE .../registrations/{id}`; `PUT .../database`; `POST .../database/test`.
- Serviços avulsos (`monitors`): `code`, `name`, `url`, `type`, `frequency_minutes`, `monitored`, `method`,
  `timeout`, `expected_status`, `contract`.
- `POST /monitor/companies` (cria também a empresa em people, cliente da empresa principal), `PUT /monitor/companies/{id}` (super-admin).
- `GET|PUT /monitor/settings/paperclip`, `POST /monitor/settings/paperclip/test` (super-admin).

Públicas: `GET /health`, `GET /monitor/run` (cron), `POST /monitor/register` (agentes do healthcheck-sdk, com o
token de registro da empresa).

## Limites dos avisos do servidor

Padrão (limites sugeridos no contrato do healthcheck-sdk), alteráveis por empresa; `null` desliga o aviso:

| Métrica | Atenção | Crítico |
| --- | --- | --- |
| `disk_used_percent` | 85 | 95 |
| `memory_used_percent` | 90 | 97 |
| `cpu_load_percent` | 100 | 200 |
| `cpu_iowait_percent` | 20 | 50 |
| `collected_age_seconds` | 300 | 900 |
| `log_bytes` (cada log) | desligado | desligado |

## Lista de serviços do banco do cliente

A lista de tenancies é relida a cada hora (ou a cada `refresh_minutes` da empresa). Isso não atrasa a detecção:
os serviços já listados são checados a cada minuto (ou na frequência de cada tenancy). Só uma tenancy nova, ou
uma mudança de URL/tipo/monitorado, pode levar até esse intervalo para aparecer; salvar o banco ou "Testar
conexão" relê na hora. Sem `monitor_type`, o tipo vem do host (`api.*` = api, demais = app), e uma tenancy api
com modelo na raiz do host é checada em `/health`.
