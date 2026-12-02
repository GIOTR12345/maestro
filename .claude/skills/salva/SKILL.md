---
name: salva
description: Salva lo stato della sessione di tutoring (socratic-tutor) in un file dentro progressi/, per poterla riprendere in una nuova sessione con /riprendi.
disable-model-invocation: true
argument-hint: "[nome argomento, opzionale]"
---

# Salva i progressi

1. Genera il blocco "save state" della sessione di tutoring in corso, come previsto
   dalla skill socratic-tutor. Deve contenere:
   - argomento (topic) e livello obiettivo (4/5 o 5/5)
   - la skill map completa, con il livello 0-5 di ogni sottocompetenza
   - la sottocompetenza su cui si stava lavorando e l'ultima domanda aperta, se c'è
   - gli errori di ragionamento emersi e cosa è già stato trattato
   - quando va fatto il prossimo ripasso e su quali sottocompetenze
2. Scrivi il blocco in `progressi/<argomento>.md`. Se è stato passato un argomento
   ($ARGUMENTS), usalo per il nome del file, altrimenti ricavalo dal topic (minuscolo,
   trattini al posto degli spazi). Se il file esiste, sovrascrivilo: deve contenere
   sempre lo stato più recente.
3. In cima al file metti la data e l'ora di oggi, nel formato
   `Ultimo salvataggio: AAAA-MM-GG HH:MM`.
4. Se non c'è nessuna sessione di tutoring in corso in questa conversazione, dillo e
   non scrivere nessun file.
5. Carica il salvataggio su GitHub, così è disponibile dagli altri dispositivi:
   - `git pull --rebase` per prendere prima eventuali modifiche fatte altrove;
   - `git add -A`, poi `git commit -m "Progressi <argomento>: <percentuale>%"`
     (se non c'è niente da committare, salta il commit);
   - `git push`.
   Se un passaggio fallisce (nessuna connessione, login GitHub scaduto, conflitti),
   non forzare niente (niente `--force`, niente reset): il file locale resta salvato,
   spiega in una riga cosa è andato storto e cosa deve fare l'utente.
6. Conferma con una riga: il file salvato, la percentuale complessiva e se il
   caricamento su GitHub è riuscito.
