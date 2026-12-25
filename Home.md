# api-monitor

API do C3PO, o monitor da Controle Online. Fork do [api-community](https://github.com/ControleOnline/api-community),
no ar em `https://c3po.controleonline.com/` (o admin, [app-monitor](https://github.com/ControleOnline/app-monitor), fica em `/admin`).

- [[API do monitor|API-do-monitor]]: rotas `/monitor/*` usadas pelo admin e por outros sistemas.
- [[MCP]]: ferramentas `monitor_*` no `/mcp`.
- [[Acesso externo|Acesso-externo]]: como outro sistema (por exemplo o MCP do api-community) consulta o C3PO.
- [[Paperclip]]: incidentes abertos como issue.
- [[Dead-man switch|Dead-man-switch]]: heartbeat do monitor e como o checador externo deve conferir.
- [[Status público|Status-publico]]: `/monitor/status` e `/monitor/status/public` (redundância) e alerta do host do próprio monitor.
- [[Variáveis de ambiente novas|Variaveis-de-ambiente]]: o que cada variável nova do monitor faz.
- [[Recursos da API|Recursos-da-API]]: allowlist dos 19 recursos expostos (v0.2.10).
- [[Deploy]]: como o api-monitor é publicado no dd.

## Repositório e operação

- [[Padrão de repositório|Padrao-de-repositorio]]: fork do api-community, branches, arquivos do padrão da org, wiki como submódulo `docs/wiki` e como verificar.

## Pacotes

Desde api-monitor#10 (PR #19), o `composer.json` traz só o que o monitor usa: base do API Platform/Doctrine,
users/common/people (login e acesso), `mcp` (com `integration` e `tasks`, que ele exige) e o `healthcheck-sdk`
(responde o `/health`). Pacotes de negócio, fiscais, PDF/Excel, OAuth social (`league/oauth2-*`), mautic, vich e
graphql saíram; as rotas `/oauth/*` de login social deixam de existir. As classes em `shims/` só deixam o container
compilar sem os pacotes removidos e falham se forem chamadas.
- [Cadastrar um front estático (sem PHP)](Frontend-estatico)
