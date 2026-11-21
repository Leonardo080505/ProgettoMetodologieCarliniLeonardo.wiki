it.unicam.cs.mpgc.rpg130572/
│
├── Main.java                             ← Entry point per l'esecuzione da console / terminale
│
├── controller/
│   └── GestorePartita.java              ← Coordinatore della logica di gioco (movimento, hacking, scansioni, vittoria/sconfitta)
│
├── model/
│   ├── Hacker.java                      ← Modello dell'agente giocabile (nickname, energia, livello abilità, posizione)
│   ├── NodoRete.java                    ← Classe astratta base per tutti i nodi della rete di gioco
│   ├── ServerDati.java                  ← Sottoclasse polimorfica di NodoRete (+2 abilità extra e dati di ricompensa)
│   └── MappaRete.java                   ← Gestione del grafo di rete (mappa nodi e liste di adiacenza)
│
├── persistence/
│   ├── CaricatoreMappa.java             ← Interfaccia  per l'astrazione del caricamento mappa
│   ├── CaricatoreMappaJson.java         ← Implementazione concreta del caricamento della mappa da file JSON
│   ├── GestoreSalvataggioJson.java      ← Salvataggio dello stato di gioco corrente su file salvataggio.json
│   └── CaricatoreSalvataggioJson.java   ← Ripristino della partita salvata
│
└── view/
    ├── AppJavaFX.java                   ← Interfaccia grafica principale JavaFX (GUI, schermata iniziale, log e comandi)
    └── MatrixCanvas.java                ← Componente grafico per l'animazione di sfondo stile "Matrix Rain"

[resources/] (src/main/resources/)
├── mappa.json                           ← File di configurazione JSON della rete (13 nodi e collegamenti)
└── style.css                            ← Fogli in stile matrix per l'interfaccia grafica JavaFX