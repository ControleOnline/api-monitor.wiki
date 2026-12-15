# MCP

O `/mcp` do api-monitor é o servidor do [controleonline/mcp](https://github.com/ControleOnline/mcp) (mesmo OAuth,
descoberta em `/.well-known/oauth-protected-resource` e `/.well-known/oauth-authorization-server`) com as
ferramentas do monitor, registradas como provedor (`McpToolProviderInterface`, controleonline/mcp 1.0.68) e
filtradas pelo acesso da pessoa (vínculos `people_link`, ver [[API do monitor|API-do-monitor]]).

Desde api-monitor#10 (PR #19), o `/mcp` expõe só as ferramentas base do controleonline/mcp
(`list_my_companies`, `health_check`, `list_capabilities`) mais as `monitor_*`; as ferramentas de negócio do
api-community (pedidos, produtos, financeiro etc.) não são carregadas aqui.


| Ferramenta | Quem |
| --- | --- |
| `monitor_list_companies` | todos com acesso |
| `monitor_list_services` (`company_id`, `tab`) | todos com acesso |
| `monitor_get_service` (`company_id`, `service_id`) | todos com acesso |
| `monitor_list_incidents` (`company_id` opcional) | todos com acesso |
| `monitor_check_service` (`company_id`, `service_id`) | todos com acesso |
| `monitor_list_standalone_services`, `monitor_save_standalone_service`, `monitor_delete_standalone_service` | owner/manager da empresa e super-admins |
| `monitor_paperclip_settings`, `monitor_paperclip_test` | super-admins |

Monitorado e frequência das tenancies vêm do banco do cliente (`control2_mt`), que o C3PO lê com usuário só
leitura; por isso só os serviços avulsos são editáveis aqui.
