# LearnC

Codice sorgente e risorse dell'ebook [Learn C Games Programming for Beginners](https://www.amazon.co.uk/Learn-C-Games-Programming-Beginners-ebook/dp/B07MZG5H29/ref=sr_1_3?s=digital-text&ie=UTF8&qid=1548195742&sr=1-3&keywords=learn+c+programming) di David H. Bolton, che insegna il C costruendo passo passo un gioco tipo Asteroids con SDL2.

Il codice è di David H. Bolton, con licenza MIT (file `LICENSE`); questo repository ne è una copia.

![Il gioco cresce un capitolo alla volta](docs/img/capitoli.png)

## Cosa contiene

Tutto il materiale è in archivi zip.

| Archivio | Contenuto |
| --- | --- |
| `Examples.zip` | 26 piccoli programmi in C della prima parte del libro: variabili, cicli, puntatori, funzioni |
| `asteroids_ch27.zip` … `asteroids_ch48.zip` | Il gioco com'è alla fine di ciascun capitolo |
| `genmask_ch38.zip` | Programma che genera le maschere usate per le collisioni |
| `graphics.zip` | Immagini: asteroidi in quattro misure, astronave, nave aliena, proiettile, esplosioni |
| `sounds.zip` | Suoni: cannone, due esplosioni, motore |

Ogni archivio del gioco è un progetto di Visual Studio (`asteroids.sln`) con i sorgenti in C, le immagini e, nella cartella `Debug`, l'eseguibile già compilato con le DLL di SDL2.

## Il gioco capitolo per capitolo

| Archivio | Cosa aggiunge | Righe del sorgente principale |
| --- | --- | --- |
| `asteroids_ch27` | Finestra SDL, ciclo di gioco, rettangoli casuali | 132 |
| `asteroids_ch28` | Caricamento delle immagini, testo sullo schermo, eventi | 228 |
| `asteroids_ch29` | Astronave del giocatore: rotazione e spinta | 355 |
| `asteroids_ch30` | Asteroidi in movimento | 512 |
| `asteroids_ch31` | Proiettili | 638 |
| `asteroids_ch34` | Stesso gioco con il codice ripulito | 619 |
| `asteroids_ch35` | Pausa, salto, punteggio e vite | 694 |
| `asteroids_ch36` | Esplosioni; gli asteroidi colpiti si distruggono | 839 |
| `asteroids_ch37` | Suoni | 892 |
| `asteroids_ch42` | Collisioni: schermo diviso in celle e confronto delle maschere | 1251 |
| `asteroids_ch44` | Controllo dello spazio libero, vista di debug delle celle | 1306 |
| `asteroids_ch45` | Scritte temporanee sullo schermo | 1376 |
| `asteroids_ch46` | Livelli | 1499 |
| `asteroids_ch48` | Gioco completo: navi aliene, scudo, classifica dei punteggi | 2185 |

Dal capitolo 29 il progetto comprende anche `lib.c` (registro degli errori e numeri casuali) e `levels.c` (definizione dei livelli).

## Comandi del gioco completo

| Tasto | Azione |
| --- | --- |
| Q, W | Ruota in senso antiorario, orario |
| Ctrl sinistro | Spinta |
| Spazio | Spara |
| S | Scudo |
| J | Salto |
| B | Bomba |
| Pausa | Pausa |
| Esc | Esce |
| A | Aggiunge un asteroide |
| Tab | Vista di debug |

## Compilare

Servono Visual Studio con gli strumenti per C++ e le librerie di sviluppo di SDL2, SDL2_image e SDL2_mixer.

1. Estrarre l'archivio del capitolo.
2. Aprire `asteroids/asteroids.sln`.
3. Nelle proprietà del progetto indicare le cartelle delle intestazioni e delle librerie di SDL2 installate sul proprio computer.
4. Compilare e avviare.

I sorgenti del gioco sono salvati in UTF-16: alcuni editor e strumenti da riga di comando li mostrano male se non riconoscono la codifica.

## Prove

Il codice non è stato compilato né eseguito per scrivere questa documentazione: sul computer usato mancano le librerie di sviluppo di SDL2, e gli eseguibili già compilati contenuti negli archivi non sono stati avviati. La tabella dei capitoli è ricavata dal confronto delle funzioni presenti nei sorgenti di ciascun archivio; i comandi vengono dalle definizioni dei tasti in `asteroids.c` del capitolo 48.
