# Il tiro da tre ha cambiato l'NBA? Analisi delle squadre 2000-01 / 2025-26

Analisi esplorativa e statistica di 26 stagioni di regular season NBA (776 squadre-stagione) per rispondere a una domanda:

> **Come è cambiata la quota di tiri da tre nell'NBA dal 2000 a oggi, e le squadre che ne tirano di più vincono di più?**

---

## Risultati in breve

1. **La quota di tiri da tre è più che raddoppiata**: dal **17,0%** dei tiri totali nel 2000-01 al **41,5%** nel 2025-26 (massimo: 42,1% nel 2024-25). La crescita è lenta fino al 2011-12 (22,6%), accelera fino al 2019-20 (38,4%) e poi si stabilizza intorno al 40%.
2. **La precisione da tre è fortemente e stabilmente associata alle vittorie.** Nella stessa stagione e a parità di quota, +1 punto percentuale di precisione si associa a circa **+4,2 punti percentuali** di percentuale di vittorie (intervallo di confidenza al 95%: 3,7 / 4,7).
3. **L'associazione della quota con le vittorie è piccola e incerta.** La stima è +0,34 punti percentuali di vittorie per ogni punto percentuale di quota, ma con errori standard raggruppati per squadra l'intervallo di confidenza al 95% include lo zero (da -0,01 a +0,69 punti percentuali; p = 0,055).
4. **La correlazione quota-vittorie sembra calare** (media 0,30 nel 2000-01 / 2018-19, 0,13 nel 2019-20 / 2025-26), ma è un'osservazione esplorativa, non un risultato robusto (vedi *Limiti*).

Le prossime sezioni spiegano **come leggere** ogni grafico e ogni tabella: cosa c'è sugli assi, cosa rappresenta ogni punto o barra, cosa si può concludere e cosa no.

---

## Due parole da distinguere subito: quota e precisione

Sono due cose diverse e vanno tenute separate in tutto il progetto.

| | Cosa misura | Formula | Esempio |
|---|---|---|---|
| **Quota** (`FG3A_SHARE`) | *Quanto spesso* una squadra tira da tre: scelta di gioco | tiri da tre tentati / tiri totali tentati | 30 tiri da tre su 90 tiri totali → 30/90 = **33,3%** |
| **Precisione** (`FG3_PCT`) | *Quanto bene* tira da tre: abilità | tiri da tre segnati / tiri da tre tentati | 11 segnati su 30 tentati → 11/30 = **36,7%** |

Una squadra può tirare moltissimo da tre ed essere imprecisa, o tirare poco ed essere precisa. Il progetto chiede se cambiare la *scelta* (quota) si associa a più vittorie, e lo confronta con la *abilità* (precisione).

---

## Come leggere i grafici

### Grafico 1: la quota di tiri da tre nel tempo

![Quota di tiri da tre](figures/quota_tiri_da_tre.png)

- **Cosa mostra:** come è cambiata, stagione dopo stagione, la quota media di tiri da tre della lega.
- **Assi:** in orizzontale le 26 stagioni, dal 2000-01 al 2025-26; in verticale la quota di tiri da tre sul totale dei tiri.
- **Cosa rappresenta ogni punto:** la **media delle squadre** in quella stagione (29 squadre fino al 2003-04, 30 dopo). Ogni squadra pesa allo stesso modo, a prescindere da quanti tiri ha preso.
- **Come si legge:** più il punto è in alto, più in quella stagione le squadre hanno scelto di tirare da tre. La linea che li unisce mostra l'andamento.
- **Cosa si vede:** salita lenta da 17,0% (2000-01) a 22,6% (2011-12), salita rapida fino a 38,4% (2019-20), poi un plateau intorno al 40% (massimo 42,1% nel 2024-25, 41,5% nel 2025-26).
- **Attenzione:** il grafico descrive un cambiamento, non lo spiega. Non dice *perché* le squadre tirino di più da tre, né se questo le faccia vincere: per questo servono i grafici e le tabelle seguenti.

### Grafico 2: la correlazione quota-vittorie, stagione per stagione

![Correlazione per stagione](figures/correlazione_quota_vittorie.png)

- **Cosa mostra:** in ogni stagione, le squadre che tirano di più da tre hanno anche una percentuale di vittorie più alta?
- **Assi:** in orizzontale la stagione; in verticale la **correlazione di Pearson** (`r`), un numero tra -1 e +1.
- **Cosa rappresenta ogni barra:** una stagione. Per ottenerla si prendono le circa 30 squadre di *quella* stagione e si calcola la correlazione tra la loro quota e la loro `W_PCT`. Non si mescolano mai stagioni diverse, perché la quota media cambia molto nel tempo e confonderebbe il confronto.
- **Come si legge il valore di `r`:**
  - `r` vicino a **0**: nessun legame lineare (squadre con più o meno tiri da tre vincono più o meno allo stesso modo);
  - `r` **positivo**: chi tira di più da tre tende a vincere di più; più è vicino a +1, più il legame è forte;
  - `r` **negativo**: chi tira di più da tre tende a vincere di meno.
- **Le due linee orizzontali a ±0,36:** sono la soglia di significatività al 5% per circa 30 squadre. Una barra **dentro** la fascia tra -0,36 e +0,36 è compatibile con "nessun legame" (con così poche squadre il caso può produrre da solo valori di quella grandezza). Una barra **fuori** dalla fascia è difficile da attribuire al caso.
- **Cosa si vede:** la correlazione è in media 0,30 nelle 19 stagioni dal 2000-01 al 2018-19 e 0,13 nelle 7 stagioni dal 2019-20 al 2025-26.
- **Attenzione:** il punto di divisione tra i due periodi è stato scelto *dopo* aver guardato le barre, quindi il calo è un'osservazione esplorativa, non una conferma. Il test con interazione quota × anno (vedi Tabella 3) non mostra un cambiamento graduale. Inoltre una sola stagione ha circa 30 punti: ogni barra è molto rumorosa.

### Grafico 3: precisione e vittorie nel 2025-26

![Precisione e vittorie 2025-26](figures/precisione_vs_vittorie_2025_26.png)

- **Cosa mostra:** il legame tra *quanto bene* una squadra tira da tre e la sua percentuale di vittorie, nell'ultima stagione.
- **Assi:** in orizzontale la precisione da tre; in verticale la percentuale di vittorie (`W_PCT`).
- **Cosa rappresenta ogni punto:** **una squadra** nel 2025-26 (30 punti).
- **La linea e la fascia:** la linea è la retta che meglio riassume la nuvola di punti (regressione lineare semplice); la fascia chiara intorno è l'incertezza sulla posizione della retta.
- **Come si legge:** se la retta sale, le squadre più precise tendono a vincere di più. La *pendenza* dice quanto: una retta più ripida significa che un punto di precisione in più si associa a più vittorie. La *distanza dei punti dalla retta* dice quanto resta non spiegato: squadre sopra la retta vincono più di quanto la sola precisione farebbe prevedere (forse per la difesa o altro), squadre sotto vincono meno.
- **Attenzione:** è una sola stagione e non tiene conto della quota né di altre variabili. È un'illustrazione visiva del risultato della Tabella 2, che invece usa tutte le 776 squadre-stagione e confronta squadre della stessa stagione.

---

## Dati

- **Fonte:** statistiche ufficiali NBA (stats.nba.com), scaricate con la libreria Python [`nba_api`](https://github.com/swar/nba_api) il 7 dicembre 2026. I dati sono usati a scopo didattico; per altri usi verifica i termini d'uso della fonte.
- **Contenuto:** medie a partita di ogni squadra, regular season, dalla stagione 2000-01 alla 2025-26. Due tabelle: *Base* (tiri, punti, percentuali) e *Advanced* (rating, ritmo, efficienza).
- **Unità di analisi:** una riga = una squadra in una stagione. Chiave: `TEAM_ID` + `SEASON`. Le squadre si identificano con `TEAM_ID`, non con il nome, perché i nomi cambiano nel tempo.
- **Dimensioni:** 776 righe (29 squadre fino al 2003-04, 30 dal 2004-05).

### Variabili usate

| Variabile | Significato |
|---|---|
| `SEASON` | Stagione (es. `2024-25`) |
| `W_PCT` | Percentuale di vittorie (0 = nessuna vittoria, 1 = tutte) |
| `FG3A`, `FGA` | Tiri da tre tentati e tiri totali tentati, a partita |
| `FG3_PCT` | **Precisione** al tiro da tre (quanti entrano) |
| `FG3A_SHARE` | **Quota** di tiri da tre sul totale: `FG3A / FGA` (calcolata) |
| `TS_PCT` | True shooting %: efficienza complessiva al tiro, che conta tiri da due, da tre e tiri liberi |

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
3. **Esplorazione e analisi** (`03_esplorazione.ipynb`):
   - media di `FG3A_SHARE` per stagione (Grafico 1);
   - correlazione di Pearson con `W_PCT` calcolata **dentro ogni stagione** (Grafico 2 e Tabella 1);
   - confronto tra quota, precisione (`FG3_PCT`) ed efficienza (`TS_PCT`) in due periodi (Tabella 1);
   - regressione lineare `W_PCT ~ quota + precisione + effetti fissi di stagione`, con errori standard raggruppati per squadra (Tabella 2);
   - modello con interazione quota × anno per verificare un cambiamento graduale dell'effetto (Tabella 3);
   - controllo della dispersione della quota tra squadre nel tempo (Tabella 4);
   - grafico di dispersione per il 2025-26 (Grafico 3).

---

## Come leggere le tabelle

### Piccolo glossario

| Termine | Significato in parole semplici |
|---|---|
| **Correlazione (`r`)** | Misura da -1 a +1 di quanto due variabili si muovono insieme in modo lineare. 0 = nessun legame lineare. |
| **Punto percentuale (pp)** | Differenza tra due percentuali. Passare dal 35% al 36% è +1 pp (non +1%). |
| **Coefficiente** | Di quanto cambia in media `W_PCT` quando la variabile aumenta di 1 pp, tenendo ferme le altre variabili del modello. |
| **A parità di...** | Il coefficiente di una variabile confronta squadre uguali per tutte le altre variabili del modello. Il coefficiente della quota è calcolato *a parità di precisione*, e viceversa. |
| **Effetti fissi di stagione** | Ogni stagione ha il proprio livello di partenza: si confrontano squadre della stessa stagione, non squadre di anni diversi. |
| **Intervallo di confidenza al 95% (IC)** | Intervallo di valori plausibili per il coefficiente vero, dato il campione. Se contiene lo zero, i dati non escludono che l'effetto sia nullo. |
| **Valore p** | Probabilità di osservare un coefficiente così lontano da zero *se in realtà l'effetto fosse nullo*. Valori sotto 0,05 sono considerati "statisticamente significativi" per convenzione. Non misura quanto l'effetto sia grande né importante. |
| **Errori standard raggruppati per squadra** | Le righe della stessa squadra in stagioni diverse non sono indipendenti (una squadra ben gestita tende a restare forte). Tenerne conto allarga l'incertezza, evitando di sembrare più sicuri di quanto si sia. |
| **R²** | Quota della variabilità di `W_PCT` spiegata dal modello (0 = niente, 1 = tutto). |

### Tabella 1: correlazione media con la percentuale di vittorie

| Variabile | 2000-01 / 2018-19 | 2019-20 / 2025-26 |
|---|---|---|
| Quota di tiri da tre | 0,30 | 0,13 |
| Precisione da tre | 0,50 | 0,64 |
| Efficienza complessiva (`TS_PCT`) | 0,71 | 0,73 |

- **Cosa rappresenta ogni cella:** la **media delle correlazioni stagionali** (una per stagione, come nel Grafico 2) tra la variabile della riga e `W_PCT`. Le 19 stagioni del primo periodo e le 7 del secondo vengono mediate separatamente.
- **Come si legge:** più il numero è lontano da 0, più la variabile è legata alle vittorie. Come ordine di grandezza, elevando `r` al quadrato si ottiene la parte di variabilità di `W_PCT` condivisa con la variabile: 0,64 corrisponde a circa il 41%, 0,30 a circa il 9%, 0,13 a circa l'1,7%.
- **Cosa si vede:**
  - la **quota** è il legame più debole e scende da 0,30 a 0,13;
  - la **precisione** è più forte e sale da 0,50 a 0,64;
  - l'**efficienza complessiva** è la più alta e quasi costante.
- **Attenzione:**
  - `TS_PCT` e `FG3_PCT` sono vicine al risultato *per costruzione*: una squadra che segna in modo efficiente vince di più quasi per definizione. Misurano quanto bene si gioca, non una scelta tattica come la quota;
  - la divisione in due periodi è esplorativa (vedi *Limiti*);
  - sono correlazioni a coppie: non tengono ferme le altre variabili. Per questo c'è la Tabella 2.

### Tabella 2: regressione

Modello: `W_PCT ~ quota + precisione + effetti fissi di stagione`, 776 osservazioni, errori standard raggruppati per `TEAM_ID`. Quota e precisione sono espresse in punti percentuali; `W_PCT` va da 0 a 1.

| Termine | Coefficiente | IC 95% | p |
|---|---|---|---|
| Quota di tiri da tre | 0,0034 | -0,0001 / 0,0069 | 0,055 |
| Precisione da tre | 0,0418 | 0,0369 / 0,0468 | < 0,001 |

R² del modello: 0,287.

- **Come si legge una riga (esempio con la precisione):** +1 pp di precisione si associa a +0,0418 in `W_PCT`, cioè **+4,2 pp** di percentuale di vittorie. Su una stagione di 82 partite sono circa **3,4 vittorie in più**, confrontando squadre della stessa stagione e con la stessa quota. L'intervallo 0,0369 / 0,0468 esclude lo zero e il valore p è molto piccolo: la relazione è chiaramente diversa da zero.
- **Come si legge la riga della quota:** +1 pp di quota si associa a +0,0034, cioè **+0,34 pp** di percentuale di vittorie, circa 0,3 vittorie su 82, a parità di precisione. Ma l'intervallo (da -0,0001 a +0,0069, cioè da circa -0,01 a +0,69 pp) **contiene lo zero** e p = 0,055 è appena sopra la soglia convenzionale di 0,05. Quindi i dati non permettono di escludere che l'associazione sia nulla; sono compatibili sia con nessun effetto sia con un effetto piccolo positivo.
- **Come si legge R² = 0,287:** il modello spiega circa il 29% delle differenze di `W_PCT` tra squadre. Il restante 71% dipende da altro (difesa, ritmo, infortuni, qualità dell'avversario, fortuna), che il modello non contiene.
- **Perché i due coefficienti differiscono dalle correlazioni della Tabella 1:** là ogni variabile è considerata da sola; qui la quota è valutata *a parità di precisione*. Una squadra che tira molto da tre di solito tira anche meglio da tre: la regressione prova a separare le due cose.
- **Attenzione:** è un'associazione, non una causa. Non si può concludere "tirare di più da tre fa vincere di più" né "tirare di meno fa perdere".

### Tabella 3: interazione quota × anno

| Termine | Coefficiente per anno | IC 95% | p |
|---|---|---|---|
| Quota × anno | 0,00008 | -0,00027 / 0,00043 | 0,66 |

- **Cosa testa:** se il legame tra quota e vittorie cambia gradualmente nel tempo, senza scegliere un punto di divisione arbitrario. Il coefficiente dice di quanto cambia l'effetto della quota per ogni anno che passa (`anno` = anno di inizio stagione − 2000).
- **Come si legge:** l'intervallo contiene lo zero e p = 0,66, quindi **non c'è evidenza** di un cambiamento graduale. Non è però una dimostrazione che il legame sia stabile: l'intervallo è largo e il campione è piccolo.
- **Perché conta:** è il controllo che frena la lettura del Grafico 2. Il calo da 0,30 a 0,13 viene dal confronto tra due blocchi di anni scelti guardando i dati; questo test, che non richiede quella scelta, non lo conferma.

### Tabella 4: dispersione della quota tra squadre

| Periodo | Deviazione standard della quota (pp) |
|---|---|
| 2000-01 / 2018-19 | 4,4 |
| 2019-20 / 2025-26 | 3,9 |

- **Cosa misura:** quanto le squadre differiscono tra loro nella quota di tiri da tre nella stessa stagione, mediato nei due periodi.
- **Perché serve:** la correlazione dipende anche da quanto sono diverse le squadre. Se oggi quasi tutte tirano molte triple, le differenze tra squadre sono più piccole e `r` scende anche se il legame con le vittorie non cambia (formula: `r = coefficiente × dev. st. della quota / dev. st. di W_PCT`).
- **Come si legge:** la dispersione è calata solo da 4,4 a 3,9. A pendenza invariata la correlazione scenderebbe da 0,30 a circa 0,27 (0,30 × 3,9/4,4), non a 0,13. **Il calo della dispersione spiega quindi solo una piccola parte del calo osservato.**

---

## Conclusione

**Il tiro da tre ha cambiato l'NBA?** Nel modo di giocare sì: la quota di tiri da tre è passata dal 17,0% al 41,5%, più che raddoppiando in 25 anni.

**Le squadre che ne tirano di più vincono di più?** Sul legame con le vittorie la risposta è più sfumata:

- A parità di precisione, l'associazione tra quota e vittorie è piccola e i dati non escludono che sia nulla (IC 95% da -0,01 a +0,69 pp, p = 0,055).
- Conta molto di più *quanto bene* si tira: +1 pp di precisione si associa a circa +4,2 pp di vittorie, cioè circa 3,4 vittorie su 82.
- Tirare molto da tre, quindi, non basta: serve anche tirare bene.

**Cosa non si può dire:** questa è un'associazione, non una prova di causa. Il calo della correlazione negli ultimi anni (da 0,30 a 0,13) resta un'osservazione esplorativa, perché il test di interazione quota × anno non lo conferma. Il modello non include difesa, ritmo e infortuni, che possono spiegare buona parte delle vittorie.

---

## Limiti

- **Analisi osservazionale:** si misurano associazioni, non effetti causali. Le squadre forti potrebbero tirare di più da tre perché hanno ottimi tiratori, non viceversa.
- **Campione piccolo per stagione** (circa 30 squadre): le correlazioni di una singola stagione sono molto rumorose.
- **Punto di divisione scelto dopo aver visto i dati:** il confronto tra 2000-01 / 2018-19 e 2019-20 / 2025-26 è esplorativo. Il test con interazione quota × anno, che non richiede un taglio arbitrario, non mostra evidenza di cambiamento.
- **Il calo della dispersione spiega solo una piccola parte del calo della correlazione:** con pendenza costante la correlazione scenderebbe da 0,30 a circa 0,27, non a 0,13.
- **Precisione ed efficienza sono vicine al risultato per costruzione:** una squadra che segna in modo efficiente vince di più quasi per definizione. Misurano *quanto bene* si gioca, non una scelta tattica come la quota.
- **Modello semplice:** nessuna variabile su difesa, ritmo, infortuni, qualità dell'avversario. Relazione supposta lineare.
- **Stagioni anomale** (2011-12, 2012-13, 2019-20, 2020-21): incluse; si usano medie a partita e percentuale di vittorie, non totali. Non è stata ancora fatta l'analisi di robustezza senza di esse.

## Possibili sviluppi

- Ripetere l'analisi escludendo le stagioni anomale (in particolare 2019-20).
- Aggiungere variabili di difesa e ritmo (`DEF_RATING`, `PACE`) al modello.
- Verificare linearità e omoschedasticità dei residui.
- Passare a dati a livello di singola partita o di singolo giocatore.

---

## Come riprodurre l'analisi

Su Windows (Prompt dei comandi):

```
git clone https://github.com/francesco-calderone/portfolio-data-analysis.git
cd portfolio-data-analysis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Poi apri i notebook nell'ordine `01`, `02`, `03` con Jupyter o VS Code, usando il kernel dell'ambiente `.venv`. Il notebook 01 richiede connessione a internet e circa un minuto; i CSV già presenti in `data/` permettono di saltarlo.

Testato con Python 3.12.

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
