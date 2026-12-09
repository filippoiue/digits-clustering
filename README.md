# Cifre scritte a mano: prototipi e categorie

Progetto per il corso di **Principi e Modelli della Percezione** (Università degli Studi di Milano).

Autore: *Nome Cognome* · Matricola: *000000*

> **Un algoritmo che non conosce le etichette riesce a raggruppare da solo le cifre scritte a mano? Quali cifre confonde, e cosa ci dice sul modo in cui la mente categorizza per somiglianza e per prototipi?**

| 5620 | 64 | 0,671 | 17 |
|:---:|:---:|:---:|:---:|
| immagini 8×8 | pixel per immagine | ARI di K-Means (k=10) | cluster trovati da Mean-Shift (ARI 0,699) |

---

## Il legame con la percezione

La psicologia della percezione (Rosch) sostiene che riconosciamo le categorie confrontando ciò che vediamo con un **prototipo**, cioè l'esemplare medio o tipico, e che i confini tra categorie sono **sfumati**. Qui il **centroide** di un cluster fa da prototipo, la **distanza** tra immagini misura la somiglianza (principi Gestalt di somiglianza e vicinanza), e la sovrapposizione tra cluster mostra i confini sfumati. È un'analogia, non una prova che il cervello funzioni così.

## Il progetto in breve

1. Si esplorano i dati e si visualizzano le variabili rispetto al target.
2. Si verifica se serve normalizzare.
3. K-Means (k=10) senza usare le etichette.
4. Mean-Shift, che sceglie da solo il numero di gruppi.
5. PCA per vedere i dati su un piano.
6. Importanza dei pixel con F di ANOVA e pesi PCA.

Le etichette (cifre vere) servono **solo per valutare** i risultati, mai per l'apprendimento.

## I dati

[Optical Recognition of Handwritten Digits](https://archive.ics.uci.edu/dataset/80) (UCI Machine Learning Repository), file in `data/`.

| Elemento | Descrizione |
|---|---|
| Campioni | 5620 (3823 in `optdigits.tra`, 1797 in `optdigits.tes`) |
| Scrittori | 43 persone |
| Variabili | 64 pixel (griglia 8×8), interi da 0 a 16 (0 = bianco, 16 = nero) |
| Target | cifra 0–9, usata solo per valutare |
| Valori mancanti | nessuno |

Ogni pixel è il conteggio dei punti neri in un blocco 4×4 di una scansione 32×32. Le classi sono bilanciate (550–570 immagini per cifra). La colonna del pixel in riga `r` e colonna `c` è `p(8·r + c)`.

## Esplorazione dei dati

<p align="center">
  <img src="figures/01_campioni_per_cifra.png" width="45%" alt="Campioni per cifra">
  <img src="figures/03_cifre_medie.png" width="52%" alt="Cifra media per ogni cifra">
</p>

Classi bilanciate; la cifra media di ogni categoria è già un prototipo riconoscibile.

<p align="center">
  <img src="figures/02_esempi_cifre.png" width="80%" alt="Esempi casuali per cifra">
</p>

<p align="center">
  <img src="figures/04_inchiostro_per_cifra.png" width="45%" alt="Inchiostro per cifra">
  <img src="figures/05_variabilita_pixel.png" width="40%" alt="Variabilità dei pixel">
</p>

L'inchiostro totale da solo non distingue le cifre (box molto sovrapposti); i pixel di bordo variano pochissimo, quelli centrali molto.

## Risultati

| | K-Means (K = 10) | Mean-Shift (quantile 0,01) |
|---|---|---|
| Cluster | 10 | 17 |
| ARI | 0,671 | 0,699 |
| Silhouette | 0,188 | non calcolata |

- **Normalizzazione:** `StandardScaler` peggiora K-Means (ARI 0,462 contro 0,671). Probabile causa: amplifica i pixel di bordo, quasi sempre vuoti.
- **Cifre riconosciute bene:** 0, 2, 4, 5, 6 con K-Means (purezza oltre il 90%).
- **Cifre confuse:** il cluster C6 (1091 immagini) mescola 3, 9 e 5. Con Mean-Shift 3 e 9 restano mescolati (cluster C2).
- **Prototipi multipli:** Mean-Shift divide l'1 in tre cluster (asta dritta, con tratto in alto, con base) e il 4 in una variante chiusa e una aperta.
- **Pixel importanti:** zona centrale e medio-bassa; F di ANOVA e pesi di PC1 e PC2 indicano la stessa zona.
- **PCA:** le prime due componenti spiegano il 28,0% della varianza.

<p align="center">
  <img src="figures/06_centroidi_kmeans.png" width="85%" alt="Centroidi K-Means">
</p>
<p align="center">
  <img src="figures/07_matrice_kmeans.png" width="45%" alt="Matrice K-Means">
  <img src="figures/08_matrice_meanshift.png" width="45%" alt="Matrice Mean-Shift">
</p>
<p align="center">
  <img src="figures/09_centroidi_meanshift.png" width="85%" alt="Centroidi Mean-Shift">
</p>
<p align="center">
  <img src="figures/10_pca.png" width="85%" alt="Proiezione PCA">
</p>
<p align="center">
  <img src="figures/11_importanza_pixel.png" width="85%" alt="Importanza dei pixel">
</p>

## Limiti

- Immagini a bassa risoluzione (8×8), scritte da 43 persone: i risultati non si estendono ad altri contesti.
- Silhouette bassa (0,188): i cluster si sovrappongono.
- K = 10 è scelto perché sappiamo che le cifre sono 10, informazione non sempre disponibile.
- Il raggio di Mean-Shift è stato scelto guardando l'ARI, cioè usando le etichette: il confronto favorisce Mean-Shift. Usati solo 300 punti di partenza casuali.
- La PCA a 2 dimensioni conserva solo il 28,0% dell'informazione.
- Le varianti di una stessa cifra (le tre dell'1) non sono errori dell'algoritmo, ma ARI e purezza le contano come tali.
- Non è stata testata la stabilità con altri `random_state`, né la normalizzazione con altri algoritmi.
- K-Means e Mean-Shift aiutano a ragionare sulla categorizzazione per prototipi, non dimostrano che il cervello li usi; mancano dati su giudizi umani per confrontare gli errori.

## Struttura del repository

```
├── data/                 # optdigits.tra e optdigits.tes
├── figures/              # grafici generati dal notebook
├── notebook_cifre.ipynb  # codice Python e analisi
├── presentazione.pptx    # slide dell'esposizione
├── relazione.pdf         # relazione dettagliata, spiegata da zero
├── requirements.txt
└── README.md
```

## Come riprodurre

```bash
git clone https://github.com/IL_TUO_USERNAME/NOME_REPO.git
cd NOME_REPO
pip install -r requirements.txt
jupyter lab notebook_cifre.ipynb
```

Poi esegui tutte le celle in ordine. Su Google Colab: apri il notebook da GitHub e, nella prima cella, imposta username e nome del repository.

## Strumenti

**Python** · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter / Google Colab

## Uso dell'AI generativa

*Da riscrivere con parole proprie prima della consegna.*

- **Dove ha aiutato:** idea e dataset, struttura del notebook, codice delle celle, bozze dei commenti, slide e relazione.
- **Dove ha sbagliato:** ipotizzava 4 e 9 come cifre più confuse, ma sono 3, 9 e 5; la versione standard di Mean-Shift dava errore o era troppo lenta in 64 dimensioni e ha richiesto 300 punti di partenza casuali.
- **Ipotesi verificata:** la normalizzazione peggiora il clustering (ARI 0,462 contro 0,671).
- **Cosa ho fatto io:** eseguito il codice, letto output, tabelle e centroidi, controllato che le conclusioni coincidessero con i grafici.
