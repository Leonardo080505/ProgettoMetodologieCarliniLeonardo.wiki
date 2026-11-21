# ⚙️ Funzionalità del Sistema

Questa sezione descrive nel dettaglio tutte le funzionalità ed i sistemi di gioco implementati nell'applicazione **Cyberpunk Network Hacker**.

---

## 👤 Inizializzazione dell'Hacker
All'avvio di una nuova partita il sistema crea l'Hacker giocabile (**CyberZero**) con le seguenti statistiche base:
- **Energia iniziale**: 100 / 100 (rappresenta la risorsa vitale dell'hacker)
- **Livello Abilità iniziale**: 2 (necessario per violare i nodi di sicurezza pari o inferiore)
- **Posizione iniziale**: `NODO_01` (Gateway d'Ingresso)

---

## 💻 Meccaniche di Gioco e Azioni
Il gioco si svolge con un sistema di esplorazione a turni/azioni. Ad ogni turno il giocatore si trova su un nodo corrente e può scegliere tra le seguenti azioni:

1. **⚡ Tenta Hacking nodo corrente**
   - Richiede un costo in energia pari a `Livello Sicurezza × 10`.
   - Se l'Abilità dell'Hacker è $\ge$ Livello di Sicurezza del nodo: il nodo viene **violato** (`hackerato = true`) e l'Abilità dell'Hacker aumenta (+1 per nodi normali, +2 per Server Dati).
   - Se l'Abilità è insufficiente: l'hacking fallisce e l'Hacker subisce 15 danni all'energia da contromisura.
   - Se il nodo è una **Trappola ## **: scatta la contromisura infliggendo 30 danni all'energia.

2. **🔍 Scansiona nodo target**
   - Consuma **5 punti energia**.
   - Analizza un nodo adiacente senza entrarci. Se l'Hacker ha un'Abilità $\ge 2$, la scansione rileva firme sospette e avvisa il giocatore se il nodo target è una Trappola.

3. **➡️ Spostati in un altro nodo**
   - Permette di navigare esclusivamente verso i nodi adiacenti collegati nel grafo di rete.

4. **💾 Salva Partita**
   - Serializza e salva lo stato corrente della partita nel file `salvataggio.json`.

---

## 🌐 Tipi di Nodo e Polimorfismo
La rete è composta da 13 nodi interconnessi gestiti tramite una gerarchia polimorfica di classi (`NodoRete`):

| Tipo Nodo | Descrizione | Effetto Hacking Riuscito |
| :--- | :--- | :--- |
| **NORMALE** | Nodo standard di transito della rete | Violerlo incrementa l'Abilità di **+1** |
| **SERVER** (`ServerDati`) | Server contenente dati riservati (`Token Admin`, `Password Admin`, `Dati Bancari`) | Garantisce un bonus polimorfico di **+2 Abilità** ed estrae la ricompensa |
| **TRAPPOLA** | Nodo esca  progettato per ingannare l'Hacker | Subisce 30 danni da contromisura se tenti l'hacking |
| **MAINFRAME** | Il nodo centrale ad altissima sicurezza (`NODO_13`, Livello 5) | Violerlo determina la **VITTORIA** immediata |

---

##🔒 Cifratura e Stealth dei Nodi
Per incentivare la strategia e l'uso della scansione (`🔍`):
- Nella lista dei nodi adiacenti disponibili per lo spostamento vengono mostrati solo l'**ID** ed il **Livello di Sicurezza** (es. `➡️ NODO_03 (Sicurezza: 1)`).
- Il **tipo del nodo** (`SERVER`, `TRAPPOLA`, `NORMALE`) rimane nascosto finché il giocatore non esegue una scansione o vi si sposta sopra.

---

## 🗺️ Mappa della Rete (13 Nodi)
La campagna si sviluppa su una topologia di rete a grafo composta da 13 nodi:

| ID Nodo | Nome Nodo | Livello Sicurezza | Tipo | Contenuto / Dettagli |
| :--- | :--- | :---: | :--- | :--- |
| `NODO_01` | Gateway d'Ingresso | 1 | NORMALE | Punto di partenza |
| `NODO_02` | Subnet Dipendenti | 2 | NORMALE | Nodo di snodo iniziale |
| `NODO_03` | DB Accesso Rapido | 1 | TRAPPOLA | Trappola iniziale |
| `NODO_04` | Server Locale | 2 | SERVER | Contiene: *Token Admin* (Ricompensa: 25) |
| `NODO_05` | Firewall | 3 | NORMALE | Snodo centrale |
| `NODO_06` | ! Riservato ! | 2 | TRAPPOLA | 
| `NODO_07` | Server Database Segreto | 3 | SERVER | Contiene: *Password Admin* (Ricompensa: 50) |
| `NODO_08` | Subnet Amministrazione | 3 | NORMALE | Raccordo centrale |
| `NODO_09` | Firewall Core Centralizzato | 4 | NORMALE | Snodo per la sezione finale |
| `NODO_10` | Subnet Trappola Isolata | 3 | TRAPPOLA | Trappola / Vicolo cieco dopo NODO_07 |
| `NODO_11` | Server Archivio Criptato | 4 | SERVER | Contiene: *Dati Bancari* (Ricompensa: 80) |
| `NODO_12` | Firewall | 4 | NORMALE | Gateway di accesso al Mainframe |
| `NODO_13` | Mainframe Riservato | 5 | MAINFRAME | **Obiettivo Finale di Vittoria** |

---

## 💾 Salvataggio e Caricamento (JSON)
Il sistema permette la persistenza completa dello stato di gioco su file JSON tramite le classi `GestoreSalvataggioJson` e `CaricatoreSalvataggioJson`:

- **Dati Salvati**:# # 
  - Statistiche dell'Hacker (Energia attuale, Livello Abilità attuale).
  - ID del nodo in cui si trova l'Hacker.
  - Stato di violazione (`hackerato = true/false`) di ciascun nodo della mappa.
  - ID del nodo obiettivo finale (`NODO_13`).
- **Ripristino**: Dal menu principale di JavaFX o da console è possibile selezionare *"Carica Partita da JSON"* per riprendere la partita dal punto esatto in cui era stata salvata.