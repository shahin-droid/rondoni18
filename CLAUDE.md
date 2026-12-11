# BTWN · Bussola – regole del progetto

Gestionale interno di BTWN – Between Contract & Design. Questo file lo legge Claude
all'inizio di ogni sessione: contiene le regole decise con il titolare, così non
dipendono dalla memoria di una singola chat. **Aggiornalo ogni volta che il titolare
dà una regola nuova.**

Si parla in italiano. Il titolare scrive spesso a voce (dettatura): interpreta il senso,
non le parole esatte.

## Struttura del repository

- Repository GitHub **shahin-droid/btwn-gestionale** (rinominato dal titolare il 04/12/2026, prima `rondoni18`: il vecchio indirizzo rimanda al nuovo).

- `gestionale/index.html` – tutta l'app (single page, un solo file: HTML, CSS, JS).
- `gestionale/SGANCIO-DA-CLAUDE.md` – cosa fare quando l'app esce da Claude e va su un sito nostro.
- `gestionale/mappa.html`, `gestionale/mappa-b2c.html` – mappe dei flussi.
- `gestionale/flusso-privato-v2.html` – schema del flusso privato v2 (tronco + binari).
- `gestionale/lib/` – pdf.js. `img/` – immagini.

## ⚠️ Riservatezza

- **Il repository è pubblico.** Mai committare dati veri: clienti, indirizzi, importi di
  commesse reali, mail, telefoni. Nel codice solo dati di esempio inventati.
- Mai mettere email o dati personali del titolare in richieste a servizi esterni.
- Niente identificativi del modello AI nei commit.

## Come si lavora (ciclo di ogni modifica)

Il titolare commenta direttamente sulla pagina (commenti sull'artifact) o scrive in chat.
Per ogni richiesta:

1. Leggi il codice interessato, modifica `gestionale/index.html`
   (per modifiche lunghe: script Python con `replace` controllati, `assert count==1`).
2. **Prova sempre con Playwright** (Chromium preinstallato) prima di pubblicare.
   Dentro Claude `confirm()` e `alert()` non funzionano: nei test forza
   `window.confirm=()=>true` per simulare l'ambiente reale.
3. Commit (con le righe di attribuzione) e push **direttamente su `main`** (deciso dal titolare il 24/11/2026).
4. Pubblica **solo la versione ufficiale** (archivio condiviso con il team, capability `db`). Dal 02/12/2026 il titolare
   non usa più la versione **prova**: non si ripubblica. Le prove si fanno in locale con Playwright prima di pubblicare.
5. Rispondi **nel thread del commento** (non in chat); in chat una riga sola.
6. Niente pull request se non richieste.

## Regole decise dal titolare (rispettale sempre)

### Interfaccia
- **Nomi dei clienti sempre in MAIUSCOLO.**
- **Commesse dei clienti di cantiere** (titolare 04/12/2026): nome = sigla del cantiere + unità + cliente, es. "TGO 10.05.25 · ROSSI MARIO",
  "OIKOS B32 · ROSSI" (`nomeCantNuovo`, le commesse vecchie si rinominano da sole all'apertura; anche `aqCrea` e "+ Cliente segnalato").
- Le opzioni escluse o non pertinenti sono **in grigio o nascoste**, mai cliccabili a vuoto.
- Dopo un'azione **resta sulla stessa pagina e nello stesso punto** (`render.keepScroll=true`): dopo il salvataggio di
  una finestra `openForm` lo fa da solo se la pagina non cambia, e `render` ripristina anche lo scorrimento dei binari.
- Testi semplici, da ufficio, non tecnici. Ogni finestra spiega cosa succede dopo.
- Dentro Claude: **niente `alert`/`confirm`/`prompt`** per decisioni importanti
  (sono disattivati e rispondono sempre "sì"). Usa `openForm(...)` con messaggi nella pagina.
  Download di `.eml`/`.ics` e `fetch` di `data:` URL sono bloccati: usa le alternative già presenti
  (`mailOutlook`, conversione base64 manuale, `scaricaStampa`/`dlPronto`).
  Anche le chiamate a siti esterni sono bloccate (es. ricerca indirizzi OpenStreetMap in `wireIndirizzo`):
  dentro Claude l'indirizzo si scrive a mano e resta il link "Vedi su Google Maps" (Street View da lì).
- **ESC disattivato** (26/11/2026): non chiude le finestre né fa uscire dalla pagina (si perdeva il lavoro); chiude solo
  menu e ingrandimenti. Le finestre si chiudono con Annulla o Salva.
- **Finestre allargabili** (titolare 03/12/2026): ogni finestra `openForm` ha "⤢ Allarga / Riduci" in alto (classe `dlg-big`, quasi tutto
  lo schermo); la scelta resta per le finestre successive (`ui.dlgBig`).
- L'intestazione della commessa resta visibile scorrendo (sticky, senza sfarfallio).
- Nelle tabelle lunghe l'**intestazione delle colonne resta fissa** scorrendo (classe `dp-scroll`: tabella che scorre
  dentro il riquadro, th sticky). Usata nel Design Pack (Prodotti, Abaco, elenco unità, scheda appartamento);
  anche la barra delle sezioni del Design Pack (`dp-nav`) resta fissa sotto l'intestazione della commessa.
- Le fasi completate si chiudono (`details.fase-chiusa`); i binari arredi/varianti scorrono separati.

### Workflow
- **Vista nuova della commessa** (semplificazione tappa 1, titolare 11/12/2026): nella scheda Workflow interruttore **Vista nuova / Vista classica**
  (`vistaNuova`, `uiSet({vista})`, per persona; di base nuova; si torna indietro quando si vuole). Vista nuova (`vnView`): riga **Regole del gioco**
  (`vnRegole`, modello `vnModello`), quattro **spie** (`vnSpie`: soldi, documenti non caricati, chi segue, scadenza/prossima data), scheda **Adesso**
  (`vnAttivita`: le attività della commessa che non sono attese, max 3, ognuna con spunta, un'azione, Rimanda, "Altro…" = apre il percorso sul
  passaggio `vnVai`), **In attesa di altri** (`VN_ATTESA`: firme del cliente, squadra, brand, merce, conferme), **Percorso** in 5 macro-fasi (`VN_MACRO`)
  + binario varianti, chiuso; "Vedi tutto il percorso" (`ui.vnPerc`) apre il workflow di sempre. In vista nuova barra delle fasi e "Assegnate a parte"
  in alto sono nascoste (`vn-hide`). Nessun dato cambia: è solo un altro modo di mostrare la commessa.
- **Le tue attività** (cruscotto, `mieAttivita`): di base solo quelle entro `ORIZZONTE` (5 gg) e le scadute; il pulsante "Mostra anche quelle
  più avanti" (`ui.attAvanti`, titolare 02/12/2026) apre la sezione "Più avanti" per portarsi avanti con il lavoro. I **to-do** (`S.todo`) sono
  promemoria liberi (a mano, ripetuti, avvisi); le attività si calcolano dal workflow e spariscono facendo il passaggio.
- Il workflow è una **catena rigida di to-do con promemoria**: niente deve essere dimenticato.
- **Righe delle attività senza pulsanti** (titolare 11/12/2026, `rigaAttivita`): solo il testo cliccabile e "Apri", che portano dentro la commessa
  (workflow, servizi o ordini); spunte, Rimanda, Passa e le altre azioni si fanno lì. Sulla riga solo il **nome della commessa** (cantiere, unità, cliente) e la scadenza (in ritardo di X gg / entro …); cosa fare e chi lo segue passando col mouse. Una riga per commessa (`unaPerComm`, "N cose da fare"). "Rimanda" è sulla riga del primo passaggio da fare della fase
  attuale o del binario (`rinvioRiga`; nelle commesse AQ sotto ogni passaggio della fase 1).
- **Rimanda un'attività** (titolare 10/12/2026, es. cliente che dice "ci sentiamo più avanti"): pulsante "Rimanda" sulla riga delle attività
  (`A.rimanda`, `c.rinvii[rk]` = {al, nota, il, da}; `rk` = passaggio). Fino alla data l'attività non è in ritardo e sta in "Più avanti";
  da quella data torna (scadenza = `al`). Si rimanda di nuovo o si toglie il rinvio dalla stessa finestra. Non spunta nulla.
- **Togliere una spunta** (titolare 04/12/2026, se spuntata per errore): `stepTogli` toglie anche i passaggi collegati (`stepCollegati`: quelli dopo
  nella catena `STEP_DOPO`, quelli spuntati da soli insieme a lui `c.stepsAuto`, l'altro binario se fatto insieme) chiedendo conferma, e la fase torna
  indietro se il passaggio è di una fase precedente. Le spunte che vengono dai dati (rate, documenti, budget) tornano finché i dati restano.
- Una fase è **verde solo se tutti i passaggi obbligatori sono fatti**, altrimenti rossa.
  Il contatore conta solo i passaggi obbligatori (flag `1` = facoltativo).
- **Tutte le fasi sono vincolate ai pagamenti**: non si va avanti se la rata collegata non è
  incassata (`pagBlocca`, `puoiAvanzare`, `STEP_PAG`, `TRIG_FASE`).
  **Nessun ordine senza acconto all'ordine incassato** (`okOrdinare` blocca, non chiede).
  Eccezione (titolare 03/12/2026): le fee di **Home Book e varianti** non bloccano documenti della casa (DWG) e brief; bloccano dalla
  progettazione in poi (`pagBlocca`). Intanto si vedono come pagamento da fare.
- **Pagamento mancante** (titolare 02/12/2026): una rata non incassata quando la commessa ha superato la sua fase (o è Chiusa) è rossa
  "Manca un pagamento" (`pagMancanti`, `pagBadge`) nel cruscotto e nell'elenco commesse. Se col cliente si è concordato di pagare più avanti,
  "Deroga" sulla rata (`formDeroga`, `r.deroga` = accordo + data facoltativa): diventa gialla "Pagamento in deroga"; passata la data torna rossa.
- Un passaggio di pagamento si spunta solo confermando l'incasso in una finestra esplicita:
  mai segnare rate incassate in automatico.
- Fase 15 "Riordino e ripristino" compare **solo se il verbale ha difetti**.
  Verbale senza difetti → firma → Finito. Dopo Finito le segnalazioni sono **ticket post-vendita**
  (garanzia 24 mesi), la commessa non torna indietro.
- Il capitolato si chiede solo se arriva dal cantiere.
- Una commessa **Chiusa** (lavoro finito) con rate non ancora incassate resta nel filtro "Attive" dell'elenco commesse (`soldiAperti`)
  finché non è tutto incassato (titolare 02/12/2026).
- Tempi dei to-do (`SLA_STEP_DEF`, decisi dal titolare il 25/11/2026; modificabili in Impostazioni › Scadenze dei to-do):
  merce in arrivo **8-9 settimane** ("È arrivata la merce?" 60 gg dall'invio o data di arrivo della conferma);
  **conferma d'ordine da ricevere 5 gg** dall'invio (`CONF_RIC_GG`), poi **verifica 2 gg** (`CONF_VER_GG`, data `o.confIl`);
  **schede di montaggio 3 gg**; **richiesta preventivo di montaggio 2 gg** (`log_prev`), **risposta della squadra 5 gg** (`log_off`);
  **sollecito al cliente per risposta o firma 4 gg** (`SLA_CLIENTE`: passaggi di firma e conferme "Con il cliente"). Il resto 3 gg.

### Pagamenti
- **Un solo piano di rate per commessa** (`rateCommessa`): ogni offerta accettata aggiunge la sua
  quota alle rate esistenti; una nuova revisione della stessa offerta sostituisce la precedente.
  Mai due "Saldo". I doppioni vecchi si uniscono all'avvio (`unisciRateDoppie`).
- La rata Home Book ha trigger `hb` (non `firma`): non deve toccare il contratto arredi.
- **Fattura unica della merce** (titolare 10/12/2026, primo uso fornitura lampade): termini di pagamento "Fornitura · fattura unica" (`forn1`,
  100% con trigger `ordine`: senza incasso la merce non si ordina). I passaggi di pagamento senza rata nel piano spariscono dal workflow
  (`trigFornitura`, `TRIG_STEP`, wrapper di `wfSteps`): niente "Acconto alla firma" e "Saldo", all'ordine "Fattura unica di tutta la merce".
- **Fatture e verifica incassi vanno all'amministratore** (passaggi `hb_fatt`, `hb_pagato`,
  `var_fatt`, `var_pagato` assegnati via `respStep`); si possono passare a un collega.
- La fee varianti è legata al binario varianti, l'Home Book alla fase Home Book.

### Chi segue la commessa
- **Capo commessa** (`c.capo`): primo contatto con il cliente, fase 1.
- **Binario arredi e Home Book** (`c.respArr`): tutti i to-do delle fasi arredo.
- **Binario varianti** (`c.respVarB`): solo i to-do della gestione varianti.
- Il capo commessa può essere uno dei due operativi. Una singola fase si può assegnare a parte (`c.respFase`).
- Ruoli utente: Amministratore, Collaboratore.

### Offerte, preventivi, ordini
- Al cliente **non si mostra il prezzo per singola voce**.
- Revisioni: l'ordine segue sempre l'**ultima revisione accettata** (`syncOrdini`), una riga per brand,
  i riordini a parte.
- Dopo il rilievo: cruscotto semplice (`#/postrilievo/<id>`), differenziale calcolato dal preventivo,
  non avanti e indietro con il workflow.
- Campo "Oggetto" con menu (cucina, mobile bagno, armadio, tavolo, sedie, madia, mobile TV, letto,
  comodino, scrivania) e testo libero.
- Riordini: Binova dal portale, Lema via mail. Nessuna trattenuta al cliente.
- Nel preventivo "Sconto cliente su tutte" (`scontoTutte`) e "Prezzo obiettivo" (`obiettivoPrev`) usano `openForm` con offerta e margine
  calcolati mentre scrivi (prima usavano `prompt`, che dentro Claude non funziona; 10/12/2026).

### Brand e sconti d'acquisto (titolare 09/12/2026)
- Gli sconti riservati a BTWN stanno **nella scheda del brand** (voce **Brand e sconti** nel menu a sinistra, `#/fornitori`, `S.fornitori`): sconto standard (`scontoAcqF`,
  anche a cascata "25+10") e sconto appartamento campione (`scontoCamp`); si possono leggere dal contratto del brand caricato nella scheda.
  Niente sconti decisi commessa per commessa: quando una riga ha il brand, lo sconto d'acquisto è quello della scheda (`scBrandStd`, `dpScFix`
  all'apertura e dopo il caricamento dei PDF; cambiando il brand sulla riga si aggiorna subito). Oggi: Pensare Casa e IMAB 46%; Le Comfort (divani, anche dentro i preventivi Pensare Casa) 25+10.
  Ricaricando i PDF una voce già presente tiene il brand scelto a mano (es. divano Le Comfort).
  Nella scheda di un brand in alto "BTWN / Brand e sconti / NOME" (clic = torna all'elenco) e il pulsante "← Tutti i brand".
- **Niente sconto abituale al cliente per brand** (titolare 09/12/2026): tolto dalle schede dei brand (`scontoCli`, si cancella all'apertura) e non si
  mette più da solo sulle righe; lo sconto cliente si decide sul preventivo o col margine target.
  Il pulsante "Sconti d'acquisto per categoria" della commessa resta solo come eccezione e vince sul brand. Da fare più avanti: compattare.

### Arredo a capitolato: chi paga (deciso 26/11/2026)
- Nella commessa si sceglie **solo il metodo** (`capFormula`, `capFormOpts`): nel prezzo di vendita (tutto lo sviluppatore),
  on top (tutto l'acquirente) oppure **"Quota per appartamento"** (`CAP_QUOTA_U`, `isQuotaU`). La cifra dello sviluppatore
  **non è uguale per tutti**: si scrive su ogni appartamento (`u.dpQuota`, colonna "Quota sviluppatore" nel Capitolato);
  il resto lo paga l'acquirente nella personalizzazione (`quotaSvilU`). "Metà e metà" resta solo per le commesse vecchie.

### Ordine delle fasi B2B (WF_PACK, deciso 26/11/2026)
- Contatto → Presentazione servizi → Arredo a capitolato (metodo) → Parte documentale (DWG) → **Simulazioni** (`op_simul`:
  1–2 tipologici campione, simulazioni, presentate, ok dello sviluppatore) → **Accordo quadro** (inviato, firmato) →
  Capitolati arredi (tutti i tipologici / design pack) → Progetti e preventivi → Offerta → Personalizzazioni → …
  Le commesse create prima si spostano da sole alla fase giusta (`c.wfpk2`).

### Pack fatti dal brand (deciso 26/11/2026)
- Fase "Capitolati arredi" del B2B: "Chi prepara i pack" = noi oppure **il brand o le sue agenzie** (`c.progChi`, `c.progBrand`,
  `progBrand`). Se è il brand i passaggi diventano "Mandati a [brand] DWG e tipologici" (`op_pack_rich`, 2 gg) →
  "Ricevuti da [brand] i pack" (`op_pacchetti`, attesa esterna, `c.progData` data prevista di ricezione, se manca 10 gg dalla richiesta; poi "sollecita") →
  "Controllati progetti e preventivi ricevuti". Chi li segue (es. Matteo) si assegna sul passaggio.

### Design Pack per appartamento (B2B, accordo quadro Design Pack, deciso il 26/11/2026)
- Commessa B2B con servizio Leve commerciali e formula **`designpack`** (`isDP`): scheda "Design Pack" (`dpView`).
  Primo uso: operazione di uno sviluppatore con 27 unità, arredi del gruppo IMAB / Pensare Casa (ogni brand il suo sconto).
- **Si parte dall'abaco** (deciso dal titolare 26/11/2026): dall'analisi dei DWG si creano gli **arredi tipo** della commessa
  (`c.dpAbaco`: K1 cucina 3 m, ARM1, B1, divano, tavolo, sedie… con brand, listino, sconto d'acquisto, sconto cliente, "Fissi")
  e si **assegnano agli appartamenti** dove vanno bene (`u.dpAss` per posto: Cucina, Armadio, Armadio 2, …; "Assegna" su più
  appartamenti insieme o la matrice "Arredi tipo per appartamento"). Il pack di un appartamento = somma degli arredi tipo
  assegnati (`dpRighe`) + eventuali voci in più solo sue. Cambiando un arredo tipo cambiano tutti i pack che lo usano.
- **Scheda Design Pack in tre sezioni** (`ui.dpSez`, titolare 30/11/2026): **1 · Prodotti** (catalogo della commessa =
  abaco degli arredi tipo, caricabile dai PDF) → **2 · Abaco unità ↔ prodotti** (matrice appartamenti × prodotti) →
  **3 · Offerta per unità** (pack, quota sviluppatore, prezzo al cliente, forfait). **Margine target** della commessa
  (`c.dpMarg`, default 30%): per ogni prodotto "→ x%" = sconto cliente che dà il margine (`dpScTarget`), "Applica il margine
  target a tutti"; colonna Margine per prodotto (`dpMargProd`). La scheda "Tipologici" nel Design Pack si chiama
  "Tipologie appartamenti" (BILO/TRILO…): i prodotti tipo stanno nella sezione Prodotti.
- **Prodotti dell'operazione** (30/11/2026): nell'Abaco i pulsanti ●/○ per categoria (`c.dpCatsOff`, `dpCatOff`) tolgono
  o rimettono una categoria (es. niente tavolo e sedie): spenta = colonna nascosta e fuori da tutti i pack. Solo in alcuni
  appartamenti = categoria accesa e "—" negli altri. Le categorie senza prodotti si creano da lì (+ Tavolo…).
- **Due metodi per commessa** (`c.dpModo`, pulsante "Metodo" nella barra, deciso 30/11/2026): **prodotti + abaco** (sopra)
  oppure **preventivo per appartamento** (`'preventivi'`): quando il brand manda un preventivo già fatto per ogni unità, senza
  codici prodotto. Sezioni: 1 · Preventivi per unità (`dpPrevView`: caricati/mancanti, voci, listino, costo, offerta, margine;
  "Applica il margine target a tutti" `dpPrevTarget`) → 2 · Offerta per unità. Il PDF scrive le voci dell'unità (`u.dp.righe`,
  ricaricando restano gli sconti cliente sulle voci uguali). Passando al metodo preventivi i prodotti agganciati diventano
  voci delle unità. Branda Castiglioni usa il metodo preventivi. Sul montaggio il margine target può dare uno sconto negativo
  (= ricarico sul costo).
- **Preventivi PDF del brand** (Pensare Casa fa un PDF per appartamento): "Carica i preventivi PDF del brand" (`dpPdf`, anche
  molti file insieme) legge "APPARTAMENTO P-01.01", le sezioni e per ogni voce descrizione, "Totale Listino € X + IVA" e
  "Prezzo Between € Y + IVA", più il trasporto e montaggio (`pdfRigheCol`, `pcParse`, `pcCat`: una voce che comincia con "Cucina" è sempre Cucina,
  anche se nomina forno o frigo; Elettrodomestici solo per pacchetti/elettrodomestici a sé).
  Se nella stessa cella ci sono cucina + pacchetto elettrodomestici con un solo prezzo, si divide in due prodotti
  (Cucina + Elettrodomestici) usando il prezzo del pacchetto già presente nell'abaco. **Con il metodo preventivi no** (titolare 30/11/2026, P-01.01: il listino della cucina è quello del PDF, il totale è "No Elettrodomestici"):
  la cucina tiene il prezzo del PDF e il pacchetto è una voce a 0 € "compreso nel prezzo della cucina". Le righe di descrizione dopo il prezzo
  restano della voce anche se maiuscole quando dopo arriva una sezione o il totale. Le righe di descrizione sotto il
  prezzo che iniziano in minuscolo o con una cifra restano della voce sopra (`coda`). Trova l'unità (`normCod`:
  P-01.01 = P-1-01; codice = P (piano) + piano + codice dell'unità nel piano: P-1 = piano −1, PR = piano rialzato, P1/P2/P3 = piano 1/2/3
  si scrive col **punto** prima dell'unità (titolare 30/11/2026: P-1.01, PR.01, P2.05; `fmtCodUnita`, anche nell'import Excel);
  il codice letto nel PDF resta in `u.dpFonte.cod` e si vede accanto all'unità), crea o riusa gli arredi tipo nell'abaco (stessa categoria + descrizione + listino = stesso arredo) e li
  assegna (`pcApplica`). Listini convertiti IVA inclusa, sconto d'acquisto = 1 − prezzo/listino. I prezzi del PDF sono arrotondati all'euro: lo sconto più
  frequente della commessa (al mezzo punto) vale per tutte le voci entro 0,35 punti (`dpScontoComune`, es. Pensare Casa 46%; il divano con altro sconto resta; titolare 09/12/2026). Con il metodo preventivi le voci nuove
  prendono subito lo sconto cliente del margine target (offerta e prezzo al cliente escono al caricamento, titolare 03/12/2026).
- Ogni appartamento ha il **suo pack** (`u.dp.righe`: categoria `CAT_DP`, brand, q.tà, listino, sconto d'acquisto dal brand,
  flag "Fissi", "Sc. cliente %" per riga → offerta calcolata `offA` se non scritta a mano); due offerte: **Full pack** (`u.dp.off`) e **Arredi fissi** (`u.dp.offFissi`). Importi salvati **IVA inclusa**,
  trasporto e montaggio compresi, come nel Design Pack presentato (`dpK`). **A schermo tutto IVA esclusa con l'ivato sotto** (titolare 30/11/2026,
  `ivaDue`); le caselle listino/offerta si scrivono + IVA (`data-iva`, il programma salva × 1,22).
- **Come si fa il prezzo** (titolare 30/11/2026): listino → sconto d'acquisto solo sui prodotti (non sul montaggio) → costo merce +
  costo montaggio → **offerta = costo ÷ (1 − margine target)** (25, 28, 30 punti…, `dpScTarget` senza limite al listino: il cliente vede
  solo il totale) → **al cliente = offerta − quota sviluppatore**, tutto + IVA (es. offerta 18 − quota 3 = 15; in `dpCalc` `cli = off − q×1,22`
  perché gli importi sono salvati IVA inclusa). Riquadro "Come si arriva al prezzo" e pulsante "Offerta col margine x%" (`dpUnTarget`)
  nella scheda dell'appartamento; "Applica il margine target a tutti" chiede se togliere le offerte scritte a mano.
- **Sconti d'acquisto per categoria** (titolare 09/12/2026): pulsante nella barra dei preventivi (`dpScCat`, `c.dpScCat`, es. Divano "25+10" =
  32,5%): vince sullo sconto ricavato dal PDF in tutti gli appartamenti, anche ricaricando i PDF (`dpScFix`, anche all'apertura).
- **Offerte inviate = bloccate** (titolare 09/12/2026): quando i Design Pack sono stati mandati, "🔒 Blocca le offerte (inviate)" (`c.dpOffLock` = data,
  `dpMargCtrl`): l'offerta al cliente non si ricalcola più (margine target, "→ x%", sconto cliente delle righe fermi); se cambia il costo (sconti dei brand)
  cambia solo il **margine reale** di BTWN (`dpMargReale`), mostrato al posto del margine target. Branda Castiglioni bloccata il 09/12/2026 (24,9% → 26,4%).
- **Trasporto e montaggio** (titolare 09/12/2026): costo = quello del PDF del brand (circa il 10% del prezzo del brand a BTWN); **al cliente = 10%
  dell'offerta dei prodotti** (`dpMontP`, `c.dpMontPerc`, casella "Montaggio % dell'offerta" accanto al margine target; calcolato in `dpCalc`, che
  riscrive lo sconto cliente della voce montaggio). Tutto + IVA a schermo.
- **Quota dello sviluppatore IVA inclusa** (titolare 03/12/2026, sostituisce "+ IVA" del 26/11): `u.dpQuota` si scrive IVA inclusa
  (es. 2.000 € = 1.639,34 € + IVA); in `dpCalc` `qI` = IVA inclusa, `q` = imponibile (colonne e rata allo sviluppatore), al cliente = offerta IVA
  incl. − quota IVA incl. (es. 19.419,16 − 2.000 = 17.419,16).
- **Quota dello sviluppatore** per unità (`u.dpQuota`, 2.000–3.000 €) (storico: + IVA): BTWN la fattura allo sviluppatore come
  consulenza commerciale strategica (deciso 26/11/2026). **Al cliente = offerta − quota** (come nell'Excel
  "listino / offerta / offerta al cliente"). Unità, tipologie e quote si incollano dall'Excel (`dpImporta`: codice ·
  tipologia · quota · listino · offerta). L'Excel vero resta al titolare: mai nel repository.
- **Adesione** (`dpAdesione`): acquirente, pack scelto, data adesione e preliminare. Con preliminare + adesione matura il
  corrispettivo: rata allo sviluppatore (`dpUnita`). Nasce la personalizzazione (`p.dp`): righe del pack come "capitolato",
  più la riga "prezzo riservato" (al cliente). Il cliente può togliere arredi (**il valore tolto resta nel conteggio**) e
  cambiarli: paga solo il **differenziale di listino** in più; di base puro differenziale (`scDiff` 0), lo sconto si decide dopo.
- **Logica** (titolare 26/11/2026): commessa = cantiere (es. 27 unità); ogni unità ha codice, quota sviluppatore, il suo
  design pack con gli item e il prezzo per l'acquirente. Quando l'acquirente aderisce l'unità diventa **"B27 · ROSSI MARIO"**
  (`unitaNome`) e parte la sua gestione: personalizzazione, nuove revisioni (rev. 2…) sul suo preventivo.
- **Scheda dell'appartamento** (30/11/2026): clic sul codice → si apre in cima alla sezione Offerta per unità (`dpSel`,
  `#dpUnita`) con il riquadro cliente (`dpClienteBox`): prima dell'adesione "Aderisce"; dopo, "B27 · CLIENTE", pack scelto e
  l'elenco delle revisioni della personalizzazione (rev., stato, listino, differenziale, prezzo) con "Apri". Sotto restano i
  prodotti del Design Pack di partenza. Nella personalizzazione le righe del pack ricordano il valore di partenza
  (`listinoPack`, `qtaPack`, `scAcqPack`): se cambi listino o quantità di una voce (es. K1 + componenti = +5.000) il
  differenziale si calcola da solo.
- **Rate dell'acquirente separate per appartamento** (`rateUnita`, piano "Fornitura privati" 20/40/40): all'accettazione
  della personalizzazione ogni acquirente ha le sue rate, legate all'unità e intestate a lui (`dpCliente`, `dpSlot`).
  Eccezione voluta a "un solo piano per commessa". Una revisione accettata aggiorna le rate non fatturate; se una parte è
  già fatturata la differenza va in "(integrazione)". Le rate dello sviluppatore (quota, forfait) restano a parte.
- **Garanzia minima / forfait** (art. 6.3): interruttore "C'è un forfait" (`c.dpForfaitOn`) e una **frase da completare**
  come nel contratto (`dpFrase`): "Se entro [8] mesi dalla consegna dei materiali ([data]) non ci sono almeno [4] appartamenti
  con preliminare e adesione, lo sviluppatore paga [6.000] € + IVA" + riga "Quindi: scadenza…". Promemoria all'amministratore
  30 giorni prima se la soglia non è raggiunta; scaduto → to-do e "Crea la rata del forfait".

### Cantieri convenzionati · segnalazioni (titolare 03/12/2026)
- Cantiere dove lo sviluppatore **segnala gratis** gli acquirenti; noi offriamo varianti, Home Book e arredi, **ognuno con il suo contratto**
  (`contratti:'separati'`). Niente capitolati né formule commerciali. Dati in `S.cantieri` (`formCantiere`, vista `#/cantiere/<id>` `vCantiere`,
  riquadro "Cantieri convenzionati" in Commesse): sviluppatore, sigla, referente, **documenti comuni** chiesti una volta sola (`DOC_CANT`:
  DWG, capitolato, schemi impianti, scadenze varianti, listini), **unità** (`k.unita`, DWG per unità), clienti segnalati (`clientiCantiere`,
  `cantiereDi`: `c.cantiereId` o stessa sigla), lavori per lo sviluppatore (fatture al suo cliente).
- "+ Cliente segnalato" (`formNuovoContatto(pre)`): contatto con cantiere, unità e data di segnalazione, contratti separati. Il cliente
  **eredita il DWG** della sua unità (o del cantiere): `autoPassi` spunta `dwg_fonte/dwg_rich/dwg`. Primo cantiere: OIKOS Burago; poi Blossom.

### Cantiere con accordo quadro varianti (titolare 03/12/2026, primo uso The Green One)
- La proprietà incarica BTWN in esclusiva della gestione varianti di più edifici. Il cantiere ha `k.aq` (`formAQ`: proprietà `propId`,
  fee acquirente `pCli` 0,5%, fee proprietà `pProp` 0,2%, consegne previste per edificio, penali, note) e la vista `vCantiereAQ`.
- Ogni acquirente firma l'accordo varianti e paga lo 0,5% + IVA del prezzo alla firma (solo se chiede varianti); la proprietà paga lo 0,2% + IVA
  del prezzo di **tutte** le unità vendute (consulenza fino al verbale di fine lavori). Penali per ritardo: **a parte, con accordo transitorio**
  (nessun calcolo automatico). Per ora la fee 0,2% si fattura alla società di commercializzazione.
- **Una riga per unità** (`k.unita`, `u.aq=1`, codice edificio.piano.interno es. 07.01.06) che sostituisce la "bibbia clienti" in Excel:
  acquirente, prezzo, pack arredo, primo incontro, esito (non fa varianti / in uscita), accordo, fattura della fee (`fattCliId`), solleciti,
  in gestione con la D.L., schede firmate, finiture, verbale, fattura alla proprietà (`fattPropId`), interesse arredo (`formUnitaAQ`).
  La fase si calcola (`aqFase`): da contattare → accordo da firmare → fee da fatturare/incassare → scelte da firmare / in gestione → varianti
  firmate (finiture gennaio–febbraio 2027). Filtri per edificio e fase. L'Excel vero resta al titolare.
- **Ogni unità venduta è un cliente vero** (titolare 04/12/2026, sostituisce "solo vista dell'Excel"): "Crea le commesse" (`aqCrea`, idempotente)
  apre una commessa per acquirente "NOME · TGO 08.05.25" (`c.aq`, `contratti:'separati'`, servizio varianti) con i passaggi già fatti presi
  dall'unità e la fee 0,5% come rata `varianti` (dalla fattura collegata). Workflow AQ (`isAQ`, `varWF`): primo contatto + primo incontro
  (`aq_inc1`) → Accordo varianti (o "Senza varianti" `aq_novar`) → binario `WF_VAR_AQ` (step 1 alla D.L., schede firmate, step 2 finiture dal
  `k.aq.finDal`, extracapitolato, coordinamento, verifica, difformità, verbale). To-do con il codice dell'unità; i tempi partono dalla creazione.
  La fase in tabella si calcola dalla commessa (`aqFase`).
  **Primo contatto AQ** (titolare 11/12/2026, `aqContattoSt`): presentazione di BTWN e della gestione varianti (`contatto`) → **fissa la data del primo
  incontro** (`aq_app`, "Fissa l'incontro"; se il cliente dice di risentirsi più avanti: "Rimanda" con la data del richiamo) → contratto di gestione
  varianti mandato e **firmato prima dell'incontro** (`var_acc_invio`, `var_accordo`) → **incontro fatto con l'esito** (`aq_inc1`, "Incontro fatto",
  `A.aqEsitoInc`: fa varianti / non fa varianti). Se non fa varianti contratto e fee non servono (facoltativi) e resta la conferma scritta `aq_novar`;
  se fa varianti la fase dopo è la fee (`var_pagato`) e il binario varianti parte con accordo firmato + incontro fatto. Fasi in tabella: Incontro da
  fissare (`fissa`), Primo incontro fissato (`inc`). Migrazione una tantum `c.aqApp2`.
  Contratto **a mano** (titolare 11/12/2026, cliente che non lo vuole per mail): "A mano all'incontro" sulla riga del contratto (`c.aqContrMano`): i due
  passaggi del contratto diventano facoltativi e in "Incontro fatto" la spunta "firmato all'incontro" li segna con la data dell'incontro.
  **La procedura varianti parte solo dopo la fee incassata** (`aqVarOk`: incontro fatto + accordo firmato + `var_pagato`; chi aveva già iniziato il
  binario continua). Fa varianti → fattura della fee secondo contratto → incasso → binario. Non fa varianti → nessuna fattura.
  Terzo esito **"Ci deve pensare"** (titolare 11/12/2026, `c.aqEsito='pensa'`): si sceglie quando risentirlo (rinvio `c.rinvii.aq_decide`, di base 7 gg);
  la fase dopo diventa "Il cliente ci sta pensando" (`aq_decide`, pulsante "Ha deciso" = stessa finestra), niente fee né varianti finché non decide.
  In tabella "Ci sta pensando · risentire il …" (`pensa`); anche nella scheda dell'unità.
  L'esito resta **scritto sulla riga** "Primo incontro varianti fatto" (`aqEsitoTag`: "Esito: fa varianti / non fa varianti / ci sta pensando · risentire il …",
  con "Cambia"); lo storico delle decisioni in `c.aqEsitoLog` (passando sopra l'etichetta). Spuntare la casella dell'incontro apre la finestra dell'esito.
  **Storico per passaggio** (titolare 11/12/2026, sostituisce il "Diario dei contatti" in cima alla fase): sotto ogni riga della fase 1 AQ ci sono
  "+ Nota" e "Rimanda" e, a tendina, "Storico di questo passaggio: N voci · rimandato X volte" (`aqStoria`, `aqDiario(c,k)`): note (`c.aqDiario` con `k`),
  rinvii ed esiti dell'incontro (`c.aqEsitoLog` con `k`), dal più recente. **Azioni su più clienti** (spunta + barra, `formAqBulk`): segna un passaggio, solleciti
  (una bozza Outlook per cliente), fatture della fee (numero e data → Fatturata), attiva l'arredo. L'**arredo** si attiva nella stessa commessa
  (`aqAttivaArredo`: aggiunge Fornitura arredi, compaiono le fasi arredo). Le commesse AQ senza arredo e la commessa della proprietà
  (`c.aqProp`, B2B con le rate 0,2%) non compaiono nell'elenco Commesse se non cercate.

### Richieste dai moduli pubblici · campagne (titolare 04/12/2026, primo uso The Green One – Lotto 1 con BeCò)
- Il gestionale vive in Claude (solo utenti invitati): il **modulo pubblico** sta fuori, in `docs/index.html` (GitHub Pages del repo dalla cartella `docs`, dominio **arredo.btwn.it** con `docs/CNAME`;
  solo `docs` è pubblicato, mai la cartella principale; link `RQ_BASE` + `?c=<codice campagna>`, es. https://arredo.btwn.it/?c=tgo-l1), da smartphone e senza login, due passaggi (tipologia, stato arredo, ambienti mancanti, entro quando,
  facoltativi altri preventivi e budget → nome, email, telefono, nota, privacy `docs/privacy.html`), pulsante «Chiedete di essere ricontattati».
  **Mai importi, voucher o contributi della proprietà nella pagina** finché non sono definiti. Testo per campagna nell'oggetto `CAMPAGNE` della pagina.
- Invio con **FormSubmit** (nessun account; la prima volta arriva a info@btwn.it la mail di attivazione da confermare): mail a info@btwn.it = notifica
  al team, con il link al gestionale e il codice `BTWNRQ1:<base64url JSON>:FINE`. Il gestionale legge quelle mail da Outlook (`rqControlla`: casella
  propria e, se c'è accesso, la condivisa `RQ_CASELLA`; ogni 5 minuti mentre è aperto e aprendo Richieste) e crea la richiesta (`S.richieste`, `rqDaDati`):
  campagna, origine, data di arrivo, stato **Da contattare**, aggancio al cliente in rubrica (email, telefono, nome: `rqCliente`) e il to-do
  "Richiama…" (`td_<id>`, a `resp` della campagna o all'amministratore; scadenza da `rqUrg`). Nessun doppione: stesso invio = stesso `rid` (`rq_<rid>`),
  stesse risposte = scartata. Chi risponde alla mail invece del modulo: "Richiesta a mano".
- Vista **Richieste** (`#/richieste`, `vRichieste`): **Richiamare** (`rqUrg`: consegna, altri preventivi in corso, giorni di attesa) separato dal
  **Potenziale** (`rqPot`: ambienti, cucina, tipologia, stato dell'arredo, budget); ambienti, consegna, budget, altri preventivi; stato
  (Da contattare → Contattata / Appuntamento fissato chiudono il to-do; Non interessata; Diventata commessa con "Crea contatto e commessa").
- **Campagne** (`S.campagne`, `formCampagna`): nome, codice nel link, origine, cantiere, commessa associata, chi richiama, titolo e testo della pagina.
  Per un cantiere nuovo: campagna nel gestionale + voce in `CAMPAGNE` di `docs/index.html`.

### Verbale di fine lavori
- Squadre con smartphone: pagina verbale digitale con foto; anche versione cartacea.
- "Nessun difetto" è sempre possibile.
- Due parti separate: **chi compila** (Squadra di montaggio / BTWN / Cliente + nome) e
  **chi firma per accettazione** (Cliente / Impresa / Proprietà + nome + firma).
- Al cliente resta la copia firmata.

### Varianti
- Modifiche del cliente tra invio e firma: ping-pong di conferme ("Con il cliente").
- Coordinamento con il cantiere prima della verifica; difformità dopo la verifica, con ticket
  al cantiere (scheda Difformità: aggiungi/modifica/elimina). "Cantiere ha sistemato" non si spunta
  se ci sono difformità aperte.

### Flusso privato v2 (in uso dal 24/11/2026; schema in `gestionale/flusso-privato-v2.html`)
- Nel codice: fasi `contatto`, `homebook` (= Incarico BTWN), `dwg` (= Documenti della casa) sono il
  **tronco** (`TRONCO`); punti d'incontro in `INCONTRI` (+ `c.insieme`); fonte documenti `c.docFonte`;
  righe di pagamento = `STEP_PAG` (`hb_pagato` copre rate `hb` e `varianti`), dettaglio in `stepExtra`.
  Migrazione delle commesse vecchie con `c.wfp4` (le nuove nascono con `wfp2/wfp3/wfp4`).
- **Tronco comune** (capo commessa): primo contatto → **incarico unico** (un contratto con i servizi
  scelti: Home Book, varianti o entrambi; una fattura con le righe; se una parte la paga un altro,
  fattura separata a lui) → **documenti della casa richiesti una volta sola**.
- **Contratti separati** (titolare 03/12/2026, privati e clienti di cantiere): in Configura › Condizioni "Come si firmano i servizi"
  (`c.contratti`: '' = incarico unico, 'separati'). Con 'separati' la fase `homebook` si chiama "Incarichi BTWN" e ha per ogni servizio
  contratto, firma e incasso: Home Book `hb_invio/hb_firma/hb_pagato` (rata `hb`), varianti `var_acc_invio/var_accordo/var_pagato`
  (rata `varianti`, `pagTr(k,c)`). Il contratto arredi resta sempre a parte.
  Documenti (titolare 03/12/2026): con 'separati' i passaggi Home Book chiedono **ACCORDO HOME BOOK** / **ACCORDO HOME BOOK FIRMATO**
  (`docStep`, cartella 00_INCARICO); le varianti ACCORDO VARIANTI / FIRMATO. Caricando un documento con il tipo scelto in Documenti
  si spunta da solo il passaggio che lo chiede (`uploadDocs`).
- **DWG nel privato**: spesso non c'è sviluppatore né impresa. Fonte da scegliere: cliente, architetto
  del cliente, impresa, studio di progettazione, oppure **non esiste → rilievo dello stato di fatto**.
- **Punti d'incontro flessibili** (brief, presentazione, sopralluogo): insieme di default se entrambi
  i binari sono attivi, ma sempre separabili. Mai rigidi.
- Lo schema impianti dipende dal layout arredo, ma alcune richieste sono sganciate (es. presa
  aspirapolvere): **avviso, non blocco**.
- **Responsabili**: ognuno fa il suo binario (non tutto al capo commessa); assegnazione automatica
  per binario, sempre modificabile anche per singolo passaggio.
- **Preventivo di montaggio** (deciso il 25/11/2026): si chiede alla squadra **solo quando il cliente ha detto sì
  all'offerta arredi senza modifiche** (`accetta`) → primo passaggio della fase Contratto arredi (`log_prev`, entro 2 gg),
  la squadra risponde entro 5 gg (`log_off`, attesa esterna con sollecito), poi offerta con montaggio e firma (`firma` dopo `log_off`).
- I controlli automatici restano visibili: non perdere mai il controllo della commessa.
- Pagamenti come **una riga per rata**: da provare e far validare al titolare.
- **Varianti, tre situazioni**: A privato senza cantiere (paga il cliente); B cliente in un cantiere
  (paga cliente o sviluppatore); C cantiere con accordo quadro (impianti elettrico/idrico, architettonico = modifica pareti,
  finiture di capitolato: pavimenti, rivestimenti, sanitari, rubinetterie; extra capitolato: rubinetterie
  o pavimenti diversi/superiori, pagatore cliente/sviluppatore/ripartito, eventuale fee proprietà per monitoraggio
  cantiere) → **C va disegnata a parte**, con la parte B2B.

### Pianta di massima: privato con varianti e arredi (titolare 04/12/2026, primo uso OIKOS 88P)
- Dopo il brief fatto insieme (Alberto tecnico, Matteo arredo in pianta, solo ingombri) c'è un passaggio comune prima del progetto arredi
  (`conPianta`, `c.pianta`, `WF_VAR_PIANTA`; fase "Brief e pianta di massima"): chi segue le varianti **aggiorna il DWG (muri, porte, idrico)**
  e scrive la **data di consegna** (`pe_dwg`, `c.peDwg`) → chi fa l'arredo vede il to-do del **layout arredo di massima** da quella data
  (`pe_layout`) → **presentazione insieme al cliente** di architettonico + idrico + arredo di massima (`pe_pres`) → **il cliente conferma** (`pe_ok`)
  → in parallelo progetto **elettrico** tenendo conto degli arredi (`imp_prog`, poi presentazione, firma, invio al cantiere come prima) e
  **progettazione arredi** vera. L'elettrico si discute dopo il layout, non nella prima call.
- Binario arredi (titolare 04/12/2026): call fatta → note emerse o resoconto Fireflies (`incontro`; budget facoltativo) → aspetta il DWG →
  layout (`pe_layout`) → **fissa la nuova call** con il cliente (`pe_app`) → presentazione insieme → se il cliente chiede **modifiche**
  ("Passa le modifiche", `formModPianta`: architettonico e idrico a chi segue le varianti, arredo a chi fa l'arredo, o tutte e due; to-do con `t.pe`)
  → fatte tutte, to-do "ripresenta" (`pe_ripres`, call o mail) → **conferma e firma** del cliente in call o per mail (`pe_ok`, documento
  PIANTA DI MASSIMA FIRMATA). Poi chi fa l'arredo esce di scena e chi segue le varianti fa l'elettrico con i clienti; chi fa l'arredo fissa un
  **incontro dedicato all'arredo** (fase `incarredo`: `ba_app` fissa, `ba_inc` fatto con note `c.noteArredo` su budget, finiture, materiali,
  tessuti, `budget`) e solo dopo progetta e preventiva gli arredi. Il budget non si chiede più nella prima call.
- **Note e appunti** (titolare 04/12/2026): sotto il brief arredo (`incontro`, `noteRaccolta`), il brief varianti (`var_richieste`, `noteVarianti`)
  e l'incontro arredo (`ba_inc`, `noteArredo`) ci sono note, "Importa dal resoconto Fireflies" (nel campo giusto, `ffCampo`) e **"Foto degli
  appunti"** dal telefono (`caricaAppunti`: ridotta a 1600 px, tipo APPUNTI BRIEF, `f.appunti` = passaggio, copia su OneDrive in 02_BRIEF).
  "Trasforma in testo" chiede a Claude di trascriverla nelle note (capability `sample` con immagini, `appuntiTesto`); se non si può resta la foto.
  La versione ufficiale dichiara quindi anche `sample: {images: true}`.
- Si decide una volta per commessa (`piantaDecidi`): sì se è ancora al brief, le commesse già oltre restano come prima.

### Rilievo
- Si fa solo quando la casa è **rilevabile**: lo conferma l'impresa o l'architetto del cliente (a volte il
  cliente o la direzione lavori). Passaggio `ril_pronto` + riquadro "Casa rilevabile" (`c.rilevabile`:
  chi, referente, data, confermata, sollecito, storico). Finché non è confermato c'è un to-do di sollecito;
  "Rispondi al cliente" prepara la mail su quando si fa il rilievo. Con le varianti e il sopralluogo
  insieme, "cantiere pronto" (`var_pronto`) e casa rilevabile si spuntano a vicenda.
- **Fase Rilievo** (titolare 04/12/2026; il rilievo serve all'arredo e sta nel binario arredo): tre scelte in cima (`rilStato` = `c.rilievo`,
  `rilievoMode`), ognuna con i suoi passaggi (`RILIEVO_STEPS`), niente di più articolato:
  **Non rilevabile** (`attesa`, di base): `ril_rich` data indicativa del possibile rilievo (campo data sulla riga, `rilData`; si può scrivere già
  creando la commessa, campo "Data indicativa del rilievo") → `ril_pronto` "Conferma la data del rilievo" (to-do da 7 gg prima, pulsante
  "Confermata" `rilConferma`, "Slitta: cambia la data") → `ril_app` fissa il giorno in cui vai a fare il rilievo (appuntamento, "Cambia la data") →
  `ril_uscita` rilievo fatto, caricalo. **Casa rilevabile**: subito `ril_app` (to-do da quando si sceglie, `c.rilievoDal`) → `ril_uscita`.
  **Procedura speciale**: i passaggi della procedura speciale. Chi ha dato la data (impresa, cliente…) e la data del cantiere nel form `A.rilevabile`.
- **Fase Post rilievo** separata (titolare 04/12/2026, `postrilievo` dopo `rilievo`): riquadro "Cruscotto post-rilievo · rev. N" (`diffRilievoBox`)
  e i passaggi riprogetta/listini (`ril_adegua`), salva il cruscotto (`ril_diff`), offerta post-rilievo firmata (`ril_rifirma`); con procedura
  speciale sono facoltativi. Le commesse già oltre il rilievo scalano di una fase una volta sola (`migraPR`, `c.wfpr`, chiamata anche in `avanzaAuto`).
  Sopra resta la scelta (`rilStato`, `c.rilievo`): Casa rilevabile · Non rilevabile (`'attesa'`) · Procedura speciale (`'speciale'`).
- **Data master del cantiere** (25/11/2026): per i clienti di un cantiere (stessa sigla, `siglaCantiere`) la data in cui è
  rilevabile si registra una volta per tutto il cantiere (`S.rilCantiere[sigla]`, "Vale per: Tutto il cantiere") e scende
  su tutti gli appartamenti, anche quelli creati dopo (`rilDaMaster`). Un appartamento può avere una data propria
  (`c.rilevabile.proprio`, "Solo questo appartamento") e tornare alla data del cantiere. Il to-do "casa rilevabile?"
  non scade prima della data prevista. Primo uso: cantiere Blossom (rilevabile dal 10/01/2027).

### Banca
- Estratto conto (PDF Banco BPM, CSV dell'home banking o **Excel .xlsx**: Banco BPM "Saldo e Movimenti" non dà il CSV) caricato
  in **Economia**, anche più file insieme → `movimentiDaFile` (`movimentiDaTesto` / `movimentiDaCsv` / `movimentiDaXlsx`, il .xls vecchio no) → `candidatiRata` (importo con/senza IVA o totale fattura, nome cliente, n. fattura) →
  `formBanca`: **propone, l'amministratore conferma** (mai incassi automatici). Movimenti in `S.banca`
  (abbinato / ignorato / da abbinare). Mai committare estratti conto o dati bancari veri.
- **Riconciliazione fatture ↔ banca** (titolare 03/12/2026, Economia, `riconcilia`/`riconciliaPanel`): abbina fatture emesse e bonifici in entrata
  (stesso importo + nome o numero di fattura in causale; un bonifico per più fatture; una fattura in più bonifici; stesso nome con importo
  diverso = "da chiarire"). Mostra fatture non pagate con i giorni dall'emissione, bonifici senza fattura, incassate senza bonifico
  (compensazioni). "Controlla e conferma" segna incassate solo quelle spuntate (fattura, rate, movimento abbinato). Esclude le fatture annullate
  da nota di credito e quelle precedenti all'estratto conto caricato (45 gg prima del primo movimento).

### Fatture (Fattura SMART – Wolters Kluwer, sme.genya.it)
- Nessuna API pubblica: si caricano in **Economia → Fatture emesse → "Da Fattura SMART"** gli XML FatturaPA
  (anche firmati `.p7m`), l'export Excel/CSV (con lo stato SdI) → `caricaFattureSmart` → `formFattureSmart`.
- Emesse (`S.fatture`, cedente = P.IVA BTWN): cliente per CF/P.IVA (`clienteDaFattura`), rata proposta
  (`rateCandFatt`); confermando la rata passa a Fatturata con numero/data/`fatturaId`. Stato SdI scartata/
  mancata consegna/rifiutata → to-do all'amministratore (`avvisiSdi`).
- Ricevute (`S.fattureRic`): fornitore per P.IVA/nome, collegate a ordine o commessa (`ordiniCandFatt`);
  il costo reale entra in `costiCommessa`; se diverso dalla conferma d'ordine → to-do di verifica.
- **Verificato:** Fattura SMART NON accetta XML di fatture attive da inviare (l'import XML è solo storico,
  non va allo SdI). Quindi "Dati fattura" sulla rata (`formFatturaXml`) prepara i dati da copiare in
  Fattura SMART (Nuova fattura); l'XML si scarica solo come archivio. Fattura SMART importa anche
  anagrafiche clienti/fornitori/prodotti. Dentro il programma non c'è un canale per l'assistenza:
  la richiesta API a Wolters Kluwer va via mail (bozza in Outlook).
- Sempre: propone, l'amministratore conferma. Mai fatture vere nel repository (test con XML sintetici).
- **Incasso della fattura emessa** (titolare 02/12/2026): colonna "Incasso" nell'elenco Fatture emesse (`incassoFatt`): incassata se le rate
  collegate sono incassate, oppure segnata a mano con "Segna incassata" (`formIncassoFatt`, `f.incasso` = data, come: bonifico,
  **compensazione**, contanti, carta, altro conto; nota). Serve per i pagamenti senza bonifico abbinabile (es. MO1950 compensa le partite).
  Una fattura annullata da una nota di credito dello stesso cliente e importo (stesso anno, NC successiva) si vede "Annullata · nota di credito n." (`ncAnnulla`;
  una NC annulla una sola fattura, la più recente non incassata).
- **Carica fattura emessa dalla commessa** (titolare 03/12/2026, scheda Pagamenti, `formFatturaCommessa`): per le fatture fatte fuori dal
  gestionale. Legge XML/p7m/PDF, propone le rate per importo (una, o la somma di 2-3) o per descrizione delle righe (`trigDaDescr`: varianti,
  Home Book…), crea la rata se manca, segna la rata **Fatturata** (numero, data, `fatturaId`), spunta i passaggi di fattura e, se lasciato
  spuntato, contratto inviato e firmato. L'incasso resta da confermare a parte.
- **Fatture dei fornitori** (02/12/2026): riquadro sempre visibile in Economia con "Carica fattura fornitore (PDF o XML)". Il PDF
  (es. Cubo Design / Binova) si legge con `fatturaDaPdf` (numero, data, fornitore, totale, IVA, scadenze "gg.mm.aaaa RB importo",
  "Riferimento"); l'XML con `fattureDaXmlFull` (scadenze con `MP_MODO`, MP12 = RiBa). Le scadenze delle fatture non legate a un ordine
  entrano in "Pagamenti da fare ai fornitori" (`scadenzeFattRic`, "Addebitata" = `pagatoFR`).
- **Service per rivenditore** (titolare 02/12/2026): merce comprata con il nostro sconto per un rivenditore (oggi **MO1950**, `rivService`)
  e **rifatturata solo al costo, a vista fattura**. Collegando la fattura del fornitore a "Service per rivenditore" nasce il riaddebito
  (`f.service`, `f.riaddebito`: Da fatturare → "Dati fattura" da copiare in Fattura SMART + numero/data → Fatturata → "Incassata" confermata a mano).
  Riquadro "Service per rivenditore · MO1950" (`serviceRivPanel`); avvisi all'amministratore: fattura da emettere, e rivenditore che non ha
  pagato a 5 giorni da una RiBa. Non entra nei costi o margini delle commesse.

### Costi di BTWN e conto economico (titolare 03/12/2026)
- Obiettivo: capire quanto costa BTWN rispetto a quanto guadagna (oggi il margine è solo quello delle commesse).
- Categorie (`CAT_COSTI`, `GRUPPO_COSTO`): **costi diretti** (merce per commesse, montaggio e trasporti, collaboratori sui lavori, service
  rivenditore) · **spese generali** (software e telefonia, auto e spostamenti, ufficio e consumi, affitto e utenze, consulenze, marketing,
  banca e assicurazioni, altre) · **personale** (collaboratori fissi = i 2 collaboratori a partita IVA; stipendi e contributi; compenso
  titolare: oggi il titolare non prende compenso).
- **Una categoria per fornitore** (`S.catForn`, chiave P.IVA o nome; "Categorie dei fornitori" `classForn` propone dal nome con `catSuggerita`),
  vale anche per le fatture future; una singola fattura si cambia dall'elenco (`f.cat`). `catCosto(f)`.
- **Costi fissi senza fattura** (`S.costiFissi`: descrizione, categoria, € al mese, dal/al) contano nei mesi già passati.
- **Riquadri di Economia** (titolare 04/12/2026): **Lavoro potenziale** (valore delle commesse attive/sospese/chiuse; Design Pack = tutti i pack
  se aderiscono tutti, convertiti IVA esclusa) · **Fatturato** · **Da fatturare** · **Incassato** · **Da incassare**, tutto + IVA, con
  potenziale = fatturato + da fatturare e fatturato = incassato + da incassare. Nella tabella "Per commessa" la colonna si chiama Potenziale.
  La tabella "Per commessa" scorre con barra propria e intestazione fissa e ha i filtri (`ui.ecoFil`): Tutte · Fatture da incassare ·
  Scadute · Da fatturare · Tutto incassato, con il totale del filtro.
  Accanto, menu **cantiere** (`ui.ecoCant`: un cantiere convenzionato/AQ via `cantiereDi`, es. solo THE GREEN ONE con la fee della proprietà,
  oppure "Senza cantiere") e ricerca per commessa o cliente (`ui.ecoQ`); si combinano con i filtri (titolare 04/12/2026).
- **Conto economico BTWN** in Economia (`contoEconomicoPanel`, solo amministratore): fatturato − costi diretti = margine lordo − spese
  generali − personale = risultato; mese per mese, per categoria, punto di pareggio (costi fissi medi ÷ % di margine lordo).
- **Margine per tipo di lavoro** (titolare 03/12/2026, arredi e servizi separati): ogni fattura emessa ha un tipo (`TIPI_RICAVO`: Arredi,
  Varianti, Home Book e progettazione, Accordi con i brand, Altri servizi) riconosciuto dalla descrizione (`tipoRicavo`), cambiabile
  dall'elenco Fatture emesse (`f.tipoRicavo`). Agli arredi vanno merce e montaggi; ai servizi i collaboratori sui lavori in proporzione.
  **Margine per commessa**: fatturato dalle rate fatturate della commessa (una fattura divisa tra più commesse, es. un voucher dello
  sviluppatore, conta per la sua parte), altrimenti dalle fatture collegate; costi = fatture dei fornitori collegate.
- **Clienti storici di un cantiere convenzionato** (titolare 03/12/2026): commesse "COGNOME · CANTIERE unità" collegate al cantiere, con il
  rivenditore partner (margine 50/50); chiuse (fase Finito, rate = fatture emesse incassate, costi = fatture del partner) oppure aperte
  (prima la cucina, poi il resto degli arredi).
- Le fatture dei fornitori di spese generali/personale non sono "da collegare". Le scadenze già passate quando la fattura è stata caricata
  (storico) si considerano pagate (`caricataIl`, `f.caricata`): non finiscono in "Da guardare".

### To-do ripetuti
- "+ To-do" → "Ripeti" ogni settimana (giorno) o ogni mese (1-28); modelli in `S.ricorrenti`, generati da
  `generaRicorrenti` all'apertura e nel promemoria del mattino (un to-do per occorrenza, `ricId`+`dataRic`).
  Gestione da "↻ Ripetuti" nella lista to-do. Di base (`S.ricDefault`): ogni **lunedì** all'amministratore
  "carica l'Excel delle fatture da Fattura SMART" e "carica il CSV della banca".

### File e cartelle
- Contratto del tronco: tipo documento **CONTRATTO INCARICO** (firmato: CONTRATTO INCARICO FIRMATO); comprende i servizi scelti.
- Nomi dei documenti (`prefissoDoc`, deciso il 25/11/2026): privato **`COGNOME_TIPO`** (mai la città o la via
  dell'anagrafica); cliente di un cantiere **`SIGLA CANTIERE_UNITÀ_COGNOME_TIPO`** (`c.siglaCantiere`, `c.unitaApt`,
  nella sezione "Cantiere di provenienza" della commessa). B2B: codice commessa_TIPO.
- **Formato cartelle BTWN** (lavori nuovi, deciso il 24/11/2026), in SharePoint › General › LAVORO:
  cartella `VIA E CIVICO_COGNOME CLIENTE` (cantieri: `CANTIERE/APT_COGNOME`), sottocartelle `SP_SOTTO`:
  00_INCARICO · 01_DOCUMENTI CASA · 02_BRIEF · 03_PROGETTO (per brand) · 04_OFFERTA · 05_PRESENTAZIONI ·
  06_VARIANTI (solo con varianti) · 07_RILIEVO · 08_ORDINI (per brand) · 09_MONTAGGIO · 10_AMMINISTRAZIONE · _ARCHIVIO.
- Ogni documento caricato in un passaggio del workflow viene copiato da solo nella sottocartella giusta
  (`cartellaPerTipo` / `CARTELLA_DOC`, `spCopiaDoc`), con il nome standard. I lavori vecchi non si toccano:
  `ALIAS_CARTELLE` riconosce BRIEF, DWG, OFFERTA, CONFERME ORDINE, POST RILIEVO… Dentro Claude il caricamento
  è limitato a 1 MB: i file più grandi si trascinano a mano nella cartella indicata.
- Nell'interfaccia si dice **OneDrive** (non SharePoint): riquadro "Cartella del lavoro (OneDrive)". I file già nella
  cartella si portano nei Documenti con "+ Documenti" (`spDocAgg`: collegamento, nessuna copia, spunta il passaggio del tipo).

## Pubblicare il gestionale in un nuovo account (es. Claude Team BTWN)

1. Nell'account vecchio, dalla versione **ufficiale**: "Esporta backup" (file JSON, resta al titolare: mai nel repo).
2. `python3 gestionale/tools/build_artifact.py <cartella>` → crea `ufficiale/index.html` e `prova/index.html`
   (pdf.js incorporato, immagini, nessun dato).
3. Pubblica `ufficiale/index.html` (+ `img/`) come artifact "BTWN · Bussola – ufficiale" e dichiara le capability:
   - `db` con regola `{path:"", read:"interact", write:"interact"}` (archivio condiviso del team);
   - connettori **Microsoft 365** (outlook_create_draft, outlook_send_mail, outlook_email_search,
     outlook_create_event, outlook_calendar_search, get_me, read_resource, sharepoint_folder_search,
     sharepoint_create_folder, sharepoint_upload_file) e **Fireflies** (fireflies_get_transcripts);
   - download di file.
   Poi la versione **prova** allo stesso modo, senza `db`.
4. Il titolare apre l'ufficiale, fa "Importa backup" e la condivide con l'organizzazione (lo fa lui dal menu
   di condivisione). Ognuno collega il proprio Microsoft 365 in Impostazioni → Connettori.
5. Ricaricare nel nuovo account le skill (profilo BTWN, prontuari Lema/Flou/Gervasoni).

## Architettura (riferimento rapido)

- Stato globale `S` in `localStorage` (`btwn-bussola-v1`); file in IndexedDB (`putFile`, mappa `FILES`).
  Versione ufficiale: dati nell'archivio condiviso `claude.use('db')` (`cloudAvvio`).
- Migrazioni dati in `load()`: devono essere idempotenti (girano a ogni apertura).
- Form: `openForm({title,intro,fields,values,okLabel,onSave})`; campo HTML libero = `{type:'html',html:...}`.
- Azioni: mappa `A{}` con `data-act`; i cambi con `data-change`. Nei dialog i click `data-act` sono
  ignorati: usa listener diretti.
- Workflow privato `WF_PRIVATO` (contatto, homebook, dwg, raccolta, progettazione, presentazione,
  esito, firma, impianti, rilievo, ordine, magazzino, consegna, verbale, ripristino, finito) +
  binario `WF_VAR_PRIV` (id `varianti`). B2B: `WF_B2B` (fasi `op_*`), servizi: `WF_SERVIZIO` (`sv_*`).
- Passaggi: `wfSteps`, `STEP_DOPO` (catena), `STEP_AZIONE` (pulsante), `STEP_PAG`, `STEP_DOC`,
  `autoPassi` (spunte automatiche da rate, documenti, ordini), `avanzaAuto`.
- Microsoft 365 (Outlook, calendario, Teams, SharePoint) e Fireflies via connettori di Claude (`m365(...)`).
- **Agenda + Outlook** (titolare 02/12/2026): l'Agenda mostra anche gli appuntamenti del calendario Outlook di chi è collegato
  (`caricaOutlook`, `outlook_calendar_search`, 60 giorni avanti o indietro), in grigio con l'etichetta "Outlook", solo lettura, non salvati
  nell'archivio; quelli già presenti nel gestionale (stesso giorno e titolo) non si ripetono. Interruttore "Mostra anche il mio calendario Outlook".

## Dove vive il gestionale (dal 24/11/2026)

- Il gestionale in uso è nell'account **Claude Team "Btwn"**: artifact "BTWN · Bussola – ufficiale" (archivio
  condiviso, Matteo e Alberto come Contributori) e "BTWN · Bussola – prova", pubblicati dalla sessione Team.
  Le modifiche si pubblicano **lì**. I vecchi artifact dell'account personale non si usano più.
- Importati nel Team: rubrica clienti (anche The Green One) e parametri/sconti dei brand. Le commesse si
  ricreano a mano. Cartella dei lavori collegata: SharePoint › General › LAVORO.
- Sessione "Programma delle fatture" (sul Mac del titolare, browser): ha esplorato Fattura SMART
  (vedi sezione Fatture). Struttura export Excel ridotto: intestazioni in riga 4, 20 colonne
  (Numero, Suffisso, Anno, Data, Tipo Documento, Soggetto, Codice Fiscale, Partita IVA, Imponibile, …,
  Totale, Ritenuta, Netto a pagare, Note piede, Stato, Stato esito).

## Da fare (prossimi passi)

- **Semplificazione** (titolare 11/12/2026: il gestionale è troppo frastagliato). Il workflow non può essere unico: BTWN fa lavori diversi con
  regole d'ingaggio diverse. Proposta: **modello di commessa** (Privato, Cliente di cantiere convenzionato, Acquirente AQ varianti, Proprietà AQ,
  B2B Design Pack, Servizi B2B, Fornitura semplice) → **accordo** (cantiere/accordo quadro, regole ereditate) → **commessa** (solo eccezioni); i
  modelli usano gli stessi blocchi di lavoro dentro 5 macro-fasi. Tappa 0 = mappa dei modelli (artifact "Mappa dei modelli di commessa"), da
  verificare con Matteo e Alberto prima di toccare il codice. Poi: scheda "Regole del gioco" + "Adesso" in cima alla commessa, cruscotto
  Oggi / Settimana / In attesa di altri, semafori soldi e documenti, modelli veri. Regola: ogni nuovo tipo di lavoro = nuovo modello fatto con
  i blocchi esistenti, mai passaggi aggiunti alle commesse degli altri.
  Verifica sulle 113 commesse (11/12/2026): le regole d'ingaggio iniziali sono 5 (servizi + chi fa il progetto, contratti, accordo sopra,
  fonte dei documenti, chi paga — quest'ultima comanda i soldi, non i passaggi); spiegano 90 percorsi su 113. Le altre differenze sono scelte prese
  durante il lavoro (esito del primo incontro AQ, difetti nel verbale, pianta di massima): restano dentro il loro blocco, non si chiedono all'inizio.
- **Fattura SMART**: richiesta API/integrazione inviata al commercialista il 24/11/2026 (da girare a
  Wolters Kluwer). In attesa di risposta: se c'è un accesso, collegamento automatico dopo lo sgancio.

- Gestione e configurazione della **nuova commessa B2B / cantiere**: Design Pack per appartamento fatto (26/11/2026);
  rate per acquirente fatte. Da capire con l'uso come gestire le revisioni della personalizzazione (rev. 2).
- File messi a mano su OneDrive → riconosciuti dal gestionale per spuntare i passaggi (da fare).
- Pagamenti "una riga per rata": far validare al titolare dopo qualche settimana d'uso.
- Varianti in cantiere (situazione C): prima versione fatta come cantiere con accordo quadro varianti (03/12/2026); to-do nel cruscotto per le unità da fare.
- Ricaricare nel Team le skill (profilo BTWN, prontuari Lema/Flou/Gervasoni) se non ancora fatto.
- Più avanti, sgancio da Claude
  (vedi `gestionale/SGANCIO-DA-CLAUDE.md`).
