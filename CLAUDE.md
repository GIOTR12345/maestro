# maestro

Progetto per imparare a fare trading e investire in azioni, separato da "claude trading".

## Strumenti installati

- **socratic-tutor** (`.claude/skills/socratic-tutor/`): skill ufficiale di Jane Street
  (github.com/janestreet/agent_skills, licenza MIT). Si avvia con "teach me ...",
  "tutor me ...", "quiz me ...". Comandi utili: "show progress", "harder"/"easier",
  "just tell me", "save state", "resume from:".
- **financial-analysis** + **equity-research**: plugin di Anthropic
  (github.com/anthropics/financial-services), configurati in `.claude/settings.json`.
  Comandi equity-research: /initiate, /earnings, /earnings-preview, /thesis,
  /catalysts, /screen, /sector, /morning-note, /model-update.
  I connettori dati (FactSet, Morningstar, S&P...) richiedono abbonamenti a pagamento.

## Preferenze

- Rispondere in italiano.
- Durante le sessioni del tutor, salvare lo stato ("save state") in `progressi/` per riprendere.
- Nel tutoring decide il maestro: non chiedere all'utente da quale argomento partire,
  scegli il percorso e procedi.

## Comandi del progetto

- `/salva [argomento]`: scrive lo stato del tutor in `progressi/<argomento>.md`.
- `/riprendi [argomento]`: in una nuova sessione, riparte da quel file.
