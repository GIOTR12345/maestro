# Piano di trading — swing (bozza)

*Costruito nel ramo avanzato del tutor, sessione del 2026-12-08. Le regole marcate "da definire" verranno completate nelle prossime sessioni.*

## 1. Filtri (tutti obbligatori)
- SPY in uptrend: **giudizio a occhio** (scelta di Giorgio, niente regola fissa). Il giudizio va scritto
  nel diario a ogni ingresso, così alla revisione del piano si verifica se l'occhio ha funzionato.
  La protezione in uscita resta la EMA20 del titolo (scatta prima della rottura del trend di SPY).
- Settore del titolo in uptrend.
- Niente earnings o notizie pesanti in arrivo durante l'operazione: **si entra solo se mancano almeno
  20 giorni di borsa (circa 1 mese) ai prossimi earnings**. Motivo: l'operazione deve avere il tempo di
  svilupparsi (l'uscita a tempo è a 1 mese). Costo accettato: su ogni titolo si può entrare circa
  2 mesi su 3; nel mese prima dei risultati si cercano segnali su altri titoli.

## 2. Setup
- Pullback sano: ritracciamento tra il 30% e il 60% (Fibonacci) della salita precedente.
- DMI in inversione verso l'alto intorno a 30; volumi alti sui rialzi, bassi sui ribassi.

## 3. Ingresso
- **Chiusura giornaliera sopra la SMA10**.
- **Volume del giorno sopra la sua media a 20 giorni** (soglia minima 1x; più alto = segnale più forte).

## 4. Stop iniziale (deciso PRIMA di entrare)
- **Stop = minimo del pullback − 1 ATR.**
- Esempio: minimo 45 $, ATR 2,20 $ → stop 42,80 $.

## 5. Size
- **Azioni = (1% del conto) ÷ (ingresso − stop)**, arrotondate per difetto.
- Esempio: conto 20.000 $, ingresso 32 $, minimo 30 $, ATR 1,20 $ → stop 28,80 $ → 200 ÷ 3,20 = 62 (ne compra 60).
- Titoli molto volatili: stop più largo → meno azioni, stesso rischio in euro.
- **Tetti di rischio** (somma dei rischi delle posizioni aperte):
  - massimo **3% sullo stesso settore** (posizioni correlate = una scommessa sola);
  - massimo **6% in totale**.
  - Con un gap serale gli stop vengono saltati tutti insieme: il rischio reale può superare il tetto.
  - Una posizione con stop a breakeven conta 0% (salvo gap). Scelta prudente di Giorgio: non usare quel
    rischio liberato per nuove posizioni finché la posizione non è chiusa del tutto.

## 6. Uscite
- **In perdita**: stop iniziale.
- **A +2R** (2 volte il rischio iniziale): vendi metà, sposta lo stop al prezzo di entrata (breakeven).
- **Resto della posizione**: uscita a discrezione (DMI, volumi, notizie).
- **Rete di sicurezza obbligatoria**: chiusura sotto la **EMA20** → vendi tutto, senza discutere.
- **Earnings**: di regola esci entro la chiusura del giorno dei risultati se escono dopo la chiusura
  (il giorno prima, se escono prima dell'apertura). Stessa cosa per notizie pesanti attese.
  - **Eccezione** (segnale ottimo): puoi entrare o restare **con size ridotta**; se dopo gli earnings
    il titolo tiene, aumenti la size.
  - **Size ridotta = rischio massimo ÷ (prezzo × gap peggiore degli ultimi earnings)**: lo stop non
    protegge dal gap. Esempio: 200 $ ÷ (32 $ × 15%) = 200 ÷ 4,80 = 41 azioni (contro 60 normali).
- **Titolo fermo (uscita a tempo)**: dopo **1 mese** senza movimento (né stop né +2R):
  - **segnale rosso** (gli istituzionali vendono, dai depositi EDGAR) → vendi tutto;
  - **nessun segnale valido** → vendi tutto;
  - **segnali validi** → tieni, eventualmente riducendo la size. Sono segnali validi:
    istituzionali presenti o in acquisto (dai depositi EDGAR, verificati col suo sistema),
    +DI sopra −DI con ADX tra 25 e 40, notizie positive, indicatori privati di domanda/offerta.
  - Motivo: **costo opportunità** (i soldi fermi perdono altre occasioni).
  - **Attenzione ai tempi dei depositi**: Form 4 (insider) e 13D (sopra il 5%) arrivano in pochi giorni
    = segnale fresco. Il 13F (fondi sotto il 5%) arriva fino a 45 giorni dopo la fine del trimestre
    = fotografia vecchia, non un segnale di vendita in tempo reale. Per quei fondi il segnale
    tempestivo resta grafico + volumi.

## 7. Diario e revisione
- Una riga per ogni operazione chiusa, nel file `piano/diario.md`.
- La colonna chiave è **"Regole rispettate?"**: separa le perdite normali del piano (regole
  rispettate) dagli errori di esecuzione (regole violate).
- Il saldo del conto da solo non basta: confrontarlo con SPY nello stesso periodo.
- **Revisione su due livelli:**
  - **Esecuzione — ogni mese**: si guarda la colonna "Regole rispettate?". Si corregge solo il
    comportamento, le regole non si toccano.
  - **Piano — dopo almeno 100 operazioni E almeno 1 anno**: si guardano i risultati in R e il
    confronto con SPY. Solo qui si possono cambiare le regole.
  - Motivo: poche operazioni sono un campione troppo piccolo (con un piano che vince 4 volte su 10,
    3 perdite di fila capitano ~1 volta su 5); serve anche tempo per vedere mercati diversi.
  - Cosa misurare nella revisione del piano → ramo "Statistiche del trader".
- **Freno d'emergenza sul drawdown** (calo dal massimo del conto):
  - **−10%** → rischio dimezzato: 0,5% a operazione finché il conto non recupera.
  - **−15%** → stop alle operazioni vere: revisione completa del diario, poi si riparte in paper trading.
  - Non più stretto: −5% sono solo 5 perdite di fila, una serie normale anche per un piano sano.
