# Timbrature Smart

Registro personale di entrate, uscite, pausa pranzo e smart working, con calcolo di minuti in più, minuti extra, minuti mancanti e basket di ingresso.
Versione **2026.12.04.2 · cloud**.

## Pubblicazione su GitHub Pages

1. Carica `index.html`, `README.md` e `.nojekyll` nella **radice** del repository (non dentro una cartella).
2. In **Settings → Pages** scegli *Deploy from a branch*, ramo **main**, cartella **/ (root)**, e premi **Save**.
3. Dopo uno o due minuti apri il sito con `Ctrl+F5`: in basso a destra deve comparire «Versione 2026.12.04.2 · cloud».

Tutta l'app è contenuta in `index.html`: non servono altri file.

## Sincronizzazione PC / telefono

Senza configurazione i dati restano solo nel browser che usi. Per vedere gli stessi dati su PC e telefono l'app usa **Firebase** (servizio gratuito di Google). Si accede con un **account Google** oppure con **email e password**: ognuno vede solo i propri dati, anche se più colleghi usano la stessa app.

### Configurazione (una sola volta, circa 10 minuti)

**1. Crea il progetto**
- Vai su <https://console.firebase.google.com> e accedi con il tuo account Google.
- **Crea un progetto** → nome, per esempio `timbrature-smart` → puoi disattivare Google Analytics → **Crea progetto**.

**2. Attiva i metodi di accesso**
- Nel menu a sinistra: **Build → Authentication → Inizia**.
- Scheda **Metodo di accesso** → **Google** → **Abilita** → scegli la tua email di assistenza → **Salva**.
- Sempre in **Metodo di accesso** → **Aggiungi nuovo provider** → **Email/password** → attiva solo il primo interruttore (**Email/password**, non «Link email») → **Salva**.
- Scheda **Impostazioni → Domini autorizzati → Aggiungi dominio** e inserisci l'indirizzo del tuo sito GitHub senza `https://`, per esempio `nomeutente.github.io`.

**3. Crea l'archivio dati**
- **Build → Firestore Database → Crea database**.
- Posizione: una europea (per esempio `eur3` o `europe-west8 (Milano)`) → modalità **produzione** → **Crea**.
- Scheda **Regole**: cancella tutto, incolla queste righe e premi **Pubblica**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/months/{month} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

**4. Collega l'app**
- Ingranaggio in alto a sinistra → **Impostazioni progetto** → in fondo, **Le tue app** → icona **`</>`** (Web).
- Nome a piacere → **Registra app** (non serve Firebase Hosting).
- Copia il blocco `firebaseConfig` che compare (contiene `apiKey`, `authDomain`, `projectId`, `appId`…).
- Inserisci il blocco in `index.html`, al posto di `null` in `window.TIMBRATURE_FIREBASE_CONFIG = null;`, così (in questa copia è già fatto per il progetto `timbrature-smart-2027`):

```
window.TIMBRATURE_FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "timbrature-smart.firebaseapp.com",
  projectId: "timbrature-smart",
  storageBucket: "timbrature-smart.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

- Carica il nuovo `index.html` su GitHub.

Questi valori identificano il progetto e non sono segreti: i dati sono protetti dall'accesso con Google e dalle regole del passo 3.

### Uso

- In alto c'è l'icona della **nuvola**: toccala e accedi con Google oppure con email e password, sul PC e sul telefono, sempre con lo **stesso account**.
- La prima volta con email e password premi **Crea account**; dalle volte successive **Accedi**. Se dimentichi la password usa **Password dimenticata?**: arriva un'email per reimpostarla.
- Al primo accesso i mesi già presenti su quel dispositivo vengono caricati nel cloud e uniti a quelli degli altri.
- Le modifiche arrivano sugli altri dispositivi in pochi secondi, senza ricaricare la pagina.
- Il pallino sulla nuvola indica lo stato: **verde** sincronizzato, **blu** in corso, **arancione** offline o non collegato, **rosso** da verificare.
- Senza connessione l'app funziona normalmente e invia le modifiche appena torna la rete.
- Se la stessa giornata viene modificata su due dispositivi, vale la modifica più recente. Le cancellazioni vengono trasmesse anche agli altri dispositivi.

## Avvertenze

- Il programma è un supporto personale e non sostituisce SAP o le registrazioni ufficiali.
- Regole applicate: presenza di 8 ore, pausa standard di 45 minuti se non timbrata, flessibilità in ingresso di 60 minuti più 20 minuti di basket mensile, minuti extra a blocchi di 15 minuti.
