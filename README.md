[README.md](https://github.com/user-attachments/files/36921143/README.md)
# Cartonatrice

Due piccole web app per uso interno, pubblicate con GitHub Pages e collegate a un database Firebase (Firestore).

| App | Link | Cartella |
|---|---|---|
| **Cambio formato**: manuale dei formati della macchina | https://emanuele960.github.io/Cartonatrice/ | radice del repository |
| **Inventario pubblicazioni**: quantità, soglie minime, importazione da PDF | https://emanuele960.github.io/Cartonatrice/inventario/ | `inventario/` |

Entrambe si aprono dal browser, non richiedono account e si possono installare sul telefono come app.

## Struttura del repository

```
Cartonatrice/
├── index.html                 ← app Cambio formato
├── manifest.webmanifest
├── sw.js
├── icon-192.png
├── icon-512.png
├── apple-touch-icon.png
├── README.md
└── inventario/
    ├── index.html             ← app Inventario
    ├── manifest.webmanifest
    ├── sw.js
    ├── icon-192.png
    ├── icon-512.png
    └── apple-touch-icon.png
```

Ogni app è formata da sei file che devono stare **nella stessa cartella**:

- `index.html`: la pagina con tutto il codice dell'app.
- `manifest.webmanifest`: nome e icona, per installarla sul telefono.
- `sw.js`: service worker. Prende sempre la versione più recente dalla rete e usa la copia salvata solo se manca la connessione.
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: icone.

## Cosa fanno

### Cambio formato
- Elenco dei formati, con ricerca per prodotto, misura o numero.
- Scheda di ogni formato con tutte le quote di regolazione.
- Aggiungere, modificare, duplicare ed eliminare un formato.
- Il tasto indietro del telefono torna alla schermata precedente.

### Inventario pubblicazioni
- Pubblicazioni raggruppate per tipo (Bibbie, Libri, Opuscoli, Volantini, Moduli e varie, Riviste per il pubblico). Ogni tipo ha anche la voce **Altri**.
- Per ogni voce: quantità attuale, quantità **prima** dell'ultimo aggiornamento, soglia minima e data dell'ultima modifica.
- Una voce sotto la soglia minima è evidenziata in rosso, con un avviso in alto.
- **Ultimi 7 giorni** e **Ultime 48 ore**: mostrano solo le voci modificate in quel periodo.
- **Ordine** in ogni sezione: A–Z, per codice, oppure manuale con le frecce (in cima, su, giù, in fondo). L'ordine è condiviso tra tutti i dispositivi.
- **Importa PDF**: legge il PDF dell'inventario (codice, titolo, quantità, tipo), mostra un'anteprima, poi aggiorna le quantità e aggiunge le voci nuove. Le voci che non sono nel PDF si possono mettere a 0, eliminare o lasciare come sono.

## Dati: dove sono salvati

Tutto sta in un solo progetto Firebase, nel database **Firestore**:

| Raccolta | Contenuto |
|---|---|
| `formati` | i formati dell'app Cambio formato |
| `items` | le pubblicazioni dell'Inventario |
| `settings` | impostazioni condivise (l'ordine delle sezioni dell'Inventario) |

## Configurazione di Firebase (una volta sola)

1. Su https://console.firebase.google.com crea un progetto.
2. In **Build → Firestore Database** scegli **Crea database**, con una posizione europea.
3. Nella scheda **Regole** incolla le regole qui sotto e tocca **Pubblica**.
4. Nella **Panoramica del progetto** aggiungi un'**app Web** (icona `</>`), lasciando disattivato Hosting, e copia la `firebaseConfig`.
5. Incolla la `firebaseConfig` in **entrambi** gli `index.html`, al posto del blocco già presente. Deve esserci **un solo** blocco `const firebaseConfig = { ... };`.

Regole usate (accesso libero a chiunque abbia il link):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

## Pubblicazione con GitHub Pages

1. Il repository deve essere **pubblico**.
2. In **Settings → Pages** scegli **Deploy from a branch**, ramo `main`, cartella `/ (root)`, poi **Save**.
3. Dopo uno o due minuti il sito è online agli indirizzi indicati sopra.

## Come aggiornare un'app

1. Apri la cartella dell'app su GitHub.
2. **Add file → Upload files**, seleziona i file nuovi o modificati. Quelli con lo stesso nome vengono sostituiti.
3. **Commit changes**, poi ricarica la pagina dopo uno o due minuti.

## Installare l'app sul telefono

- **Android (Chrome):** apri il link, poi ⋮ → **Installa app**. Nell'Inventario compare anche il pulsante **Installa app sul telefono**.
- **iPhone e iPad (Safari):** **Condividi → Aggiungi alla schermata Home**.
- Se esiste già un collegamento creato in precedenza, eliminalo prima, altrimenti resta un semplice segnalibro.

Serve sempre la connessione a internet, perché i dati stanno in Firebase.

## Costi e limiti

- **GitHub Pages**: gratuito per repository pubblici. Limiti: sito fino a 1 GB e circa 100 GB di traffico al mese. Le due app pesano pochi KB.
- **Firebase, piano gratuito (Spark)**: circa 50.000 letture e 20.000 scritture al giorno su Firestore, condivise da tutte le app dello stesso progetto.
- **Piano Blaze**: ha una carta collegata e il servizio non si ferma al superamento delle quote, quindi può addebitare. Se lo usi, imposta un **budget di avviso** (Google Cloud → Fatturazione → Budget e avvisi). Non serve per queste due app.
- Firebase Storage richiede Blaze. Queste app non lo usano.

Limiti e prezzi possono cambiare: controlla le pagine ufficiali di GitHub e Firebase.

## Sicurezza

- La chiave `apiKey` nella `firebaseConfig` è pensata per stare nel codice di una pagina web e non è una password. GitHub può segnalarla come "segreto trapelato": non va revocata, altrimenti le app smettono di funzionare.
- Con le regole `if true` **chiunque conosca il link o il progetto può leggere, modificare e cancellare i dati**. Va bene solo per un uso con persone fidate: condividi il link solo con loro.
- Per limitare i rischi, in Google Cloud → API e servizi → Credenziali puoi restringere la chiave ai soli referrer `emanuele960.github.io/*`.

## Problemi frequenti

| Sintomo | Causa probabile e rimedio |
|---|---|
| Si vede solo il titolo | Errore nel file, di solito un `};` doppio vicino a `firebaseConfig`. Ne deve restare uno solo. |
| "Caricamento…" che non finisce | Firestore non creato, regole non pubblicate o `firebaseConfig` sbagliata. |
| "Configurazione Firebase mancante" | I campi di `firebaseConfig` sono vuoti. |
| Errore 404 aprendo il link | Pages non attivo, oppure i file non sono nella cartella giusta. Il file deve chiamarsi `index.html`. |
| Le modifiche non compaiono | La pagina è in cache: attendi un paio di minuti e ricarica, oppure riapri in una scheda in incognito. |
| Non si riesce a salvare | Regole di Firestore non pubblicate (errore `permission-denied`). |
| Il PDF non viene letto | Funziona con il PDF dell'inventario delle pubblicazioni dell'hub. Con un formato diverso le righe non riconosciute compaiono in rosso nell'anteprima. |
