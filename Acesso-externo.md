# Acesso externo

Para outro sistema consultar o C3PO (por exemplo o MCP do api-community, ControleOnline/api-community#539):

1. Um super-admin cria, no admin (`/admin` → Usuários), um usuário com papel **Sistema (acesso externo)**, com
   e-mail próprio do sistema (ex.: `api-community@controleonline.com`) e senha forte. Guarde a senha no cofre
   (TeamPass).
2. O sistema obtém a chave uma vez: `POST https://c3po.controleonline.com/token` com
   `{"username": "...", "password": "..."}`; a resposta traz `api_key`. Guarde a chave no `.env.local` do sistema
   (ex.: `C3PO_API_URL=https://c3po.controleonline.com` e `C3PO_API_KEY=...`), nunca no repositório.
3. Chamadas com o cabeçalho `API-KEY: <api_key>`:
   - `GET /monitor/companies`
   - `GET /monitor/companies/{id}/services` e `?tab=unmonitored`
   - `GET /monitor/companies/{id}/services/{serviceId}`
   - `GET /monitor/companies/{id}/incidents`
   - `POST /monitor/companies/{id}/services/{serviceId}/check`

O papel Sistema vê todas as empresas e não altera nada. Para revogar, desative o usuário no admin.
Alternativa: o sistema pode falar MCP com o `/mcp` do api-monitor usando OAuth com esse mesmo usuário.
