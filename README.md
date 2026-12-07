# Il tiro da tre ha cambiato l'NBA?

Analisi di 26 stagioni di regular season NBA (2000-01 / 2025-26, 776 squadre-stagione) sul rapporto tra quota di tiri da tre e percentuale di vittorie.

> **Domanda di ricerca:** come è cambiata la quota di tiri da tre nell'NBA dal 2000 a oggi, e le squadre che ne tirano di più vincono di più?

## Risultati principali

1. **La quota di tiri da tre è più che raddoppiata**, dal 17,0% dei tiri totali nel 2000-01 al 41,5% nel 2025-26 (massimo 42,1% nel 2024-25). La crescita è lenta fino al 2011-12 (22,6%), rapida fino al 2019-20 (38,4%), poi stabile intorno al 40%.
2. **La precisione da tre è fortemente associata alle vittorie.** A parità di quota e nella stessa stagione, +1 punto percentuale (pp) di precisione corrisponde a circa +4,2 pp di percentuale di vittorie (IC 95%: 3,7 / 4,7).
3. **L'associazione della quota con le vittorie è piccola e incerta.** La stima è +0,34 pp di vittorie per ogni pp di quota; con errori standard raggruppati per squadra l'IC 95% include lo zero (da -0,01 a +0,69 pp; p = 0,055).
4. **La correlazione quota-vittorie appare in calo** (media 0,30 nel 2000-01 / 2018-19, 0,13 nel 2019-20 / 2025-26). L'osservazione è esplorativa e non è confermata dal test di interazione quota × anno.

---

## Dati

- **Fonte:** statistiche ufficiali NBA (stats.nba.com), scaricate con la libreria [`nba_api`](https://github.com/swar/nba_api) il 7 dicembre 2026. Uso didattico; per altri usi verificare i termini della fonte.
- **Contenuto:** medie a partita per squadra, regular season 2000-01 / 2025-26. Due tabelle: *Base* (tiri, punti, percentuali) e *Advanced* (rating, ritmo, efficienza).
- **Unità di analisi:** una riga = una squadra in una stagione, identificata da `TEAM_ID` + `SEASON`. Le squadre si identificano con `TEAM_ID` e non con il nome, che cambia nel tempo.
- **Dimensioni:** 776 righe (29 squadre fino al 2003-04, 30 dal 2004-05).

### Variabili

| Variabile | Definizione |
|---|---|
| `SEASON` | Stagione (es. `2024-25`) |
| `W_PCT` | Percentuale di vittorie (0-1) |
| `FGA`, `FG3A` | Tiri totali e tiri da tre tentati, a partita |
| `FG3A_SHARE` | **Quota** di tiri da tre: `FG3A / FGA` (calcolata). Misura la scelta di gioco |
| `FG3_PCT` | **Precisione** al tiro da tre: tiri da tre segnati / tentati. Misura l'abilità |
| `TS_PCT` | True shooting %: efficienza complessiva al tiro (tiri da due, da tre, tiri liberi) |

Quota e precisione sono espresse in punti percentuali (pp) nei modelli. Una differenza di 1 pp equivale, ad esempio, al passaggio dal 35% al 36%.

---

## Metodo

1. **Download** (`01_download_dati.ipynb`): 26 stagioni × 2 tabelle tramite `nba_api`, salvate in `data/`.
2. **Controllo qualità e unione** (`02_controllo_dati.ipynb`):
   - nessun valore mancante, nessun duplicato per `TEAM_ID` + `SEASON`;
   - `W + L = GP` in tutte le righe;
   - numero di squadre per stagione coerente con la storia della lega;
   - stagioni con meno di 82 partite individuate e spiegate: 2011-12 (66, serrata), 2012-13 (una partita cancellata, 81 per due squadre), 2019-20 (64-75, pandemia), 2020-21 (72, pandemia);
   - unione delle due tabelle con `merge(..., validate="one_to_one")`;
   - nuove variabili `FG3A_SHARE` e `FG2A`;
   - output: `data/nba_teams_clean.csv` (776 righe, 31 colonne).
3. **Analisi** (`03_esplorazione.ipynb`):
   - **Andamento della quota:** media di `FG3A_SHARE` per stagione.
   - **Correlazione:** coefficiente di Pearson tra variabile e `W_PCT`, calcolato **separatamente in ogni stagione**, perché la quota media cambia nel tempo e mescolare le stagioni confonderebbe il confronto. Con circa 30 squadre per stagione, la soglia di significatività al 5% è |r| ≈ 0,36.
   - **Regressione:** `W_PCT ~ quota + precisione + effetti fissi di stagione` (OLS, `statsmodels`). Gli effetti fissi di stagione confrontano squadre della stessa stagione. Gli errori standard sono raggruppati per `TEAM_ID`, perché le osservazioni della stessa squadra non sono indipendenti.
   - **Interazione:** termine quota × anno per verificare un cambiamento graduale dell'effetto, senza un punto di divisione arbitrario.
   - **Dispersione:** deviazione standard della quota tra squadre, per valutare quanto il calo della correlazione dipenda da una minore variabilità.

---

## Risultati

### Evoluzione della quota di tiri da tre

![Quota di tiri da tre](figures/quota_tiri_da_tre.png)

*Figura 1. Quota media di tiri da tre sul totale dei tiri, per stagione, 2000-01 / 2025-26.*

La Figura 1 riporta sull'asse orizzontale le 26 stagioni e sull'asse verticale la quota di tiri da tre. Ogni punto è la media semplice delle squadre di quella stagione (29 fino al 2003-04, 30 in seguito): ogni squadra pesa quindi allo stesso modo, indipendentemente dal numero di tiri tentati. La quota sale dal 17,0% del 2000-01 al 22,6% del 2011-12, cresce poi più rapidamente fino al 38,4% del 2019-20 e si stabilizza intorno al 40%, con un massimo del 42,1% nel 2024-25. Il grafico descrive il cambiamento ma non ne indica le cause, né dice se sia associato ai risultati; a questo scopo servono le analisi seguenti.

### Quota di tiri da tre e vittorie, stagione per stagione

![Correlazione per stagione](figures/correlazione_quota_vittorie.png)

*Figura 2. Correlazione di Pearson tra quota di tiri da tre e `W_PCT`, calcolata separatamente in ogni stagione (n ≈ 30 squadre). Le linee orizzontali a ±0,36 indicano la soglia di significatività al 5%.*

La Figura 2 riporta, per ciascuna stagione, il coefficiente di correlazione di Pearson tra quota di tiri da tre e percentuale di vittorie. Ogni barra è calcolata soltanto sulle circa 30 squadre di quella stagione. Il coefficiente assume valori tra -1 e +1: un valore positivo indica che le squadre con una quota maggiore tendono ad avere più vittorie, un valore negativo il contrario, un valore prossimo a zero indica l'assenza di una relazione lineare. Con circa 30 osservazioni, una correlazione compresa tra -0,36 e +0,36 (le due linee orizzontali) non è distinguibile da zero al livello di significatività del 5%; le barre che restano in questa fascia sono quindi compatibili con il caso.

La correlazione media è 0,30 nelle 19 stagioni dal 2000-01 al 2018-19 e 0,13 nelle 7 stagioni dal 2019-20 al 2025-26 (Tabella 1). Il punto di divisione tra i due periodi è stato fissato dopo aver osservato il grafico, per cui il confronto va considerato esplorativo.

**Tabella 1. Correlazione media con `W_PCT`** (media delle correlazioni stagionali)

| Variabile | 2000-01 / 2018-19 | 2019-20 / 2025-26 |
|---|---|---|
| Quota di tiri da tre | 0,30 | 0,13 |
| Precisione da tre | 0,50 | 0,64 |
| Efficienza complessiva (`TS_PCT`) | 0,71 | 0,73 |

La Tabella 1 confronta tre variabili. Più il valore è lontano da zero, più la variabile è associata alle vittorie; elevato al quadrato, fornisce un'indicazione approssimativa della quota di variabilità condivisa con `W_PCT` (circa il 41% per 0,64, il 9% per 0,30, meno del 2% per 0,13). La quota è la variabile meno associata alle vittorie e il legame si indebolisce nel secondo periodo, mentre precisione ed efficienza risultano più associate e stabili o in aumento. Precisione ed efficienza sono tuttavia vicine al risultato per costruzione, poiché una squadra che segna in modo efficiente vince di più quasi per definizione: misurano la qualità del gioco, non una scelta tattica come la quota. Si tratta inoltre di correlazioni a coppie, che non tengono conto delle altre variabili; il modello di regressione che segue ne tiene conto.

### Regressione

**Tabella 2. `W_PCT ~ quota + precisione + effetti fissi di stagione`** (n = 776; errori standard raggruppati per `TEAM_ID`; R² = 0,287)

| Termine | Coefficiente | IC 95% | p |
|---|---|---|---|
| Quota di tiri da tre | 0,0034 | -0,0001 / 0,0069 | 0,055 |
| Precisione da tre | 0,0418 | 0,0369 / 0,0468 | < 0,001 |

La Tabella 2 riporta i coefficienti del modello. Ciascun coefficiente indica di quanto varia in media la percentuale di vittorie (`W_PCT`, compresa tra 0 e 1) per un aumento di un punto percentuale della variabile, a parità dell'altra variabile e della stagione. L'intervallo di confidenza (IC) al 95% comprende i valori del coefficiente compatibili con i dati: se contiene lo zero, i dati non escludono l'assenza di associazione. Il valore p è la probabilità di osservare un coefficiente così distante da zero nel caso in cui l'effetto reale fosse nullo; non misura l'ampiezza dell'effetto.

Per la precisione, un aumento di 1 pp si associa a un incremento di 0,0418 di `W_PCT`, pari a 4,2 pp di vittorie e a circa 3,4 vittorie su 82 partite; l'intervallo di confidenza esclude lo zero. Per la quota, un aumento di 1 pp si associa a un incremento di 0,0034, pari a 0,34 pp di vittorie e a circa 0,3 vittorie su 82 partite; l'intervallo (da circa -0,01 a +0,69 pp) include lo zero e il valore p, 0,055, è di poco superiore alla soglia convenzionale del 5%. I dati sono quindi compatibili sia con un effetto nullo sia con un effetto positivo di piccola entità.

L'R² di 0,287 indica che il modello spiega circa il 29% della variabilità di `W_PCT` tra le squadre; il resto dipende da fattori non inclusi, come difesa, ritmo, infortuni e casualità. I coefficienti non coincidono con le correlazioni della Tabella 1 perché qui ciascuna variabile è valutata a parità dell'altra: le squadre che tirano molto da tre tendono anche a tirare meglio, e il modello separa i due contributi.

![Precisione e vittorie 2025-26](figures/precisione_vs_vittorie_2025_26.png)

*Figura 3. Precisione da tre e percentuale di vittorie, stagione 2025-26 (un punto per squadra). Retta di regressione lineare semplice con intervallo di confidenza al 95%.*

La Figura 3 illustra la relazione per la sola stagione 2025-26: sull'asse orizzontale la precisione da tre, su quello verticale la percentuale di vittorie, con un punto per ciascuna delle 30 squadre. La retta riassume l'andamento medio e la fascia attorno ad essa rappresenta l'incertezza sulla sua posizione. La pendenza positiva indica che le squadre più precise tendono a vincere di più. La distanza dei punti dalla retta indica la parte di vittorie non spiegata dalla sola precisione: le squadre sopra la retta vincono più di quanto ci si attenderebbe, quelle sotto meno. La figura ha valore illustrativo, perché considera una sola stagione e non controlla per la quota; la stima complessiva è quella della Tabella 2.

### Cambiamento nel tempo dell'effetto della quota

**Tabella 3. Interazione quota × anno** (anno = anno di inizio stagione − 2000)

| Termine | Coefficiente per anno | IC 95% | p |
|---|---|---|---|
| Quota × anno | 0,00008 | -0,00027 / 0,00043 | 0,66 |

Il termine di interazione misura di quanto cambia, per ogni anno, l'associazione tra quota e vittorie, senza richiedere un punto di divisione scelto a posteriori. L'intervallo di confidenza include lo zero e il valore p è 0,66: non emerge evidenza di un cambiamento graduale. L'ampiezza dell'intervallo non consente tuttavia di affermare che l'associazione sia stabile.

### Dispersione della quota tra squadre

**Tabella 4. Deviazione standard della quota tra squadre** (media per periodo)

| Periodo | Dev. standard (pp) |
|---|---|
| 2000-01 / 2018-19 | 4,4 |
| 2019-20 / 2025-26 | 3,9 |

La correlazione dipende anche da quanto le squadre differiscono tra loro nella variabile considerata: a parità di pendenza, `r = β · s_x / s_y`, dove `s_x` e `s_y` sono le deviazioni standard di quota e `W_PCT`. Se oggi le squadre sono più simili nella quota, la correlazione può diminuire anche senza che cambi il legame con le vittorie. La dispersione è scesa da 4,4 a 3,9 pp: con pendenza costante, la correlazione passerebbe da 0,30 a circa 0,27 e non a 0,13. La minore dispersione spiega quindi solo una piccola parte del calo osservato.

---

## Conclusione

**Il tiro da tre ha cambiato l'NBA?** Nel modo di giocare sì: la quota di tiri da tre è passata dal 17,0% al 41,5% in 25 anni.

**Le squadre che ne tirano di più vincono di più?** Non in modo chiaro:

- a parità di precisione l'associazione tra quota e vittorie è piccola e non si può escludere che sia nulla (IC 95% da -0,01 a +0,69 pp; p = 0,055);
- conta molto di più *quanto bene* si tira: +1 pp di precisione si associa a circa +4,2 pp di vittorie.

Tirare molto da tre, quindi, non basta: serve anche tirare bene. Si tratta di un'associazione, non di una prova di causa. Il calo della correlazione negli ultimi anni (da 0,30 a 0,13) resta un'osservazione esplorativa, non confermata dal test di interazione.

---

## Limiti

- **Analisi osservazionale:** si misurano associazioni, non effetti causali. Le squadre forti potrebbero tirare di più da tre perché hanno ottimi tiratori, non viceversa.
- **Campione ridotto per stagione** (circa 30 squadre): le correlazioni stagionali sono rumorose.
- **Punto di divisione scelto dopo aver osservato i dati:** il confronto tra i due periodi è esplorativo; l'interazione quota × anno non richiede un taglio arbitrario e non mostra evidenza di cambiamento.
- **Precisione ed efficienza sono vicine al risultato per costruzione:** misurano la qualità del gioco, non una scelta tattica.
- **Modello semplice:** nessuna variabile su difesa, ritmo, infortuni, qualità dell'avversario; relazione supposta lineare.
- **Stagioni anomale** (2011-12, 2012-13, 2019-20, 2020-21): incluse, usando medie a partita e percentuali. L'analisi di robustezza senza di esse non è ancora stata eseguita.

## Possibili sviluppi

- Ripetere l'analisi escludendo le stagioni anomale (in particolare 2019-20).
- Aggiungere variabili di difesa e ritmo (`DEF_RATING`, `PACE`) al modello.
- Verificare linearità e omoschedasticità dei residui.
- Passare a dati a livello di singola partita o di singolo giocatore.

---

## Riproducibilità

Su Windows (Prompt dei comandi):

```
git clone https://github.com/francesco-calderone/portfolio-data-analysis.git
cd portfolio-data-analysis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Aprire i notebook nell'ordine `01`, `02`, `03` con Jupyter o VS Code, usando il kernel dell'ambiente `.venv`. Il notebook 01 richiede connessione a internet e circa un minuto; i CSV già presenti in `data/` permettono di saltarlo. Testato con Python 3.12.

## Struttura del repository

```
portfolio-data-analysis/
├── data/
│   ├── team_base_2000_2025.csv
│   ├── team_advanced_2000_2025.csv
│   └── nba_teams_clean.csv
├── notebooks/
│   ├── 01_download_dati.ipynb
│   ├── 02_controllo_dati.ipynb
│   └── 03_esplorazione.ipynb
├── figures/
│   ├── quota_tiri_da_tre.png
│   ├── correlazione_quota_vittorie.png
│   └── precisione_vs_vittorie_2025_26.png
├── requirements.txt
├── LICENSE
└── README.md
```

## Licenza

MIT (vedi `LICENSE`). La licenza riguarda il codice; i dati appartengono alla fonte originale.
