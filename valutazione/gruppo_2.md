# Gruppo 2

**Voto progetto (somma 4 task):** 26.54

## Punteggi Task 1
Criteri di valutazione:
- Business model: 2 %
- Stakeholders: 1 %
- Context diagram: 9 %
- Interfaces: 7 %
- Personas: 2 %
- Stories: 2 %
- Functional requirements (FR): 15 %
- Non‐functional requirements (NFR): 10 %
- Use cases: 10 %
- UCD (User–Centered Design): 10 %
- Glossario: 10 %
- System design: 5 %
- Deployment diagram: 5 %
- Estimate by size: 3 %
- Product decomposition: 3 %
- Activity decomposition: 3 %
- Summary: 1 %
- Timesheet: 2 %

|   Gruppo |   Business model |   Stakeholders |   Context diagram |   Interfaces |   Personas |   Stories |   FR |   NFR |   Use cases |   UCD |   Glossario |   System design |   Deployment diagram |   est by size |   product decomposition |   activity decomposition |   summary |   timesheet | 8   |   punti |
|---------:|-----------------:|---------------:|------------------:|-------------:|-----------:|----------:|-----:|------:|------------:|------:|------------:|----------------:|---------------------:|--------------:|------------------------:|-------------------------:|----------:|------------:|:----|--------:|
|        2 |              100 |            100 |                75 |            0 |          0 |         0 |   50 |    90 |          25 |    75 |          25 |              25 |                   50 |           100 |                     100 |                       50 |        90 |         100 |     |    4.23 |

## Commenti Task 1
|   Gruppo | Commento Business model   | Commento Stakeholders   | Commento Context diagram                                                                                                                                 | Commento Interfaces   | Commento Personas   | Commento Stories   | Commento FR                                                    | Commento NFR                                         | Commento Use cases                                                                                                                                                                           | Commento UCD                                                                                 | Commento Glossario                                                                                                        | Commento System design                                      | Commento Deployment diagram                                     | Commento est by size   | Commento product decomposition   | Commento activity decomposition   | Commento summary                                                                                                                                                                                                                                                                                                                                                                                                         |
|---------:|:--------------------------|:------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------|:--------------------|:-------------------|:---------------------------------------------------------------|:-----------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------|:----------------------------------------------------------------|:-----------------------|:---------------------------------|:----------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|        2 |                           |                         | portale non citato prima ne necessario, gli attori esterni sono coerenti con gli stakeholders ma la definizione del sistema nello swagger non li prevede | non ci sono           | non ci sono         | non ci sono        | poca corrispondenza con le funzionalita definite nello swagger | servizi mappe e pagamento sarebbero eventualmente FR | pochissima corrispondenza con lo swagger, casi non descrivono l interazione col sistema definito e richiesto, mancnao funzionalita invece definite nello swagger (consultazione misurazioni= | funzoinalita sbagliate (logout), utente admin non collegato a funzionalita a cui e abilitato | relazioni errate, termini mai riportati nello swagger, attributi fondamentali mancanti negli oggeti riportati, non chiaro | manca DB, troppe componenti che non fanno parte del sistema | db fa parte del sistema, manca front end, user non e deployable |                        |                                  | manca gandtt                      | chatGPT ha fatto una discreta analisi ma errore nel considerare che un stile piu compatto di codice faccia risparmiare, influenza solo le LOC che sono considerate al netto dello stile, ovvero un programmatore conciso che compatta il suo codice senza ad esempio definire variabili intermedie concatenando o sostituendo le variaibli con la loro espressione che le calcola non va per forza piu veloce a produrre |

## Punteggi Task 2
**Griglia valutazione Acceptance Test:**

| Failure | Percentuale |
|:-------|:------------|
| 0      | 100%        |
| 1-5    | 95%         |
| 6-20   | 90%         |
| 21-40  | 80%         |
| 41-60  | 70%         |
| 61-80  | 60%         |
| 80-100 | 50%         |
| 100-149| 30%         |
| 150-200| 20%         |

|   Gruppo |   Statement Coverage |   Branch Coverage |   Function Coverage |   Line Coverage |   #Fails Acceptance |   pt_Statement Cov |   pt_Branch Coverage |   pt_Function Coverage |   pt_Line Coverage |   fail_pct |   pt_acceptances |   punti |
|---------:|---------------------:|------------------:|--------------------:|----------------:|--------------------:|-------------------:|---------------------:|-----------------------:|-------------------:|-----------:|-----------------:|--------:|
|        2 |                99.72 |             91.66 |                 100 |           99.72 |                  26 |                1.7 |                 1.56 |                    1.7 |                1.7 |        0.8 |             8.16 |   14.81 |

## Punteggi Task 3
**Griglia valutazione Task 3 (Linee cambiate -> punteggio):**

| Intervallo linee modificate | Percentuale |
|:------------------|:------------|
| 0               | 100%        |
| 1-50            | 95%         |
| 51-100          | 90%         |
| 101-200         | 80%         |
| 201-300         | 70%         |
| 301-400         | 60%         |
| 401-500         | 50%         |
| 501-600         | 40%         |
| 601-700         | 30%         |
| 801-900         | 20%         |
| 901-1000        | 10%         |

|   Gruppo |   Insertions |   Deletions |   Totale |   pct_total |   points5 |
|---------:|-------------:|------------:|---------:|------------:|----------:|
|        2 |           54 |          19 |       73 |         0.9 |       4.5 |

## Punteggi Task 4
|   Gruppo |   Docker |   punti |
|---------:|---------:|--------:|
|        2 |      100 |       3 |

## Contributo Studenti
Il coefficiente di contributo di ciascun studente si basa sulla percentuale di commit effettuati nel proprio gruppo. Si calcola dividendo il numero di commit dello studente per il totale di commit del gruppo, ottenendo una percentuale`pct`. In un gruppo di 4 persone, le soglie per il coefficiente sono: 
- oltre 75% → 1.5
- tra 51% e 75% → 1.3
- tra 36% e 50% → 1.1
- tra 15% e 35% → 1.0
- tra 10% e 14% → 0.9
- tra 5% e 9% → 0.8
- tra 0% e 4% → 0.6

Per gruppi di 3 persone le soglie cambiano leggermente:
- oltre 75%→1.5
- 61–75%→1.2
- 41–60%→1.1
- 20–40%→1.0
- 5–9%→0.8
- 0–4%→0.6.

Il coefficiente catme e quello dei commit vengono sommati con un peso 0.8 per catme e 0.2 per commit e vengono scalati: il più alto diventa 1 mentre gli altri sono scalati di conseguenza

|     ID | Cognome   | Nome   |   coefficiente catme |   commit |   coefficiente commit |   coefficiente progetto scalato |
|-------:|:----------|:-------|---------------------:|---------:|----------------------:|--------------------------------:|
| 347303 | GARNERONE | ANDREA |                 0.85 |       36 |                     1 |                            0.85 |
| 338009 | COLA      | ELIA   |                 0.94 |       45 |                     1 |                            0.92 |
| 349405 | ESPOSITO  | JACOPO |                 1.05 |       69 |                     1 |                            1    |
| 336860 | AMOROSO   | LUCA   |                 1.05 |       58 |                     1 |                            1    |

## Voti Studenti
|     ID | Cognome   | Nome   |   voto progetto |   esperimento | voto primo appello   | voto finale primo appello   |
|-------:|:----------|:-------|----------------:|--------------:|:---------------------|:----------------------------|
| 347303 | GARNERONE | ANDREA |           22.56 |             0 | 23.8                 | 24                          |
| 338009 | COLA      | ELIA   |           24.42 |             0 | 20.83                | 23                          |
| 349405 | ESPOSITO  | JACOPO |           26.54 |             1 | 21.33                | 25                          |
| 336860 | AMOROSO   | LUCA   |           26.54 |             0 | INS                  | INS                         |