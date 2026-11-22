# 🏗️ Responsabilità delle Classi e dei Package

In conformità con il **Single Responsibility Principle (SRP)**, ogni package del progetto gestisce un ruolo ben definito e delimitato all'interno dell'architettura software di **Network Hacker**.

---

## 📦 Package `it.unicam.cs.mpgc.rpg130572.controller`
Modulo coordinatore che gestisce la logica di gioco ed il flusso dell'applicazione.

- **`GestorePartita`**
  - **Responsabilità**: Coordinare lo stato di gioco e le interazioni tra l'agente giocabile e la mappa di rete. Gestisce la logica di avanzamento, l'esecuzione dei tentativi di hacking, le scansioni dei nodi, la detrazione/incremento delle risorse e la verifica delle condizioni globali di vittoria o sconfitta.

---

## 📦 Package `it.unicam.cs.mpgc.rpg130572.model`
Contiene le entità del dominio di gioco e le astrazioni della topologia di rete.

- **`Hacker`**
  - **Responsabilità**: Modellarne lo stato (nickname, energia residua, livello abilità attuale e riferimento al nodo corrente). Garantisce l'incapsulamento dei dati e fornisce i metodi per incrementare l'abilità o subire danni da contromisura.
- **`NodoRete`** *(Classe Astratta)*
  - **Responsabilità**: Fornire la struttura base polimorfica per qualsiasi nodo della rete (ID, nome, livello di sicurezza richiesto, stato di violazione `hackerato`). Definisce il contratto per le azioni di hacking.
- **`ServerDati`** *(Sottoclasse polimorfica di NodoRete)*
  - **Responsabilità**: Estendere il nodo base specializzandolo nella conservazione di dati riservati (`Token Admin`, `Password Admin`, `Dati bancari`). Sovrascrive il comportamento di hacking garantendo un bonus extra (+2 Livello Abilità).
- **`MappaRete`**
  - **Responsabilità**: Gestire la struttura a grafo della rete tramite adiacenze. Si occupa di mantenere la collezione dei nodi e di fornire i collegamenti tra il nodo corrente ed i nodi adiacenti.

---

## 📦 Package `it.unicam.cs.mpgc.rpg130572.persistence`
Layer isolato per la lettura, serializzazione e ripristino dello stato di gioco.

- **`CaricatoreMappa`** *(Interfaccia)*
  - **Responsabilità**: Definire l'astrazione per il caricamento della topologia della mappa da una sorgente esterna, applicando il principio di Inversione delle Dipendenze (DIP).
- **`CaricatoreMappaJson`**
  - **Responsabilità**: Implementare concretamente la lettura e la deserializzazione del file `mappa.json` (contenente la configurazione iniziale dei 13 nodi e relativi collegamenti).
- **`GestoreSalvataggioJson`**
  - **Responsabilità**: Serializzare lo stato corrente della partita (statistiche Hacker, nodo attuale e stato dei nodi) sul file `salvataggio.json` tramite la libreria Gson.
- **`CaricatoreSalvataggioJson`**
  - **Responsabilità**: Deserializzare e ripristinare una partita precedentemente salvata a partire da `salvataggio.json`.

---

## 📦 Package `it.unicam.cs.mpgc.rpg130572.view`
Layer dedicato all'interfaccia utente sviluppato in JavaFX (100% Java).

- **`AppJavaFX`**
  - **Responsabilità**: Gestire l'I/O con l'utente, la costruzione della scena, l'aggiornamento dinamico delle etichette (energia, posizione) e l'intercettazione degli eventi di spostamento, scansione e hacking.
- **`MatrixCanvas`**
  - **Responsabilità**: Rendering grafico dell'animazione di sfondo stile "Matrix Rain".