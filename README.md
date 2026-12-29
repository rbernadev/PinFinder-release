<div align="center">

<img src="images/icon.png" width="110" height="110" alt="Icona PinFinder">

# PinFinder

App GPS offline per smartwatch **Amazfit** (Zepp OS 3.0+): salva fino a **8 posizioni** sull'orologio (auto parcheggiata con timer e sveglia, moto/bici, hotel, punti di interesse), condividile tramite **QR Code** e ritrovale con la **bussola**, senza telefono né connessione (<!-- version:start -->v1.4.0<!-- version:end -->).

</div>

---

<!-- install:start -->
<div align="center">

## Installazione tramite QR Code

**Scegli il QR del tuo orologio · v1.4.0**

<table>
<tr>
<td align="center" valign="top">
<strong>Amazfit Balance 3</strong><br><sub>Modello standard (480×480)</sub><br><br>
<img src="install/qr_balance3.png" width="260" alt="QR code PinFinder per Amazfit Balance 3"><br>
<a href="https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_balance3.zpk"><code>pinfinder_balance3.zpk</code></a>
</td>
<td align="center" valign="top">
<strong>Balance 2 · T-Rex 3</strong><br><sub>Anche Balance 3 Titanium e altri 480×480 recenti</sub><br><br>
<img src="install/qr_480_zps.png" width="260" alt="QR code PinFinder per Balance 2 · T-Rex 3"><br>
<a href="https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_480_zps.zpk"><code>pinfinder_480_zps.zpk</code></a>
</td>
</tr>
</table>

</div>

1. Apri l'app **Zepp** sul telefono, vai in **Profilo → Impostazioni → Informazioni** e tocca **7 volte** il logo Zepp per attivare la *Modalità sviluppatore*.
2. Torna su **Profilo → il tuo orologio → Modalità sviluppatore → Scansiona**.
3. Inquadra il QR del tuo modello (aperto su PC, tablet o un altro schermo) e conferma l'installazione.

Hai un altro modello Amazfit con Zepp OS 3.0 o superiore? Apri la sezione corrispondente qui sotto:

<details>
<summary><strong>Amazfit Balance (1ª generazione) e T-Rex Ultra</strong> (480×480)</summary>

<div align="center">

<img src="install/qr_balance1.png" width="240" alt="QR code PinFinder per Amazfit Balance 1ª generazione e T-Rex Ultra">

[Scarica `pinfinder_balance1.zpk`](https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_balance1.zpk)

</div>

</details>

<details>
<summary><strong>Altri orologi rotondi 466×466 e 416×416</strong> (Active 2/3, GTR 4, Cheetah, Falcon, T-Rex 3 Pro 44 mm)</summary>

<div align="center">

<table>
<tr>
<td align="center" valign="top">
<strong>Active 2 (Round) · Active 3 · T-Rex 3 Pro 44 mm</strong><br><sub>Rotondi 466×466 recenti</sub><br><br>
<img src="install/qr_466_zps.png" width="210" alt="QR code PinFinder per Active 2 (Round) · Active 3 · T-Rex 3 Pro 44 mm"><br>
<a href="https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_466_zps.zpk"><code>pinfinder_466_zps.zpk</code></a>
</td>
<td align="center" valign="top">
<strong>GTR 4 · Cheetah / Pro · Falcon</strong><br><sub>Rotondi 466×466</sub><br><br>
<img src="install/qr_466_nxp.png" width="210" alt="QR code PinFinder per GTR 4 · Cheetah / Pro · Falcon"><br>
<a href="https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_466_nxp.zpk"><code>pinfinder_466_nxp.zpk</code></a>
</td>
<td align="center" valign="top">
<strong>Rotondi 416×416</strong><br><sub>Modelli compatti Zepp OS 3.0+</sub><br><br>
<img src="install/qr_416_nxp.png" width="210" alt="QR code PinFinder per Rotondi 416×416"><br>
<a href="https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_416_nxp.zpk"><code>pinfinder_416_nxp.zpk</code></a>
</td>
</tr>
</table>

</div>

</details>

<details>
<summary><strong>Orologi quadrati 390×450</strong> (Bip 6, Active 2 Square, GTS 4)</summary>

<div align="center">

<table>
<tr>
<td align="center" valign="top">
<strong>Amazfit Bip 6 · Active 2 (Square)</strong><br><sub>Quadrati 390×450 recenti</sub><br><br>
<img src="install/qr_square_zps.png" width="230" alt="QR code PinFinder per Amazfit Bip 6 · Active 2 (Square)"><br>
<a href="https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_square_zps.zpk"><code>pinfinder_square_zps.zpk</code></a>
</td>
<td align="center" valign="top">
<strong>Amazfit GTS 4</strong><br><sub>Quadrati 390×450</sub><br><br>
<img src="install/qr_square_nxp.png" width="230" alt="QR code PinFinder per Amazfit GTS 4"><br>
<a href="https://raw.githubusercontent.com/rbernadev/PinFinder-release/main/install/pinfinder_square_nxp.zpk"><code>pinfinder_square_nxp.zpk</code></a>
</td>
</tr>
</table>

</div>

</details>
<!-- install:end -->

---

## Le schermate dell'app

### 1. Schermata principale (Home)

<div align="center">
  <img src="images/round/01_home.png" width="240" alt="Schermata Home di PinFinder">
</div>

Appena apri l'app trovi il pulsante **SALVA POSIZIONE** e l'elenco dei tuoi punti salvati (fino a 8).
Ogni scheda ha icona e bordo del colore della categoria (**Auto**, **Moto/Bici**, **Hotel**, **Punto**) e indica quanto tempo fa hai salvato il punto.

- Se hai attivato il **timer parcheggio** su un pin *Auto*, sotto al nome compare il conto alla rovescia (es. `Restano 45m`, che cambia colore quando mancano pochi minuti o passa a `Scaduto +...` a tempo terminato).
- Tocca un pin per avviare subito la bussola verso quel punto.
- Scorrendo in fondo alla lista trovi il pulsante **Opzioni**.

---

### 2. Salvare una posizione e impostare il timer parcheggio

<div align="center">
  <img src="images/round/02_save.png" width="240" alt="Schermata di salvataggio pin GPS">
</div>

1. **Scegli la categoria** tra *Auto*, *Moto/Bici*, *Hotel* e *Punto*.
2. **Scegli il nome:** puoi lasciare uno dei nomi rapidi (es. *Auto*, *Parcheggio*, *Garage*, *Piano -1*) oppure toccare la riga del nome per scrivere quello che vuoi direttamente sull'orologio.
3. **Controlla il segnale GPS:** appena aggancia i satelliti l'app raccoglie più letture da fermo (`GPS OK · 1/3` → `GPS STABILE` oppure `GPS OK (±Xm)`) e calcola la media delle coordinate per ridurre l'imprecisione iniziale. Se il segnale oscilla troppo compare `INSTABILE (±Xm)`: conviene aspettare qualche secondo all'aperto prima di salvare.
4. **Timer parcheggio (solo per Auto):** tocca `Parcheggio: Off` per scegliere la durata della sosta tra 9 tagli rapidi (`Off`, `15m`, `30m`, `45m`, `1h`, `1h30`, `2h`, `3h`, `4h`).
5. **Sovrascrivi o aggiungi:** se esiste già un pin nella stessa categoria, puoi decidere se sostituirlo oppure salvarlo come nuovo punto, poi premi **SALVA QUI**.

---

### 3. Bussola e schermata di arrivo

<div align="center">
  <img src="images/round/03_compass.png" width="230" alt="Bussola di navigazione PinFinder">
  &nbsp;&nbsp;
  <img src="images/round/04_arrived.png" width="230" alt="Schermata di arrivo a destinazione">
</div>

Quando apri un pin si avviano GPS e bussola su sfondo nero AMOLED:

- **Ghiera e freccia:** la freccia al centro e il pallino colorato sulla ghiera ti indicano dove voltarti (`DRITTO`, `DESTRA`, `SINISTRA`, `DIETRO`). Il cerchio rosso **`N`** segna il nord geografico.
- **Distanza e tempo stimato:** al centro vedi la distanza in metri/chilometri (o piedi/miglia). Quando punti verso la destinazione compare anche una stima dei minuti residui, che si adatta alla tua velocità reale (camminata tranquilla, passo veloce o bici; da fermo usa il passo medio a piedi).
- **Guida aptica:** se lasci attiva la *Guida aptica bussola* nelle opzioni, l'orologio fa una breve vibrazione appena ti allinei dritto verso la meta, così puoi orientarti camminando senza fissare continuamente lo schermo.
- **Orologi senza magnetometro:** sui modelli privi di bussola magnetica (o se il sensore non risponde) PinFinder passa automaticamente in **`MODO GPS`**: basta fare qualche passo e la freccia si orienta usando la direzione del tuo movimento. Se invece su un orologio con bussola compare *Ruota il polso a 8*, fai un paio di giri a 8 col polso per ricalibrarla.
- **Arrivo:** entro 10 metri dal punto salvato lo schermo diventa verde (**`SEI ARRIVATO!`**) con una vibrazione di conferma.
- **I 3 pulsanti in basso:** cestino per eliminare il pin, **pausa/riprendi** per sospendere momentaneamente GPS e bussola e risparmiare batteria senza uscire, e **`i`** per aprire il dettaglio del pin.

---

### 4. Dettaglio del pin e QR Code offline per Google Maps

<div align="center">
  <img src="images/round/05_qr.png" width="240" alt="Schermata QR Code offline per Google Maps">
</div>

Toccando **`i`** dalla bussola entri nel dettaglio del punto, dove puoi:
- rinominare il pin o cambiargli categoria;
- impostare, modificare o spegnere con un tocco (`[X]`) il timer parcheggio (sui pin *Auto*);
- toccare **Mostra QR** per generare direttamente sull'orologio il QR Code delle coordinate.

Inquadrando lo schermo dell'orologio con la fotocamera di qualsiasi iPhone o Android (il tuo o quello di un amico) si apre subito il punto esatto su **Google Maps**. Il QR viene creato sul momento in locale: non serve alcuna connessione tra orologio e telefono.

---

### 5. Sveglia parcheggio anche ad app chiusa

<div align="center">
  <img src="images/round/06_park_alert.png" width="240" alt="Schermata sveglia parcheggio in scadenza">
</div>

Quando imposti un timer su un pin *Auto* (e lasci attiva *Sveglia parcheggio* nelle opzioni), PinFinder programma due avvisi di sistema sull'orologio:
- il primo a **5 minuti dalla scadenza** (`SOSTA IN SCADENZA`);
- il secondo alla **scadenza esatta** (`SOSTA SCADUTA!`).

Dopo aver salvato puoi chiudere l'app e tornare al tuo quadrante: durante l'attesa PinFinder non resta attivo in background e non consuma batteria. All'orario previsto l'orologio si risveglia vibrando e ti lascia aprire subito la **Bussola** verso l'auto oppure chiudere/spegnere il timer.

---

### 6. Layout dedicato anche per orologi quadrati

Su modelli come **Amazfit Bip 6**, **Active 2 (Square)** e **GTS 4** l'interfaccia usa un layout proporzionato allo schermo rettangolare `390×450` con ghiera bussola su misura:

<div align="center">
  <img src="images/square/01_home.png" width="165" alt="Home PinFinder su schermo quadrato">
  <img src="images/square/03_compass.png" width="165" alt="Bussola PinFinder su schermo quadrato">
  <img src="images/square/05_qr.png" width="165" alt="QR Code PinFinder su schermo quadrato">
  <img src="images/square/06_park_alert.png" width="165" alt="Sveglia parcheggio su schermo quadrato">
</div>

---

## Corona digitale e tasti fisici

Se indossi i guanti o hai le mani bagnate puoi usare gran parte dell'app senza toccare lo schermo:

- **Corona digitale** *(Balance 3, Balance 2, GTR 4, GTS 4, Cheetah Pro)*:
  - in **Salva**: ruota per cambiare categoria;
  - in **Bussola**, **QR** e **Sveglia**: una leggera rotazione rinnova il tempo di accensione dello schermo;
  - nelle liste (**Home**, **Dettaglio**, **Opzioni**): scorre la pagina.
- **Tasto inferiore / tasto azione:**
  - dalla **Home** apre *Salva posizione*;
  - in **Salva** memorizza il pin appena il GPS è pronto;
  - in **Bussola** mette in pausa o riprende i sensori;
  - in **Dettaglio** e nella **Sveglia parcheggio** apre subito la bussola;
  - nella schermata **QR** torna indietro.
  - Il tasto superiore (Home) e la pressione prolungata restano sempre gestiti dal sistema dell'orologio.
- **Sportwatch a 4 tasti** *(T-Rex 3, Falcon)*: i tasti Su/Giù cambiano categoria in *Salva* e scorrono le liste, il tasto centrale esegue l'azione principale e Indietro torna alla schermata precedente.

---

## Opzioni e lingue

Dalla schermata **Opzioni** puoi regolare l'app come preferisci:

- **Lingua:** segue in automatico la lingua dell'orologio oppure puoi cambiarla manualmente tra **Italiano**, **Inglese**, **Francese**, **Spagnolo**, **Tedesco**, **Cinese semplificato** e **Cinese tradizionale**.
- **Unità misura:** metriche (`m / km`) o imperiali (`ft / mi`).
- **Dopo salvataggio:** torna alla Home oppure apre subito la Bussola.
- **Vibrazioni:** attiva o disattiva tutti i feedback di vibrazione.
- **Guida aptica bussola:** attiva o disattiva il segnale sul polso quando sei allineato alla meta.
- **Sveglia parcheggio:** attiva o disattiva il risveglio dell'orologio a fine sosta.
- **Schermo bussola:** durata di accensione automatica dello schermo (`30`, `45` o `60` secondi).
- **Svuota tutti:** elimina in un solo passaggio tutti i pin salvati (compare solo quando c'è almeno un pin in memoria).

---

## Privacy e funzionamento offline

PinFinder gira interamente sull'orologio: non richiede un'app companion sul telefono, non usa internet, non crea account e non raccoglie alcun dato.

Richiede solo i permessi indispensabili al funzionamento:
- **GPS:** attivato solo mentre sei nelle schermate *Salva* o *Bussola*.
- **Archivio locale:** per salvare i tuoi pin e le tue preferenze dentro l'orologio.
- **Info dispositivo:** per adattare grafica e tasti fisici al tuo modello.
- **Sveglie locali:** usate solo se imposti un timer parcheggio con la sveglia attiva.

---

## Domande frequenti

**In garage sotterraneo o dentro un edificio il GPS non aggancia: è normale?**
Sì, il segnale GPS non attraversa cemento e solai. In questi casi conviene salvare la posizione all'uscita pedonale o sulla rampa all'aperto, scrivendo nel nome il piano o la zona (per esempio `Piano -2` o `Settore B`).

**Perché in bussola vedo `MODO GPS` invece della bussola normale?**
Il tuo modello non dispone di magnetometro oppure il sensore magnetico non ha risposto. È normale: fai qualche passo in avanti e l'app calcolerà la direzione corretta dal movimento GPS.

**La sveglia parcheggio consuma batteria mentre l'app è chiusa?**
No. L'app non resta aperta in background: imposta una normale sveglia di sistema sull'orologio e si riapre solo al momento dell'avviso.

**L'app Zepp mostra un errore quando scansiono il QR di installazione:**
Ogni famiglia di smartwatch Amazfit richiede il proprio file `.zpk`. Controlla che il QR scansionato corrisponda al tuo modello (aprendo una delle sezioni sotto i due QR principali in alto) e assicurati di avere almeno Zepp OS 3.0.

**Attivare la Modalità sviluppatore nell'app Zepp comporta rischi?**
No, è la funzione prevista da Zepp per installare mini app via QR fuori dallo store. Dopo l'installazione PinFinder compare nel menu app dell'orologio come qualsiasi altra app.

---

## Novità e storico versioni

### Ultime novità (v1.4.0)
- Timer parcheggio per pin *Auto* con 9 durate rapide e sveglia ad app chiusa a `-5 min` e a scadenza.
- QR Code offline direttamente sull'orologio per aprire il pin su Google Maps dal telefono.
- Guida aptica in bussola, stima dei minuti residui sulla velocità reale e controllo completo con corona digitale e tasti fisici.
- Indicatore di stabilità GPS con media automatica delle coordinate da fermo.

Leggi lo storico completo in **[CHANGELOG.md](CHANGELOG.md)** oppure scarica i singoli pacchetti dalle **[Release](https://github.com/rbernadev/PinFinder-release/releases)**.
