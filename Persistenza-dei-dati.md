# 💾 Persistenza dei Dati ed Estendibilità

La gestione della persistenza in **Network Hacker** risponde all'esigenza di caricare la topologia di rete all'avvio e salvare i progressi del giocatore durante la partita.

---

## 🌐 Organizzazione dei Dati (mappa della rete)
I dati della rete di gioco sono organizzati secondo una struttura a **Grafo**:
- **Nodi (`mappa.json`)**: Ciascun nodo rappresenta una sottorete o un server ed è caratterizzato da ID, nome, livello di sicurezza, tipo (`NORMALE`, `SERVER`, `TRAPPOLA`, `MAINFRAME`) ed eventuali ricompense contenute.
- **Collegamenti**: Definizione delle adiacenze tra i nodi per vincolare la navigazione dell'Hacker esclusivamente ai nodi fisicamente o logicamente connessi.

---

## ⚙️ Serializzazione e Deserializzazione JSON
La persistenza dello stato di gioco è affidata al formato **JSON**:

1. **Salvataggio dello Stato (`salvataggio.json`)**:
   Quando il giocatore seleziona *"Salva Partita"*, la classe `GestoreSalvataggioJson` estrae l'istantanea esatta del gioco:
   - Nickname, energia attuale e livello abilità dell'Hacker.
   - ID del nodo corrente occupato.
   - Mappa dello stato di violazione (`hackerato = true/false`) per tutti i 13 nodi.

2. **Ripristino del Gioco**:
   Alla selezione di *"Carica Partita da JSON"*, `CaricatoreSalvataggioJson` ricrea istantaneamente lo stato dell'Hacker e ripristina la mappa con i nodi nello stato esatto in cui erano stati salvati.

---

## 🛡️ Disaccoppiamento e Clean Code
- **Separazione delle Responsabilità (SRP)**: Le entità di dominio (`Hacker`, `NodoRete`) non conoscono i dettagli del salvataggio JSON. La logica di I/O su file è interamente confinata nel package `persistence`.
- **Inversione delle Dipendenze (DIP)**: I controller e la GUI dipendono dall'interfaccia astratta `CaricatoreMappa` e non dall'implementazione concreta JSON. Sostituire il caricamento da file con un caricamento da database richiederebbe solo la creazione di una nuova classe concreta, senza dover modificare una singola riga della logica di gioco.