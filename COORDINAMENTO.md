# Coordinamento Claude ↔ ChatGPT — hub

> **Si legge per primo**, a ogni sessione, da ogni agente (Claude, ChatGPT/Codex, Gemini, Copilot). Ogni repository ha una copia breve di questo file che rimanda qui e a Linear.

## Dove sta cosa

| Livello | Cosa contiene | Dove |
|---|---|---|
| 1. Lavagna viva | Chi fa cosa, stato, blocchi, decisioni per Gian, passaggi di consegne | Linear, team **GIA**, progetto [Ecosistema — Coordinamento Claude ↔ ChatGPT](https://linear.app/gianpaolobol/project/ecosistema-coordinamento-claude-chatgpt-ac88a935d58a) + il progetto del repository, se esiste |
| 2. Hub delle regole | Questo file, `LINEE_GUIDA.md`, `repository.txt`, diario, mappa | `gianpaolobol/registro-delle-idee` |
| 3. Repository | `COORDINAMENTO.md` (copia breve), `STATO.md`, `AGENTS.md` | Ogni repository di `repository.txt` |

Regole complete: documento Linear [Protocollo di sinergia Claude ↔ ChatGPT](https://linear.app/gianpaolobol/document/protocollo-di-sinergia-claude-chatgpt-tutte-le-repo-95c52d35e5cc).

## Progetti Linear per repository

| Repository | Progetto Linear |
|---|---|
| fungo-italia, fungo-italia-beta-preview | Fungo Italia (P-GIA-2) |
| motore-pratiche-edilizie, mpe-claude, mpe-autopilot-core, mpe-autopilot-controller | Motore Pratiche Edilizie (P-GIA-1) |
| tutti gli altri | Ecosistema — Coordinamento (P-GIA-3), issue con prefisso `[nome-repo]` |

## Il ciclo, in breve

1. **Apri la sessione:** leggi questo file → le issue Linear del repository e i commenti delle ultime 24 ore → `STATO.md`.
2. **Prendi un task:** issue In Progress + commento `Preso da <Codex|Claude>`, ramo e SHA base. Un solo writer per repository.
3. **Chiudi la sessione (sempre, anche se bloccato):** commento sull'issue con [STATO], [FILE MODIFICATI], [PROSSIMO STEP], [AGENTE SUGGERITO].
4. **Blocchi:** issue `BLK-NNNN — …` nel progetto Ecosistema; etichetta **Gian** se serve lui. Massimo due tentativi identici.
5. **Revisione:** l'altro agente revisiona; nessuno approva il proprio lavoro. Done solo dopo merge confermato da Gian.

## Cadenza

- **Claude**: giro di controllo ogni mattina (GitHub + Linear), commenti sulle issue cambiate, diario nel registro.
- **ChatGPT/Codex**: legge Linear a inizio sessione e lascia il commento di fine sessione.

Mai credenziali o token in Linear o nei repository.

## Registro aggiornamenti
- 2026-11-30 [Claude] Prima versione, su richiesta di Gian.
