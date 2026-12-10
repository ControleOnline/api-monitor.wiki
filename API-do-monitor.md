# API do monitor

Autenticação: a mesma do api-community. `POST /token` com `{"username": "<e-mail>", "password": "..."}` devolve
`api_key`; as chamadas seguintes mandam o cabeçalho `API-KEY: <api_key>`. O acesso ao monitor vem da tabela
`monitor_users` (papel e empresa ligados ao `users.id`):

| Papel | Vê | Altera |
| --- | --- | --- |
| `super_admin` | todas as empresas | tudo, inclusive empresas, usuários e Configurações → Paperclip |
| `company_admin` | a própria empresa | configuração e usuários da própria empresa |
| `user` | a própria empresa | nada |
| `system` | todas as empresas (somente leitura) | nada; pensado para outro sistema |

Sem acesso no monitor a resposta é `403`; empresa de outro cliente responde `404`.

## Rotas

Leitura:

- `GET /monitor/me`: usuário, papel, empresa e o que o app pode mostrar.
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
- `GET|POST /monitor/users`, `PUT /monitor/users/{id}` (a senha é a do login do api-community).
- `POST /monitor/companies`, `PUT /monitor/companies/{id}` (super-admin).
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
