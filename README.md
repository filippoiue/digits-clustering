# Clustering delle cifre scritte a mano

Progetto per il corso di **Principi e Modelli della Percezione** (Università degli Studi di Milano).

Autore: *Nome Cognome*

## Domanda di ricerca

Un algoritmo che non conosce le etichette riesce a raggruppare da solo le immagini di cifre scritte a mano? Quali cifre confonde, e cosa ci dice questo su come la mente categorizza per somiglianza e per prototipi?

## Dataset

[Optical Recognition of Handwritten Digits](https://archive.ics.uci.edu/dataset/80) (UCI Machine Learning Repository).

| Elemento | Descrizione |
|---|---|
| Campioni | 5620 immagini |
| Variabili | 64 pixel (immagine 8×8, valori interi 0–16) |
| Target | cifra da 0 a 9 (usata solo per valutare, non per addestrare il clustering) |

## Metodo

- Analisi esplorativa e visualizzazione delle variabili rispetto al target
- Valutazione della normalizzazione
- Clustering: K-Means e Mean-Shift
- PCA per visualizzare i gruppi
- Valutazione con Adjusted Rand Index, Silhouette e matrice di confusione dei cluster

## Risultati principali

*Da completare a fine progetto.*

## Limiti

*Da completare a fine progetto.*

## Struttura del repository

```
├── data/                 # file del dataset (optdigits.tra, optdigits.tes)
├── figures/              # grafici generati dal notebook
├── notebook_cifre.ipynb  # codice e analisi
├── presentazione.pptx    # slide dell'esposizione
├── requirements.txt
└── README.md
```

## Come eseguire

```
pip install -r requirements.txt
```

Poi apri `notebook_cifre.ipynb` ed esegui le celle in ordine.

## Uso dell'AI generativa

*Da completare: dove ci ha aiutato, dove ha sbagliato, come abbiamo verificato.*
