# Clustering delle cifre scritte a mano

Progetto per il corso di **Principi e Modelli della Percezione** (Università degli Studi di Milano).

Autore: *Nome Cognome*

## Domanda di ricerca

Un algoritmo che non conosce le etichette riesce a raggruppare da solo le immagini di cifre scritte a mano? Quali cifre confonde, e cosa ci dice questo su come la mente categorizza per somiglianza e per prototipi?

## Dataset

[Optical Recognition of Handwritten Digits](https://archive.ics.uci.edu/dataset/80) (UCI Machine Learning Repository, donato nel 1998).

| Elemento | Descrizione |
|---|---|
| Campioni | 5620 immagini (3823 in `optdigits.tra`, 1797 in `optdigits.tes`) |
| Scrittori | 43 persone |
| Variabili | 64 pixel (immagine 8×8, interi da 0 a 16) |
| Target | cifra da 0 a 9, usata solo per valutare i cluster |
| Valori mancanti | nessuno |

Ogni pixel è il conteggio dei punti neri in un blocco 4×4 di una scansione 32×32. Le classi sono bilanciate (circa 550–570 immagini per cifra).

## Metodo

1. Analisi esplorativa e visualizzazione delle variabili rispetto al target (immagini di esempio, cifra media di ogni cifra, inchiostro per cifra, variabilità dei pixel)
2. Valutazione della normalizzazione: confronto di K-Means con e senza `StandardScaler`
3. K-Means con K = 10
4. Mean-Shift, con il raggio (bandwidth) scelto tra cinque valori
5. PCA per visualizzare i gruppi su un piano
6. Importanza dei pixel: F di ANOVA e pesi delle prime due componenti PCA

## Risultati principali

| | K-Means (K = 10) | Mean-Shift (quantile 0,01) |
|---|---|---|
| Cluster | 10 | 17 |
| ARI | 0,671 | 0,699 |
| Silhouette | 0,188 | non calcolata |

- **Normalizzazione:** `StandardScaler` peggiora K-Means (ARI 0,462 contro 0,671). Probabile causa: amplifica i pixel di bordo, quasi sempre vuoti.
- **Cifre riconosciute bene:** 0, 2, 4, 5, 6 con K-Means (purezza oltre il 90%).
- **Cifre confuse:** in K-Means il cluster C6 (1091 immagini) mescola 3, 9 e 5. Con Mean-Shift 3 e 9 restano mescolati (cluster C2).
- **Prototipi multipli:** Mean-Shift divide l'1 in tre cluster (asta dritta, con tratto in alto, con base) e il 4 in una variante chiusa e una aperta.
- **Pixel importanti:** la zona centrale e medio-bassa dell'immagine; i pixel di bordo contano pochissimo. F di ANOVA e pesi di PC1 e PC2 indicano la stessa zona.
- **PCA:** le prime due componenti spiegano il 28,0% della varianza.

## Limiti

- Immagini a bassa risoluzione (8×8), scritte da 43 persone: i risultati non si estendono ad altri contesti.
- Silhouette bassa (0,188): i cluster si sovrappongono.
- K = 10 è stato scelto perché sappiamo che le cifre sono 10, informazione non sempre disponibile.
- Il raggio di Mean-Shift è stato scelto guardando l'ARI, cioè usando le etichette: il confronto con K-Means favorisce Mean-Shift. Inoltre sono stati usati solo 300 punti di partenza casuali per limiti di calcolo.
- La PCA a 2 dimensioni conserva solo il 28,0% dell'informazione.
- L'ARI e la purezza trattano le cifre come verità, ma le varianti di una stessa cifra (ad esempio le tre dell'1) non sono errori dell'algoritmo.
- Non abbiamo testato la stabilità con altri valori di `random_state`, né la normalizzazione con altri algoritmi.
- K-Means e Mean-Shift sono modelli utili per ragionare sulla categorizzazione per prototipi, non dimostrano che il cervello li usi. Non abbiamo dati su giudizi umani con cui confrontare gli errori dell'algoritmo.

## Struttura del repository

```
├── data/                 # optdigits.tra e optdigits.tes
├── figures/              # grafici generati dal notebook
├── notebook_cifre.ipynb  # codice e analisi
├── presentazione.pptx    # slide dell'esposizione
├── requirements.txt
└── README.md
```

## Come eseguire

Su Google Colab: apri `notebook_cifre.ipynb` da GitHub e, nella prima cella, sostituisci `IL_TUO_USERNAME` e `NOME_REPO` con quelli della repo.

In locale:

```
pip install -r requirements.txt
```

Poi apri il notebook ed esegui le celle in ordine.

## Uso dell'AI generativa

*Da completare e riscrivere con parole proprie.* Punti di partenza, dalla lavorazione reale:

- **Dove ha aiutato:** proposta dell'idea e del dataset, struttura del notebook, codice delle celle (K-Means, Mean-Shift, PCA, F di ANOVA), bozze dei commenti ai risultati.
- **Ipotesi dell'AI verificate:** la normalizzazione peggiorerebbe il clustering (confermata: ARI 0,462 contro 0,671).
- **Dove ha sbagliato:** aveva ipotizzato che 4 e 9 sarebbero state le cifre più confuse, ma il 4 è tra le meglio separate e le confuse sono 3, 9 e 5. Inoltre la versione standard di Mean-Shift dava errore o era troppo lenta in 64 dimensioni e ha richiesto un adattamento (punti di partenza casuali).
- **Cosa ho verificato io:** i numeri sui miei output, la lettura delle tabelle e dei centroidi.
