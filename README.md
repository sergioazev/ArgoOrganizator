# ArgoOrganizator

Organizador / ingest de mídia da [Argonautas](https://argonautas.tv) (LAB de
pós-produção, Brasília-DF). Estrutura, renomeia e organiza arquivos de mídia
segundo convenção de pastas, com preview (dry-run) antes de aplicar.

Existe em três encarnações:

| Versão | O quê |
|--------|-------|
| `ArgoOrganizador.py` | versão script Python (original) |
| `ArgoOrganizadorMac_V1_3/` | app **Electron** para macOS (UI nativa) |
| `V5/argo-ugos/` | serviço **Flask + Docker** com API preview/apply, dry-run por token e templates de estrutura de pastas |

## V5 — argo-ugos (Flask)

```bash
cd V5/argo-ugos
docker compose up          # ou: python app/server.py
```
Fluxo: `POST /api/ingest/preview` (gera `dry_run_token`) → `POST /api/ingest/apply`
(com o token) para confirmar. Veja `V5/argo-ugos/README.md` e
`examples/ingest_A001.json`.

## Electron (V1.3)

```bash
cd ArgoOrganizadorMac_V1_3
npm install && npm start
```

## Licença

[MIT](LICENSE) — © 2026 Sérgio Azevedo / Argonautas.
