# CLAUDE.md

## Kosten: scale-to-zero (besluit Frank, 20 december 2026)

- Nooit min-instances hoger dan 0 en nooit een getagde testrevisie laten staan zonder expliciete GO van Frank. Testtags na de test verwijderen.
- Een wijziging aan min-instances geldt pas als hij ook in de deploy-bestanden van alle branches en kopieën staat, niet alleen op de live dienst.
- **Gedocumenteerde uitzondering (besluit Frank, 21 december 2026):** `speaq-chain` (project plexaris-ai-note-taker, `packages/speaq-chain/cloudbuild.testnet.yaml`) blijft op `--min-instances=1` en `--max-instances=1`. Geen andere SPEAQ-dienst krijgt min-instances hoger dan 0 zonder nieuwe GO.
