---
name: riprendi
description: Riprende in una nuova sessione il percorso di tutoring (socratic-tutor) salvato con /salva nella cartella progressi/.
disable-model-invocation: true
argument-hint: "[nome argomento, opzionale]"
---

# Riprendi il percorso

1. Guarda i file `.md` dentro `progressi/`.
   - Nessun file: dillo e suggerisci di iniziare con "teach me <argomento>". Fermati.
   - È stato passato un argomento ($ARGUMENTS): apri il file che corrisponde meglio.
   - Nessun argomento e un solo file: apri quello.
   - Nessun argomento e più file: elenca gli argomenti con la data dell'ultimo
     salvataggio e la percentuale complessiva, e chiedi quale riprendere. Fermati.
2. Usa la skill socratic-tutor in modalità "resume from:", con il contenuto del file
   come stato salvato.
3. Mostra la skill map e ricorda in una o due righe dove eravate rimasti.
4. Se dall'ultimo salvataggio sono passati più di 2 giorni, apri con una domanda di
   ripasso a sorpresa su una sottocompetenza già vista, prima di andare avanti.
   Se il ripasso va male, abbassa il livello come previsto dalle regole del tutor.
5. Poi continua dalla sottocompetenza su cui si stava lavorando: una domanda alla
   volta, senza dare la risposta.
6. Rispondi in italiano.
