# LearnC

[English](README.md) | **Italiano**

<img src="docs/img/book-cover.jpg" width="180" align="right" alt="Copertina dell'ebook Learn C Games Programming for Beginners di David Bolton">

Codice sorgente e risorse dell'ebook [Learn C Games Programming for Beginners](https://www.amazon.co.uk/Learn-C-Games-Programming-Beginners-ebook/dp/B07MZG5H29/ref=sr_1_3?s=digital-text&ie=UTF8&qid=1548195742&sr=1-3&keywords=learn+c+programming) di David H. Bolton, che insegna il C costruendo passo passo un gioco tipo Asteroids con SDL2.

Il codice è di David H. Bolton, con licenza MIT (file `LICENSE`); questo repository è una copia di [David-H-Bolton/LearnC](https://github.com/David-H-Bolton/LearnC). La copertina è una piccola riproduzione, mostrata solo per identificare l'ebook; appartiene al suo autore.

![Il gioco cresce un capitolo alla volta](docs/img/capitoli.png)

## Il gioco in esecuzione

Schermate riprese il 30 dicembre 2026 dalle finestre dei programmi compilati dagli archivi (vedi [Prove](#prove)).

<table>
<tr>
<td align="center"><img src="docs/img/ch48-high-scores.jpg" width="400" alt="Classifica dei punteggi in rosso su un cielo stellato, con la riga Press space to start"><br>Capitolo 48: la classifica dei punteggi mostrata all'avvio</td>
<td align="center"><img src="docs/img/ch48-gameplay.jpg" width="400" alt="L'astronave del giocatore in mezzo a piccoli asteroidi, con una nave aliena in alto a destra"><br>Capitolo 48: l'astronave tra gli asteroidi e una nave aliena</td>
</tr>
<tr>
<td align="center"><img src="docs/img/ch48-explosion.jpg" width="400" alt="L'astronave del giocatore, asteroidi e un'esplosione"><br>Capitolo 48: un'esplosione</td>
<td align="center"><img src="docs/img/ch48-debug-view.jpg" width="400" alt="Astronave, nave aliena e asteroidi incorniciati da riquadri rossi con coordinate e velocità"><br>Capitolo 48: vista di debug (tasto Tab)</td>
</tr>
<tr>
<td align="center"><img src="docs/img/ch36-asteroids.jpg" width="400" alt="L'astronave del giocatore tra asteroidi di varie misure, con le tre vite e il punteggio in basso a sinistra"><br>Capitolo 36: asteroidi, vite e punteggio</td>
<td align="center"><img src="docs/img/ch27-random-rectangles.png" width="400" alt="Finestra riempita di rettangoli colorati"><br>Capitolo 27: rettangoli casuali</td>
</tr>
</table>

## Cosa contiene

Tutto il materiale è in archivi zip.

| Archivio | Contenuto |
| --- | --- |
| `Examples.zip` | 26 piccoli programmi in C della prima parte del libro: variabili, cicli, puntatori, funzioni |
| `asteroids_ch27.zip` … `asteroids_ch48.zip` | Il gioco com'è alla fine di ciascun capitolo (14 archivi) |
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

Negli archivi fino al capitolo 46 il sorgente principale è numerato, da `asteroids1.c` (capitolo 27) ad `asteroids13.c` (capitolo 46); nel capitolo 48 è `asteroids.c`. Gli archivi dei capitoli da 27 a 31 contengono anche un secondo file di nome `asteroids.c`, che il progetto non compila.

Dal capitolo 29 gli archivi contengono anche `lib.c` (registro degli errori e numeri casuali) e `levels.c` (definizione dei livelli).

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
3. Nelle proprietà del progetto indicare le cartelle delle intestazioni e delle librerie di SDL2 installate sul proprio computer: i progetti puntano a `d:\sdl2\include` e `d:\sdl2\lib`.
4. Compilare e avviare.

I progetti sono per gli strumenti v141 (Visual Studio 2017): con una versione più recente Visual Studio propone di aggiornarli.

I sorgenti del gioco sono salvati in UTF-16: alcuni editor e strumenti da riga di comando li mostrano male se non riconoscono la codifica.

## Prove

Il 29 dicembre 2026 gli archivi sono stati estratti in una cartella temporanea e le loro soluzioni di Visual Studio sono state compilate con MSBuild di Visual Studio 2026 (Debug, x86). Alcune impostazioni sono state sostituite dalla riga di comando, perché sul computer usato non ci sono il toolset v141, le versioni del Windows SDK richieste dai progetti e la cartella `d:\sdl2`: al loro posto sono stati usati il toolset v143 (MSVC 14.44) e il Windows SDK installato, con le intestazioni e le librerie x86 dei pacchetti di sviluppo ufficiali di SDL2 2.28.5 e SDL2_mixer 2.6.3. SDL2_image su quel computer non è installato, quindi la sua intestazione e la sua libreria x86 sono state prese dalla cartella `External` del repository gameprogcpp_code (SDL2_image 2.0.0). Gli archivi non sono stati modificati.

- Il gioco si compila e si collega senza errori in 13 dei suoi 14 archivi (capitoli 27, 28, 30, 31, da 34 a 37, 42, 44, 45, 46 e 48), e così `genmask_ch38`.
- `asteroids_ch29` non si compila: il suo progetto elenca solo `hr_time.c`, quindi al collegamento manca `main`. I suoi quattro sorgenti si compilano a mano, ma non si collegano tra loro, perché `asteroids3.c` e `lib.c` definiscono entrambi `errorCount`, `Random`, `LogError` e `LogError2`.
- Il progetto in `Examples.zip` compila solo `decnot.c`. I 26 sorgenti di esempio sono stati compilati anche uno per uno con lo stesso compilatore: 24 si compilano; `HelloWorld.c` no (il `\n` è scritto fuori dalla stringa) e nemmeno `scope.c` (usa variabili fuori dal loro ambito).

Il 30 dicembre 2026 quattro dei programmi compilati il giorno prima sono stati avviati (capitoli 27, 30, 36 e 48), ciascuno dalla cartella del suo progetto estratto, e le schermate qui sopra sono state riprese dalle loro finestre.

- I capitoli 27, 30 e 36 partono con le DLL presenti nella cartella `Debug` del loro archivio. Il capitolo 27 riempie la finestra di rettangoli casuali; i capitoli 30 e 36 mostrano l'astronave sul cielo stellato, e il tasto A aggiunge asteroidi.
- Il programma del capitolo 48 compilato il 29 dicembre non parte con le DLL del suo archivio (errore 0xC0000139, punto di ingresso non trovato), perché è stato collegato con le versioni più recenti SDL2 2.28.5 e SDL2_mixer 2.6.3; parte dopo aver sostituito `SDL2.dll` e `SDL2_mixer.dll` con le DLL x86 di quelle versioni. Mostra la classifica dei punteggi, la barra spaziatrice avvia la partita, asteroidi e navi aliene si muovono, le esplosioni vengono disegnate e Tab attiva la vista di debug.

L'audio non è stato verificato (SDL è stato avviato con il driver audio fittizio). Gli altri programmi compilati e gli eseguibili già compilati contenuti negli archivi non sono stati eseguiti. La tabella dei capitoli è ricavata dal confronto delle funzioni presenti nei sorgenti di ciascun archivio; i comandi vengono dalle definizioni dei tasti in `asteroids.c` del capitolo 48.
