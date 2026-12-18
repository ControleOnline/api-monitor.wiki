# Cadastrar um front estático (sem PHP)

Frontends hospedados só com arquivos (ex.: app web do `app-community` via FTP) não rodam o healthcheck-sdk.
Eles publicam um `health.json` estático, gerado no build, e o C3PO o checa como um serviço avulso.

## Contrato do arquivo

Mesmo contrato do healthcheck-sdk (campos obrigatórios `status`, `version`, `timestamp`; extras são ignorados):

```json
{"status":"ok","version":"1.10.233","timestamp":"2026-12-18T10:00:00.000Z","service":"app-community-web","commit":"<sha>","built_at":"..."}
```

No `app-community` o arquivo é gerado por `scripts/write-health-json.cjs` (etapa do `web-export-deploy`)
e vai em `dist/health.json`, publicado junto no deploy FTP: `https://<dominio>/health.json`.

## Cadastro no monitor

Como serviço avulso da empresa (admin): `POST /monitor/companies/{id}/monitors` com:

```json
{"code":"manager-web","name":"Manager (web)","url":"https://manager.controleonline.com/health.json",
 "type":"frontend","method":"GET","contract":true,"expected_status":[200],"frequency_minutes":5}
```

`contract: true` faz o C3PO validar o JSON (status/version/timestamp). Como é estático, o status é sempre `ok`
enquanto o arquivo responder 200 e válido: queda do host, 404 ou arquivo inválido viram incidente.
A versão e a data exibidas são as do último build publicado.

Observação: só o caminho exatamente `/health` ativa o contrato automaticamente em serviços vindos do banco;
`/health.json` precisa do `contract: true` no cadastro avulso.
