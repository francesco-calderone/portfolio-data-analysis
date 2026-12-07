# Il tiro da tre ha cambiato l'NBA? Analisi delle squadre 2000-01 / 2025-26

Analisi esplorativa e statistica di 26 stagioni di regular season NBA (776 squadre-stagione) per rispondere a una domanda:

> **Come è cambiata la quota di tiri da tre nell'NBA dal 2000 a oggi, e le squadre che ne tirano di più vincono di più?**

---

## Risultati in breve

1. **La quota di tiri da tre è più che raddoppiata**: dal **17,0%** dei tiri totali nel 2000-01 al **41,5%** nel 2025-26 (massimo: 42,1% nel 2024-25). La crescita è lenta fino al 2011-12 (22,6%), accelera fino al 2019-20 (38,4%) e poi si stabilizza intorno al 40%.
2. **La precisione da tre è fortemente e stabilmente associata alle vittorie.** Nello stesso anno e a parità di quota, +1 punto percentuale di precisione si associa a circa **+4,2 punti percentuali** di percentuale di vittorie (intervallo di confidenza al 95%: 3,7 / 4,7).
3. **L'associazione della quota con le vittorie è piccola e incerta.** La stima è +0,34 punti percentuali di vittorie per ogni punto percentuale di quota, ma con errori standard raggruppati per squadra l'intervallo di confidenza al 95% include lo zero (da -0,01 a +0,69 punti percentuali; p = 0,055).
4. **La correlazione quota-vittorie sembra calare** (media 0,30 nel 2000-01 / 2018-19, 0,13 nel 2019-20 / 2025-26), ma è un'osservazione esplorativa, non un risultato robusto (vedi *Limiti*).

![Quota di tiri da tre](figures/quota_tiri_da_tre.png)

![Correlazione per stagione](figures/correlazione_quota_vittorie.png)

![Precisione e vittorie 2025-26](figures/precisione_vs_vittorie_2025_26.png)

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
| `W_PCT` | Percentuale di vittorie |
| `FG3A`, `FGA` | Tiri da tre tentati e tiri totali tentati, a partita |
| `FG3_PCT` | **Precisione** al tiro da tre (quanti entrano) |
| `FG3A_SHARE` | **Quota** di tiri da tre sul totale: `FG3A / FGA` (calcolata) |
| `TS_PCT` | True shooting %: efficienza complessiva al tiro |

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
   - media di `FG3A_SHARE` per stagione;
   - correlazione di Pearson con `W_PCT` calcolata **dentro ogni stagione**, perché mescolare stagioni diverse confonderebbe il confronto (la quota media cambia molto nel tempo);
   - confronto tra quota, precisione (`FG3_PCT`) ed efficienza (`TS_PCT`) in due periodi;
   - regressione lineare `W_PCT ~ quota + precisione + effetti fissi di stagione`, con errori standard raggruppati per squadra;
   - modello con interazione quota × anno per verificare un cambiamento graduale dell'effetto;
   - controllo della dispersione della quota tra squadre nel tempo.

### Dettaglio dei risultati

**Correlazione media con la percentuale di vittorie**

| Variabile | 2000-01 / 2018-19 | 2019-20 / 2025-26 |
|---|---|---|
| Quota di tiri da tre | 0,30 | 0,13 |
| Precisione da tre | 0,50 | 0,64 |
| Efficienza complessiva (`TS_PCT`) | 0,71 | 0,73 |

**Regressione** (776 osservazioni, effetti fissi di stagione, errori standard raggruppati per `TEAM_ID`; coefficienti in unità di `W_PCT` per punto percentuale):

| Termine | Coefficiente | IC 95% | p |
|---|---|---|---|
| Quota di tiri da tre | 0,0034 | -0,0001 / 0,0069 | 0,055 |
| Precisione da tre | 0,0418 | 0,0369 / 0,0468 | < 0,001 |

R² del modello: 0,287.

**Interazione quota × anno:** coefficiente 0,00008 per anno (IC 95% -0,00027 / 0,00043; p = 0,66): nessuna evidenza di un cambiamento graduale dell'effetto della quota, ma l'intervallo è largo.

**Dispersione della quota tra squadre** (deviazione standard): 4,4 punti percentuali in media nel 2000-01 / 2018-19, 3,9 nel 2019-20 / 2025-26.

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
├── docs/
│   └── PLAYBOOK.md
├── requirements.txt
├── LICENSE
└── README.md
```

## Licenza

MIT (vedi `LICENSE`). La licenza riguarda il codice; i dati appartengono alla fonte originale.
