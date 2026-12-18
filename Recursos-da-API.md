# Recursos da API (allowlist)

Desde a v0.2.10 (api-monitor#20) o entrypoint do API Platform expoe somente 19 recursos, os que o painel
([app-monitor](https://github.com/ControleOnline/app-monitor): login, pessoas/empresa, temas, traducoes, menus, config, arquivos) e o `/mcp` usam.
O resto dos pacotes mantidos fica oculto da API; entidades e tabelas continuam existindo.

A lista fica em `config/packages/api_resource_allowlist.yaml` (parametro `app.api_resource_allowlist`).
Para expor outro recurso, inclua a classe nesse arquivo e nesta pagina.

| Grupo | Entidades (`ControleOnline\Entity\`) |
| --- | --- |
| Acesso | `User`, `PasswordRecovery`, `RecoveryAccess` |
| Pessoas | `People`, `PeopleLink`, `PeopleDomain`, `PeopleMedia`, `Email`, `Phone` |
| Aparencia e idioma | `Theme`, `Translate`, `TranslateOverview`, `Language` |
| Painel | `Config`, `Menu`, `Module`, `Routes` |
| Arquivos e status | `File`, `Status` |
