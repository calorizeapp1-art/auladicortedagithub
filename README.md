# ⚖️ Aula di Corte

Simulatore interattivo di **processo penale italiano**. Descrivi un fatto, scegli un ruolo, e affronta un dibattimento in 7 fasi guidato da personaggi IA con personalità distinte — fino alla sentenza motivata del Giudice.

## Flusso

1. **Descrizione del fatto** → diventa il «fascicolo del caso».
2. **Scelta del ruolo** → Vittima, Imputato, Avvocato di parte civile, Difensore o Testimone. Tutti gli altri ruoli, più il Giudice, sono IA.
3. **Processo in fasi**: Apertura → Dichiarazioni iniziali → Esame dei testimoni → Esame delle parti → Presentazione delle prove → Arringa finale → Sentenza.

Durante l'udienza puoi parlare, rivolgerti a un partecipante specifico, **obiettare**, presentare prove (il Giudice ne decide l'ammissibilità) e avanzare di fase.

## Motore IA (tre livelli, con fallback automatico)

1. **API Anthropic** — se imposti `ANTHROPIC_API_KEY`.
2. **Claude Agent SDK** — usa l'autenticazione locale di Claude Code, nessuna chiave separata.
3. **Simulatore integrato** — sempre disponibile; risposte in italiano forense templatizzate per ruolo e fase.

L'app è pienamente funzionante anche senza chiave API (modalità simulatore).

## Avvio

```bash
npm run install:all   # installa server + client
npm run dev           # server :3001 + client :5173 (apri http://localhost:5173)
```

Variabili (file `.env`, vedi `.env.example`): `ANTHROPIC_API_KEY`, `CLAUDE_MODEL`, `PORT`.

### Produzione

```bash
npm run build && npm start   # serve il frontend buildato da Express su :3001
```
