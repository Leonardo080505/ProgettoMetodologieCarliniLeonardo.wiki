```
it.unicam.cs.mpgc.rpg130572/
│
├── Main.java                             ← Entry point per l'esecuzione
│
├── controller/
│   └── GestorePartita.java               ← Coordinatore della logica di gioco
│
├── model/
│   ├── Hacker.java                       ← Modello dell'agente giocabile 
│   ├── NodoRete.java                     ← Classe astratta base per tutti i nodi della rete di gioco
│   ├── ServerDati.java                   ← Sottoclasse polimorfica di NodoRete (+2 abilità extra)
│   └── MappaRete.java                    ← Gestione del grafo di rete (mappa nodi e liste di adiacenza)
│
├── persistence/
│   ├── CaricatoreMappa.java              ← Interfaccia per l'astrazione del caricamento mappa
│   ├── CaricatoreMappaJson.java          ← Implementazione concreta del caricamento della mappa da file JSON
│   ├── GestoreSalvataggioJson.java       ← Salvataggio dello stato di gioco corrente su file salvataggio.json
│   └── CaricatoreSalvataggioJson.java    ← Ripristino della partita salvata
│
└── view/
    ├── AppJavaFX.java                    ← Interfaccia grafica principale
    └── MatrixCanvas.java                 ← Componente grafico per l'animazione di sfondo stile "Matrix Rain"

src/main/resources/
└── mappa.json                            ← File di configurazione JSON della rete (13 nodi e collegamenti)
```