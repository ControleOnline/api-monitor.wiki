# Autorregistro de serviços

Toda aplicação com o `healthcheck-sdk` (PHP/Symfony) ou o plugin WordPress se registra sozinha no C3PO: `POST /monitor/register` com `Authorization: Bearer <token de registro da empresa>` (gerado no admin; só o hash fica guardado).

- Chave do serviço: empresa + URL do `/health` normalizada (esquema e host em minúsculas, porta padrão, `#fragmento` e `/` final ignorados). Registrar de novo atualiza nome, versão e SDK, nunca duplica. Respostas: `201` criado, `200` atualizado.
- Migração: o mesmo nome e ambiente chegando com outra URL substitui o registro antigo (resposta `200` com `status: migrated`; a data do primeiro registro é mantida).
- Token inválido ou ausente: `401`. Token de outra empresa: `403`. Corpo inválido: `422`. Limite de 200 serviços por empresa.
- Ligar na aplicação: veja no wiki do healthcheck-sdk as variáveis `HEALTHCHECK_MONITORS`, `HEALTHCHECK_TOKEN`, `HEALTHCHECK_URL`, `HEALTHCHECK_NAME` e `HEALTHCHECK_CLIENT`; sem elas o autorregistro fica desligado.
- Pendente (api-monitor#21): relatório inventário × registrado e registro do gateway SSH.
