# 💄 Il linguaggio della bellezza

## Beauty Marketing: un'analisi del linguaggio dei consumatori

**Progetto di informatica DH**\
di: Eleonora Luciani ♡

## Introduzione e domanda di ricerca

Nel settore cosmetico, le recensioni online rappresentano un mezzo attraverso il quale i consumatori raccontano le proprie esperienze con i prodotti, esprimendo apprezzamenti, critiche e aspettative. Oltre a fornire informazioni a chi desidera acquistare un cosmetico, le recensioni sono interessanti dal punto di vista del marketing perché permettono di osservare quali caratteristiche dei prodotti ricorrono nel linguaggio dei consumatori.

Il progetto analizza le recensioni dei prodotti commercializzati da Sephora utilizzando Python. L'analisi si concentra sulle parole utilizzate dai consumatori e sulle differenze che emergono tra gruppi di recensioni.

**Domanda di ricerca:** in che modo il prezzo, il brand e la valutazione in stelle si riflettono nelle recensioni dei prodotti cosmetici?

### Obiettivi della ricerca

- 💸 Confrontare il lessico delle recensioni dei prodotti economici e costosi.
- 🙋‍♀️ Individuare le differenze tra recensioni positive e negative.
- 💐 Confrontare le caratteristiche lessicali di tre brand differenti: Tatcha, The Ordinary e Glow Recipe.

## Fonte e descrizione dei dati

La fonte utilizzata è il dataset [Sephora Products and Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews), pubblicato su Kaggle.

Il dataset comprende un file contenente le informazioni sui prodotti e cinque file contenenti le recensioni, prevalentemente in inglese. I file sono in formato CSV, che organizza le informazioni attraverso righe e colonne.

| Informazione                        |  Quantità |
| ----------------------------------- | --------: |
| Prodotti presenti nel catalogo      |     8.494 |
| Recensioni iniziali                 | 1.094.411 |
| Recensioni prive di testo eliminate |     1.444 |
| Recensioni valide dopo la pulizia   | 1.092.967 |

La tabella dei prodotti contiene 27 colonne, mentre la tabella delle recensioni, ottenuta dall'unione dei cinque file, ne contiene 19. Il catalogo serve per esplorare i dati; per l'analisi lessicale vengono utilizzate le informazioni già presenti nei file delle recensioni.

## 🧶 Metodologia: i dodici passaggi del codice

### 1. Importazione delle librerie

Il progetto utilizza Pandas per leggere e organizzare i dati, il modulo `re` per separare le parole dei testi e `Counter` di `collections` per contarne le occorrenze. Matplotlib è importato nel notebook, ma i grafici finali sono rappresentati direttamente nella pagina web.

### 2. Acquisizione dei dati

I sei file CSV vengono letti mediante `pd.read_csv()`. Poiché le recensioni sono distribuite in cinque file differenti, vengono unite in un unico DataFrame con `pd.concat()`. L'opzione `ignore_index=True` permette di rinumerare le righe della tabella ottenuta.

### 3. Esplorazione del dataset

Con `head()` si visualizzano le prime cinque righe delle tabelle, mentre `shape` permette di conoscere il numero di righe e colonne. In questo modo è possibile verificare le dimensioni dei dati prima di iniziare l'analisi.

### 4. Individuazione delle colonne

L'attributo `columns` mostra i nomi delle colonne presenti nelle tabelle e consente di individuare quelle utili alla ricerca.

### 5. Selezione delle colonne

Delle 19 colonne delle recensioni vengono conservate soltanto le sei necessarie:

| Colonna        | Significato                        |
| -------------- | ---------------------------------- |
| `product_id`   | Codice identificativo del prodotto |
| `product_name` | Nome del prodotto                  |
| `brand_name`   | Brand                              |
| `price_usd`    | Prezzo in dollari                  |
| `rating`       | Valutazione da 1 a 5 stelle        |
| `review_text`  | Testo della recensione             |

### 6. Pulizia dei dati

Con `isnull().sum()` si controllano i valori mancanti. Il metodo `dropna()` elimina le righe incomplete. Sono state eliminate 1.444 recensioni prive di testo, ottenendo una tabella con 1.092.967 recensioni valide.

### 7. Suddivisione per prezzo

I prodotti vengono suddivisi in due gruppi: economici (prezzo minore o uguale a 25 dollari) e costosi (prezzo maggiore o uguale a 60 dollari). Queste soglie sono state scelte per la ricerca e non rappresentano una classificazione ufficiale di Sephora.

### 8. Suddivisione per valutazione

Le recensioni con quattro o cinque stelle vengono considerate positive, mentre quelle con una o due stelle vengono considerate negative. Le recensioni con tre stelle sono escluse da questo confronto.

### 9. Selezione dei brand

Con `value_counts()` vengono individuati i brand con il maggior numero di recensioni. Tra quelli più rappresentati sono stati scelti Tatcha, The Ordinary e Glow Recipe, per confrontare tre identità commerciali differenti.

### 10. Tokenizzazione e stopword

La funzione `conta_parole()` permette di analizzare tutti i gruppi utilizzando lo stesso procedimento. Le recensioni vengono unite con `join()`, trasformate in minuscolo con `lower()` e suddivise in singole parole con `re.findall()`. Un ciclo `for` controlla ogni parola ed esclude le stopword in inglese, conservando ad esempio la negazione *not*, utile per il confronto delle valutazioni. Infine, `Counter` conta le occorrenze delle parole rimaste.

### 11. Analisi lessicale

La stessa funzione viene applicata ai gruppi divisi per prezzo, valutazione e brand. Con `most_common(15)` vengono individuate le quindici parole più frequenti di ogni gruppo. Da questa esplorazione e dagli obiettivi della ricerca vengono selezionate manualmente alcune parole da confrontare.

### 12. Frequenze relative

Poiché i gruppi contengono numeri differenti di recensioni e parole, il conteggio assoluto non permette un confronto equilibrato. La funzione `percentuale()` somma tutte le occorrenze delle parole conservate nel gruppo, divide il conteggio della parola selezionata per il totale, moltiplica per 100 e arrotonda a due cifre decimali.

**Frequenza percentuale = (occorrenze della parola / totale delle parole dopo il filtro delle stopword) × 100.**

Le percentuali rappresentano quindi la frequenza delle parole, non la percentuale dei consumatori che le utilizzano.

## Risultati

### 💸 Quanto vale la bellezza?

| Gruppo                                   | Recensioni |
| ---------------------------------------- | ---------: |
| Economici (fino a 25 USD)                |    277.183 |
| Costosi (da 60 USD)                      |    305.166 |
| Fascia intermedia, esclusa dal confronto |    510.618 |

| Parola                | Economici | Costosi |
| --------------------- | --------: | ------: |
| quality (qualità)     |     0,04% |   0,04% |
| results (risultati)   |     0,15% |   0,30% |
| feel (sensazione)     |     0,51% |   0,54% |
| texture (consistenza) |     0,20% |   0,33% |
| worth (valore)        |     0,16% |   0,21% |

Nelle recensioni dei prodotti costosi la parola *results* compare con una frequenza doppia rispetto a quella osservata nei prodotti economici. Anche *texture* e *worth* risultano più frequenti. La parola *quality*, invece, presenta la stessa percentuale arrotondata nei due gruppi.

Questi risultati suggeriscono una maggiore attenzione ai risultati, alla consistenza e al valore dell'acquisto nelle recensioni dei prodotti costosi. La sola presenza di queste parole non permette però di stabilire se il giudizio sia positivo o negativo.

### 🙋‍♀️ Tra aspettative e delusioni

| Gruppo                                       | Recensioni |
| -------------------------------------------- | ---------: |
| Positive (4–5 stelle)                        |    897.154 |
| Negative (1–2 stelle)                        |    114.061 |
| Intermedie (3 stelle), escluse dal confronto |     81.752 |

| Parola               | Positive | Negative |
| -------------------- | -------: | -------: |
| love (apprezzamento) |    1,22% |    0,45% |
| great (ottimo)       |    0,61% |    0,27% |
| not (negazione)      |    0,95% |    2,02% |

Nelle recensioni positive ricorrono maggiormente termini di apprezzamento, come *love* e *great*. Nelle recensioni negative, invece, la negazione *not* compare con una frequenza superiore al doppio. Emerge quindi una differenza lessicale coerente con le valutazioni assegnate ai prodotti.

### 💐 Tre brand, tre linguaggi

| Brand        | Recensioni |
| ------------ | ---------: |
| Tatcha       |     46.687 |
| The Ordinary |     35.809 |
| Glow Recipe  |     31.473 |

| Parola                  | Tatcha | The Ordinary | Glow Recipe |
| ----------------------- | -----: | -----------: | ----------: |
| acne                    |  0,24% |        0,78% |       0,20% |
| hydration (idratazione) |  0,08% |        0,07% |       0,11% |
| soft (morbidezza)       |  0,40% |        0,17% |       0,27% |
| glowing (luminosità)    |  0,05% |        0,06% |       0,10% |
| texture (consistenza)   |  0,28% |        0,30% |       0,46% |

Tatcha presenta la frequenza maggiore della parola *soft*, mentre nelle recensioni di The Ordinary ricorrono più spesso riferimenti all'acne. Glow Recipe presenta le frequenze maggiori di *hydration*, *glowing* e *texture* tra i tre brand selezionati. È stata scelta la parola *glowing* invece di *glow* per ridurre l'influenza del nome Glow Recipe.



## ✨ Considerazioni finali: oltre il prezzo

Dall'analisi di oltre un milione di recensioni di Sephora sono emerse alcune differenze nel modo in cui i consumatori descrivono i prodotti cosmetici. Nelle recensioni dei prodotti più costosi ricorrono maggiormente parole legate ai risultati, alla consistenza e al valore del prodotto. Inoltre, il confronto tra recensioni positive e negative mostra una differenza nel linguaggio utilizzato per esprimere apprezzamento e insoddisfazione.

Particolarmente interessante è il confronto tra i tre brand, dal quale emergono caratteristiche differenti. Dal punto di vista del marketing, l'analisi delle recensioni può rappresentare uno strumento utile per comprendere la percezione dei prodotti, le aspettative dei consumatori e le caratteristiche che associano ai diversi brand.

### Limiti della ricerca

L’analisi comprende tutti e cinque i file delle recensioni del dataset, ma non rappresenta necessariamente tutti i consumatori del settore cosmetico. Inoltre, le differenze emerse potrebbero dipendere anche dalla tipologia dei prodotti recensiti, e non esclusivamente dal prezzo o dal brand. Il conteggio delle parole non permette di comprendere completamente il contesto in cui vengono utilizzate. Le stopword e le parole confrontate sono selezionate manualmente. Il metodo conta forme esatte e non riunisce automaticamente varianti, plurali o sinonimi.

## File del progetto

- `index.html`: sito web con immagini, grafici e conclusioni.
- `analisi_sephora.py`: codice Python commentato, suddiviso in dodici punti.
- `requirements.txt`: librerie necessarie all'esecuzione.
- `README.md`: documentazione del progetto.

## Come riprodurre l'analisi

1. Scaricare da [Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) i seguenti file:
   - `product_info.csv`
   - `reviews_0-250.csv`
   - `reviews_250-500.csv`
   - `reviews_500-750.csv`
   - `reviews_750-1250.csv`
   - `reviews_1250-end.csv`
2. Caricare i sei CSV nella cartella di lavoro di Google Colab e utilizzare il notebook originale, oppure aprire il codice Python e avviare le celle.
3. Per l'esecuzione locale, installare le librerie e avviare il codice dalla cartella in cui si trovano anche i CSV:
   ```bash
   python3 -m pip install -r requirements.txt
   python3 -m IPython analisi_sephora.py
   ```
   IPython permette di utilizzare `display()`, presente nel codice esportato da Colab.

I CSV non sono inclusi nel repository perché molto pesanti. Il sito presenta i risultati ottenuti dal notebook, ma non esegue Python. Per visualizzarlo è sufficiente aprire `index.html` in un browser.
