# Target Maturity ETF Planner

Analisi dei **bond ETF a scadenza fissa (target maturity)**: scraper dei rendimenti e simulazione di un piano di accumulo per comprare un'auto.
Il versamento mensile è diviso tra conto deposito e una scala di ETF con scadenze diverse; i rendimenti vengono scaricati dai siti degli emittenti.

Online: https://bond-etf.federicogamberini.it/

## Cosa fa

1. **Scraper** (`src/main.py`): legge i siti degli emittenti (Amundi, DWS Xtrackers, iShares iBonds, Invesco BulletShares, BNP Paribas Easy), estrae rendimento a scadenza (YTM), TER, cedola e scadenza, e li aggiunge allo storico `data/yield_etf.csv`.
2. **Foglio riepilogo**: da quello storico costruisce `data/rendimenti_etf.xlsx` con l'ultimo dato di ogni ETF, lordo e netto di TER e tasse (12,5% titoli di Stato, 26% corporate).
3. **Pagina** (`public/`): cruscotto con curva per scadenza, migliore per ogni anno, classifica e andamento, letti da `public/dati.json`.
4. **Notebook** (`notebooks/`): legge il foglio e confronta piani diversi.

## Il notebook

Piano di esempio: €210/mese per 14 mensilità, diviso in conto deposito + 3 ETF con scadenze diverse (2029, 2031, 2033).

- alla prima scadenza il capitale viene reinvestito in un altro ETF; alle altre va sul conto deposito;
- **panorami**: le scadenze si spostano di ±1 anno e il tasso del conto deposito varia tra 1% e 2%;
- risultato: valore finale, XIRR, perdita stimata se i tassi salgono dell'1%, distanza dall'obiettivo.

Parametri all'inizio del notebook, tra cui `PROVENTI`: `("Acc",)`, `("Dist",)` o entrambi.

**Limiti**: il rendimento usato è lo YTM del giorno di estrazione, non una promessa. Gli ETF a distribuzione sono modellati come se la cedola fosse reinvestita allo stesso rendimento. Il rischio tassi è approssimato con la durata pari agli anni residui.

## Struttura

```
src/
  job.py             job schedulato: lancia main.py, rigenera dati.json, commit e push
  main.py            punto di ingresso dello scraper
  scripts/           scraper, esportazione xlsx e json, costanti e config.toml (URL, aliquote)
public/              sito pubblicato: index.html, dati.json (generato), font/, img/, progetto.json (scheda)
vercel.json          Vercel pubblica solo public/, senza build né installazione
notebooks/           analisi e simulazione
data/                storico csv e xlsx generati (i log non sono versionati)
```

## Uso

```
pip install -r requirements.txt
playwright install chromium

python src/main.py            # scarica, aggiorna lo storico e il foglio
python src/main.py --foglio   # ricostruisce solo il foglio dallo storico
```

Poi apri il notebook in `notebooks/`. Gli URL e le aliquote si cambiano in `src/scripts/config.toml`.

Eseguito con `pythonw` (ad esempio da Utilità di pianificazione di Windows) il log va in `data/logs/yield_scraper.log`.

## Pubblicazione

Su Vercel: importa il repository GitHub e lascia le impostazioni proposte, le legge da `vercel.json`. Lo scraper gira sul PC, non su Vercel: ogni giorno `src/job.py` fa push dei dati su `main` e Vercel ripubblica la pagina.

Anteprima locale: `python -m http.server -d public`, poi http://localhost:8000.

## Avvertenza

Strumento personale a scopo di studio: non è consulenza finanziaria. I dati vengono da siti pubblici e il formato delle pagine può cambiare, rompendo lo scraper.
