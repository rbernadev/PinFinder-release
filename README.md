<div align="center">

<img src="images/icon.png" width="110" height="110" alt="Icona PinFinder">

# PinFinder

App GPS offline per smartwatch **Amazfit** (Zepp OS 3.0+): salva fino a **8 posizioni** sull'orologio (auto parcheggiata con timer e sveglia, moto/bici, hotel, punti di interesse), guardale tutte sul **Radar 2D**, condividile tramite **QR Code** e ritrovale con la **bussola**, senza telefono né connessione (<!-- version:start -->v1.5.0<!-- version:end -->).

</div>

---

## Installazione (Zepp App Store)

PinFinder si installa direttamente dal canale ufficiale **Zepp App Store**:

1. Apri l'app **Zepp** sul telefono e vai in **Profilo → il tuo smartwatch Amazfit**.
2. Tocca **App Store** e cerca **PinFinder**.
3. Tocca **Installa** per trasferire l'app sull'orologio.

### Orologi compatibili (Zepp OS 3.0+)
- **Rotondi `480×480`:** Amazfit Balance 3, Balance 2, Balance, T-Rex 3, T-Rex Ultra, Balance Ultra.
- **Rotondi `466×466` e `416×416`:** Amazfit Active 2 (Round), Active 3, T-Rex 3 Pro (44 mm), GTR 4, Cheetah / Cheetah Pro, Falcon.
- **Quadrati `390×450`:** Amazfit Bip 6, Active 2 (Square), GTS 4.
- **Senza magnetometro o barometro:** supportati con passaggio automatico alla direzione GPS e omissione silenziosa della quota altimetrica.
- *Non compatibile con modelli Zepp OS 1.0/2.0, Band o RTOS legacy.*

---

## Le schermate dell'app

### 1. Schermata principale (Home), Preferiti e Ordina per distanza

<div align="center">
  <img src="images/round/01_home.png" width="240" alt="Schermata Home di PinFinder">
</div>

Appena apri l'app trovi il pulsante **SALVA POSIZIONE**, la barra rapida **RADAR** / **Recenti – Vicini** e l'elenco dei tuoi punti salvati (fino a 8).
Ogni scheda ha icona e bordo del colore della categoria (**Auto**, **Moto/Bici**, **Hotel**, **Punto**) e indica quanto tempo fa hai salvato il punto.

- **Pin fissati in cima:** i punti contrassegnati con la stellina dorata restano sempre in testa alla lista.
- **Ordina per distanza (`Vicini`):** con 2 o più pin puoi toccare *Recenti* per passare a *Vicini* — il GPS si accende on-demand, calcola distanza e direzione di ogni pin e si spegne automaticamente appena agganciato.
- **Timer parcheggio live:** su un pin *Auto* con timer attivo, sotto al nome compare il conto alla rovescia (es. `Restano 45m`, che cambia colore quando mancano pochi minuti o passa a `Scaduto +...` a tempo terminato).
- Tocca un pin per avviare subito la bussola verso quel punto, oppure scorri in fondo alla lista per aprire **Opzioni**.

---

### 2. Salvare una posizione, preset rapidi e timer parcheggio

<div align="center">
  <img src="images/round/02_save.png" width="240" alt="Schermata di salvataggio pin GPS">
</div>

1. **Scegli la categoria** tra *Auto*, *Moto/Bici*, *Hotel* e *Punto* (anche ruotando la corona digitale).
2. **Scegli il nome in 1 tap o da tastiera:** tocca la parte sinistra della barra del nome per scorrere subito i **preset rapidi** della categoria (es. *Auto*, *Parcheggio*, *Garage*, *Piano -1*, *Piano -2*) e i tuoi **ultimi 3 nomi personalizzati**; tocca la **matita** a destra per aprire la tastiera completa sull'orologio.
3. **Controlla il segnale GPS e la quota:** appena aggancia i satelliti l'app raccoglie più letture da fermo (`GPS OK · 1/3` → `GPS STABILE` oppure `GPS OK (±Xm)`) e media le coordinate (salvando anche la quota barometrica sui modelli dotati di barometro). Se sei al chiuso senza segnale, dopo 15 secondi appare un promemoria per spostarti all'aperto.
4. **Timer parcheggio (solo per Auto):** tocca `Parcheggio: Off` per scegliere la durata della sosta tra 9 tagli rapidi (`Off`, `15m`, `30m`, `45m`, `1h`, `1h30`, `2h`, `3h`, `4h`).
5. **Sovrascrivi o aggiungi:** se esiste già un pin nella stessa categoria, puoi decidere se sostituirlo oppure salvarlo come nuovo punto, poi premi **SALVA QUI**.

---

### 3. Bussola tattica, dislivello barometrico e Radar Multi-Pin 2D

<div align="center">
  <img src="images/round/03_compass.png" width="230" alt="Bussola di navigazione PinFinder">
  &nbsp;&nbsp;
  <img src="images/round/04_radar.png" width="230" alt="Radar Multi-Pin 2D offline di PinFinder">
</div>

**Bussola tattica (`03_compass`):**
- **Ghiera e freccia:** la freccia al centro e il pallino colorato sulla ghiera ti indicano dove voltarti (`DRITTO`, `DESTRA`, `SINISTRA`, `DIETRO`). Il cerchio rosso **`N`** segna il nord geografico.
- **Distanza, ETA dinamico e dislivello:** al centro vedi la distanza; quando punti verso la meta compare la stima dei minuti residui calcolata sulla tua velocità reale e, sugli orologi con barometro, il **dislivello in diretta** (`Alt +24m` / `Alt -12m`).
- **Guida aptica e arrivo:** breve vibrazione appena ti allinei dritto verso la meta (disattivabile in *Opzioni*) e schermata verde di arrivo entro 10 metri.
- **Orologi senza magnetometro:** passaggio automatico in **`MODO GPS`** camminando.

**Radar Multi-Pin 2D offline (`04_radar`):**
- Dalla Home tocca **RADAR** per vedere **tutti i pin salvati contemporaneamente attorno a te** nei colori delle categorie (con vista relativa sul baricentro già attiva anche prima del fix GPS).
- Ruota la **corona digitale** o tocca la pillola scala (`AUTO 250m`) per fare zoom da `100m` a `5km`.
- Tocca un puntino sul radar o il tasto `PIN i/n` per selezionare una meta e premi **BUSSOLA** per avviare subito la guida.

---

### 4. Dettaglio del pin, Preferito e QR Code offline multi-formato

<div align="center">
  <img src="images/round/05_qr.png" width="240" alt="Schermata QR Code offline multi-formato">
</div>

Toccando **`i`** dalla bussola entri nel dettaglio del punto, dove puoi:
- rinominare il pin, leggerne coordinate e **quota altimetrica** o cambiargli categoria;
- toccare **Fissa in cima** per tenerlo sempre in testa nella Home (e nella Scheda Rapida);
- impostare, modificare o spegnere con un tocco (`[X]`) il timer parcheggio (sui pin *Auto*);
- toccare **Mostra QR** per generare direttamente sull'orologio il QR Code delle coordinate.

Sotto al QR Code puoi toccare la pillola formato (o ruotare la **corona digitale**) per passare all'istante tra **Google Maps**, **Apple Maps** e **Geo URI (Offline)** (ideale per OsmAnd e Organic Maps). Il QR viene generato in locale senza alcuna connessione tra orologio e telefono.

---

### 5. Sveglia parcheggio ad app chiusa con prolungamento `+30m`

<div align="center">
  <img src="images/round/06_park_alert.png" width="240" alt="Schermata sveglia parcheggio in scadenza">
</div>

Quando imposti un timer su un pin *Auto* (con *Sveglia parcheggio* attiva in *Opzioni*), PinFinder programma due avvisi di sistema sull'orologio:
- il primo a **5 minuti dalla scadenza** (`SOSTA IN SCADENZA`);
- il secondo alla **scadenza esatta** (`SOSTA SCADUTA!`).

Durante l'attesa PinFinder non resta attivo in background e non consuma batteria. All'orario previsto l'orologio si risveglia vibrando e ti lascia:
- aprire subito la **Bussola** verso l'auto;
- toccare **`+30m`** per prolungare immediatamente la sosta di 30 minuti e riprogrammare gli avvisi;
- chiudere o spegnere il timer.

---

### 6. Scheda Rapida dal quadrante (Shortcut Card) e layout quadrati

Puoi aggiungere la **Scheda Rapida PinFinder** tra le schede scorrevoli del quadrante (Smart Stack / Negative Screen): senza accendere alcun sensore, mostra subito il countdown del parcheggio attivo (o il pin preferito/più recente) e i pulsanti 1-tap **`+ SALVA`** e **`RADAR`**.

Su modelli quadrati/rettangolari come **Amazfit Bip 6**, **Active 2 (Square)** e **GTS 4** l'interfaccia usa un layout proporzionato a `390×450`:

<div align="center">
  <img src="images/square/01_home.png" width="165" alt="Home PinFinder su schermo quadrato">
  <img src="images/square/04_radar.png" width="165" alt="Radar PinFinder su schermo quadrato">
  <img src="images/square/05_qr.png" width="165" alt="QR Code PinFinder su schermo quadrato">
  <img src="images/square/06_park_alert.png" width="165" alt="Sveglia parcheggio su schermo quadrato">
</div>

---

## Corona digitale e tasti fisici

Se indossi i guanti o hai le mani bagnate puoi usare gran parte dell'app senza toccare lo schermo:

- **Corona digitale** *(Balance 3, Balance 2, GTR 4, GTS 4, Cheetah Pro)*:
  - in **Salva**: ruota per cambiare categoria;
  - in **Radar**: ruota per regolare lo zoom della mappa;
  - in **QR**: ruota per cambiare formato mappa (Google / Apple / Geo URI);
  - in **Bussola** e **Sveglia**: una leggera rotazione rinnova il tempo di accensione dello schermo;
  - nelle liste (**Home**, **Dettaglio**, **Opzioni**): scorre la pagina.
- **Tasto inferiore / tasto azione:**
  - dalla **Home** apre *Salva posizione*;
  - in **Salva** memorizza il pin appena il GPS è pronto;
  - in **Bussola** mette in pausa o riprende i sensori;
  - in **Radar**, **Dettaglio** e **Sveglia parcheggio** apre subito la bussola;
  - nella schermata **QR** torna indietro.
  - Il tasto superiore (Home) e la pressione prolungata restano sempre gestiti dal sistema dell'orologio.
- **Sportwatch a 4 tasti** *(T-Rex 3, Falcon)*: i tasti Su/Giù cambiano categoria in *Salva*, pin in *Radar*, formato in *QR* e scorrono le liste; il tasto centrale esegue l'azione principale e Indietro torna alla schermata precedente.

---

## Opzioni e lingue

Dalla schermata **Opzioni** puoi regolare l'app come preferisci:

- **Lingua:** segue in automatico la lingua dell'orologio oppure puoi cambiarla manualmente tra **Italiano**, **Inglese**, **Francese**, **Spagnolo**, **Tedesco**, **Cinese semplificato** e **Cinese tradizionale**.
- **Unità misura:** metriche (`m / km`) o imperiali (`ft / mi`).
- **Dopo salvataggio:** torna alla Home oppure apre subito la Bussola.
- **Formato mappa QR:** `Google Maps`, `Apple Maps` o `Geo URI (Offline)`.
- **Vibrazioni:** attiva o disattiva tutti i feedback di vibrazione.
- **Guida aptica bussola:** attiva o disattiva il segnale sul polso quando sei allineato alla meta.
- **Sveglia parcheggio:** attiva o disattiva il risveglio dell'orologio a fine sosta.
- **Schermo bussola:** durata di accensione automatica dello schermo (`30`, `45` o `60` secondi).
- **Svuota tutti:** elimina in un solo passaggio tutti i pin salvati (compare solo quando c'è almeno un pin in memoria).

---

## Privacy e funzionamento offline

PinFinder gira interamente sull'orologio: non richiede un'app companion sul telefono, non usa internet, non crea account e non raccoglie alcun dato.

Richiede solo i permessi indispensabili al funzionamento:
- **GPS:** attivato solo on-demand in *Salva*, *Bussola*, *Radar* e ordinamento *Vicini* (con auto-spegnimento).
- **Barometro:** letto on-demand solo sugli orologi provvisti del sensore per salvare la quota e calcolare il dislivello.
- **Archivio locale:** per salvare pin, preferiti, nomi recenti e preferenze dentro l'orologio (letto anche dalla Scheda Rapida senza sensori).
- **Info dispositivo:** per adattare grafica e tasti fisici al tuo modello.
- **Sveglie locali:** usate solo se imposti un timer parcheggio con la sveglia attiva.

---

## Domande frequenti

**In garage sotterraneo o dentro un edificio il GPS non aggancia: è normale?**
Sì, il segnale GPS non attraversa cemento e solai (dopo 15 secondi l'app ti ricorda di spostarti all'aperto). In questi casi conviene salvare la posizione all'uscita pedonale o sulla rampa all'aperto, scegliendo `Piano -1` o `Piano -2` nei preset rapidi del nome.

**Perché in bussola vedo `MODO GPS` invece della bussola normale?**
Il tuo modello non dispone di magnetometro oppure il sensore magnetico non ha risposto. È normale: fai qualche passo in avanti e l'app calcolerà la direzione corretta dal movimento GPS.

**La sveglia parcheggio o la Scheda Rapida consumano batteria?**
No. L'app non resta aperta in background: la sveglia usa il normale timer di sistema e la Scheda Rapida legge solo l'archivio locale senza accendere alcun sensore.

**Serve internet o il Bluetooth collegato per mostrare il QR Code del pin?**
No, l'orologio genera il QR Code da solo in locale (in formato Google Maps, Apple Maps o Geo URI offline). Solo il telefono con cui inquadri il QR apre poi la mappa scelta.

---

## Novità e storico versioni

### Ultime novità (v1.5.0)
- **Radar Tattico Multi-Pin 2D offline** con zoom tramite corona digitale e apertura Bussola in 1 tap.
- **Scheda Rapida dal quadrante (Shortcut Card)** a zero sensori con countdown parcheggio e tasti `+ SALVA` / `RADAR`.
- **Altimetro e dislivello barometrico** in diretta in Bussola (`Alt +Xm / -Xm`) e quota salvata in Dettaglio.
- **Prolungamento rapido `+30m`** dalla sveglia parcheggio, **preset nome in 1 tap** + ultimi nomi recenti, **QR Code multi-formato** (Google / Apple / Geo URI), **pin fissati in cima** e ordinamento per distanza.

Leggi lo storico completo in **[CHANGELOG.md](CHANGELOG.md)**.
