# Variáveis de ambiente novas (desde 0.2.3)

Só os nomes e para que servem; os valores ficam no `.env.local` do servidor (o token nunca vai para o repositório).

| Variável | Desde | Para que serve |
| --- | --- | --- |
| `MONITOR_GITHUB_ISSUES_REPO` | 0.2.6 | Repositório (`dono/repo`) onde o C3PO abre a issue com `agent:sysadmin` quando o orquestrador (Paperclip) está fora ou recusa o aviso, e nos alertas críticos de host. Vazio = canal desligado. |
| `MONITOR_GITHUB_ISSUES_TOKEN` | 0.2.6 | Token do GitHub com permissão para criar issues nesse repositório. Segredo. |
| `MONITOR_ORCHESTRATOR_SERVICES` | 0.2.6 | Serviços que são o orquestrador (`cliente/id`, separados por vírgula). Um serviço com tipo de monitor `orchestrator` também conta. |
| `MONITOR_LATENCY_LIMITS` | 0.2.7 | Limite de latência em ms por serviço: `default:3000,cliente/id:1500`. Vazio = sem alerta de latência. |
| `MONITOR_LATENCY_CONFIRM` | 0.2.7 | Quantas checagens seguidas acima do limite antes de alertar (padrão 3). |
| `MONITOR_FLAP_THRESHOLD` | 0.2.7 | Quedas do mesmo serviço na janela que formam um incidente "instável" (padrão 3; 0 desliga o agrupamento). |
| `MONITOR_FLAP_WINDOW` | 0.2.7 | Janela da oscilação em segundos (padrão 1800). As quedas seguintes da mesma oscilação ficam agrupadas no incidente instável. || `MONITOR_HEARTBEAT_MAX_AGE` | 0.2.8 | Idade máxima, em segundos, da última volta do `/monitor/run` para `/monitor/heartbeat` responder 200 (padrão 600). Depois disso responde 503. Ver [[Dead-man switch|Dead-man-switch]]. |

Alerta de host (load, memória e swap) usa os limites por empresa que já existem (`health_thresholds`); o swap (`swap_used_percent`) é novo na 0.2.7, padrão 50% atenção e 80% crítico, e o nível crítico abre a issue GitHub quando o canal acima está configurado.

Desde a 0.2.8 o disco (`disk_used_percent`) também alerta: 85% atenção e 90% crítico (antes 95%); o crítico abre uma issue `agent:sysadmin` (uma por ocorrência) e comenta quando normaliza. Os limites continuam ajustáveis por empresa.
