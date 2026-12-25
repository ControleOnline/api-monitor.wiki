# Padrão de repositório do api-monitor

Para quem mantém este repositório: o mapa do fork, das branches e dos arquivos de padrão da org.
Origem: [api-monitor#1](https://github.com/ControleOnline/api-monitor/issues/1), publicado em `v0.1.1` (rc/0.1.1-rc.1) e mantido em `v0.2.0`.

## Visão geral

O `api-monitor` é um **fork do [api-community](https://github.com/ControleOnline/api-community/wiki)** (PHP/Symfony + API Platform) com o checador, os alertas e a gestão de empresas, usuários e serviços do C3PO.
O remote `upstream` aponta para o api-community; o código herdado segue a wiki de lá e o código do monitor vive aqui.

**Fronteira de visões:** este repositório é backend (API), não é uma visão de app (`APP_TYPE` como `MANAGER`, `CRM` ou `POS`).
O painel que o consome é o [app-monitor](https://github.com/ControleOnline/app-monitor) (`/admin`); telas e jornadas ficam lá, contratos e regras ficam aqui ([[API do monitor|API-do-monitor]], [[Recursos da API|Recursos-da-API]]).

## Fluxo do repositório

Resumo do fluxo: o código nasce no upstream, entra no fork, anda pelas branches de trabalho e só a wiki versionada em `docs/wiki` é a documentação deste repo.

```mermaid
flowchart LR
    UP[api-community<br/>upstream] -->|fork + remote upstream| M[api-monitor]
    M --> B[master / dev / staging<br/>+ branches RC rc/*]
    B --> T[tags de release<br/>v0.1.1, v0.2.0, ...]
    M --> W[wiki do api-monitor<br/>submódulo docs/wiki]
    W --> H[Home da wiki<br/>por categoria]
```

## Branches e releases

| Branch / ref | Papel neste repo |
| --- | --- |
| `master` | branch padrão do repositório (publicação) |
| `dev` | branch de integração |
| `staging` | branch de homologação |
| `rc/<versao>-rc.N` | Release Candidate congelada para homologação e publicação |
| tags `vX.Y.Z` | releases publicadas (ex.: `v0.1.1`, `v0.2.0` da entrega do padrão) |

## Arquivos do padrão

| Arquivo | Papel |
| --- | --- |
| `README.md` | apresentação do repo, escopo e links obrigatórios (wiki, chat de devs, Scrutinizer) |
| `AGENTS.md` | ponte curta: Home da wiki → categorias → páginas → módulos relacionados |
| `FUNDING.yml` | `github: [controleonline]` |
| `.scrutinizer.yml` | análise de qualidade do Scrutinizer |
| `LICENSE` | MIT, copyright original mantido com Controle Online acrescentado |
| `.gitignore` | ignores do projeto |
| `.gitmodules` | submódulo `docs/wiki` → `api-monitor.wiki.git`, branch `master` |

Wiki e issues ficam **habilitadas** no repositório (forks nascem com issues desligadas; habilite logo após o fork).

## Wiki e submódulo `docs/wiki`

- A documentação técnica deste repositório vive **sempre na wiki**: <https://github.com/ControleOnline/api-monitor/wiki>
- A wiki é versionada aqui como submódulo em `docs/wiki` (`https://github.com/ControleOnline/api-monitor.wiki.git`, branch `master`).
- Documentação nova ou alterada vai para a wiki (nunca para arquivos soltos neste repositório); o ponteiro do submódulo é atualizado na branch da entrega.
- A `Home` da wiki é o índice clicável: uma pessoa chega a qualquer página a partir dela, sem depender de prompt de agente.

**Atenção:** o histórico herdado do fork pode disparar os alertas de *push protection* do GitHub na hora do push.
Sem exibir valores: trate o alerta pelo Security (decisão do dono registrada na issue de origem); nunca copie credenciais, tokens ou URLs privadas para a wiki, para issues ou para o código.

## AGENTS.md ponte

O `AGENTS.md` deste repo é só uma ponte curta para as fontes oficiais (wiki deste repo, wiki do api-community e as skills transversais de qualidade e de padrão de repositório).
Detalhe de implementação específico fica comentado no código, perto da regra — não no `AGENTS.md`.

## Como verificar

Com `R=api-monitor` e `O=ControleOnline` (seção "Como verificar" da skill do padrão de repositório):

```bash
gh repo view $O/$R --json visibility,hasWikiEnabled,hasIssuesEnabled,defaultBranchRef
git ls-remote https://github.com/$O/$R.wiki.git
git ls-remote --heads https://github.com/$O/$R.git master dev staging
grep -A3 'submodule "docs/wiki"' .gitmodules
ls README.md AGENTS.md FUNDING.yml .scrutinizer.yml LICENSE .gitignore
grep -q "github.com/$O/$R/wiki" README.md AGENTS.md
```

Esperado: `PUBLIC`, wiki e issues habilitadas, branches presentes e todos os `grep`/`ls` com sucesso.

## Módulos relacionados

| Módulo | Entrada |
| --- | --- |
| api-community (upstream) | https://github.com/ControleOnline/api-community/wiki |
| app-monitor (painel `/admin`) | https://github.com/ControleOnline/app-monitor |
| monitor-service (origem do bloco C3PO) | https://github.com/ControleOnline/monitor-service |
| API do monitor (contratos `/monitor/*`) | [[API do monitor|API-do-monitor]] |
| Recursos da API (allowlist) | [[Recursos da API|Recursos-da-API]] |

Voltar para a [[Home]].
