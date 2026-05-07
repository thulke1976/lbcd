# CLAUDE.md — lbcd Projektkontext

## Was ist lbcd?
`lbcd` ist eine Full-Node-Implementierung der LBRY-Blockchain, geschrieben in Go.
Es ist der Nachfolger von `lbrycrd`.
**Kein Wallet enthalten** — Wallet-Funktionalität liegt in `lbcwallet` (separates Repo).

- GitHub: https://github.com/lbryio/lbcd
- Lizenz: ISC
- Sprache: Go (min. 1.19)
- Systemanforderungen: 8 GB RAM, 100 GB Disk (NVMe empfohlen)

## Wichtige Pakete / Verzeichnisse
| Verzeichnis | Funktion |
|---|---|
| `blockchain/` | Kernlogik: Chain, Blockverarbeitung, Indexer, ClaimTrie |
| `addrmgr/` | Peer-Adressverwaltung |
| `blockchain/indexers/` | Adress-, TX- und CF-Index |
| `cmd/lbcctl/` | RPC-Client-Utility |
| `.github/workflows/` | CI/CD Pipelines (Build, Lint, Release) |

## RPC
- RPC-Credentials (`rpcuser`, `rpcpass`) nötig um RPC-Server zu aktivieren
- Config liegt unter `~/.lbcd/lbcd.conf` (Linux) bzw. `%APPDATA%\Lbcd\` (Windows)
- Unterstützte RPCs: siehe Wiki `wiki/RPC-availability`

## Laufende Untersuchung
<!-- Hier laufend ergänzen: Was wurde untersucht, was wurde gefunden, was ist noch offen -->

### Erkenntnisse
- (noch leer — wird nach jeder Session ergänzt)

### Offene Fragen
- (noch leer)

### Nächste Schritte
- (noch leer)

## Session-Log
<!-- Kurze Einträge: Datum + was wurde gemacht -->
| Datum | Aktivität |
|---|---|
| 2026-05-07 | Repo lokal vorhanden, CLAUDE.md angelegt, Claude CLI installiert |

## Hinweise für Claude
- User untersucht lbcd als Lernprojekt / zur Analyse
- Antworten auf Deutsch
- Schritt-für-Schritt-Anleitungen bevorzugt
- Befehle werden vom User selbst ausgeführt
