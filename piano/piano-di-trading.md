# Piano di trading — swing (bozza)

*Costruito nel ramo avanzato del tutor, sessione del 2026-12-08. Le regole marcate "da definire" verranno completate nelle prossime sessioni.*

## 1. Filtri (tutti obbligatori)
- SPY in uptrend.
- Settore del titolo in uptrend.
- Niente earnings o notizie pesanti in arrivo durante l'operazione (*da definire: quanti giorni prima*).

## 2. Setup
- Pullback sano: ritracciamento tra il 30% e il 60% (Fibonacci) della salita precedente.
- DMI in inversione verso l'alto intorno a 30; volumi alti sui rialzi, bassi sui ribassi.

## 3. Ingresso
- **Chiusura giornaliera sopra la SMA10**.
- **Volume del giorno sopra la sua media a 20 giorni** (soglia minima 1x; più alto = segnale più forte).

## 4. Stop iniziale (deciso PRIMA di entrare)
- **Stop = minimo del pullback − mezzo ATR.**
- Esempio: minimo 45 $, ATR 2,20 $ → stop 43,90 $.

## 5. Size
- **Azioni = (1% del conto) ÷ (ingresso − stop)**, arrotondate per difetto.
- Esempio: conto 10.000 $, ingresso 47 $, stop 43,90 $ → 100 ÷ 3,10 = 32 (ne compra 30).
- Titoli molto volatili: stop più largo → meno azioni, stesso rischio in euro.

## 6. Uscite
- **In perdita**: stop iniziale.
- **A +2R** (2 volte il rischio iniziale): vendi metà, sposta lo stop al prezzo di entrata (breakeven).
- **Resto della posizione**: uscita a discrezione (DMI, volumi, notizie).
- **Rete di sicurezza obbligatoria**: chiusura sotto la **EMA20** → vendi tutto, senza discutere.
- Prima degli earnings o di notizie pesanti: esci (o riduci la size).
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
- *Da definire.*
