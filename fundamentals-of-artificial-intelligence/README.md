# Fundamentals of Artificial Intelligence — A.Y. 2026/27

Università Campus Bio-Medico di Roma · ArCo Lab

Exercises for the machine learning part of the course. They are written in Italian.

## Esercitazioni

Tre esercitazioni di classificazione da svolgere **in coppia**, in Python con `pandas` e `scikit-learn`. I dati sono sintetici. Ogni traccia richiede codice in moduli `.py`, divisi per ruolo, e un flusso di lavoro Git completo.

| Traccia | Problema | Modelli | Repository |
|---|---|---|---|
| ML-1 | Disdetta degli abbonamenti in palestra | k-NN, effetto dello scaling | [FIA-traccia-ML-1-abbonamenti-palestra](https://github.com/arco-group/FIA-traccia-ML-1-abbonamenti-palestra) |
| ML-2 | Ritardi nelle consegne a domicilio | Alberi decisionali, overfitting e interpretabilità | [FIA-traccia-ML-2-consegne-a-domicilio](https://github.com/arco-group/FIA-traccia-ML-2-consegne-a-domicilio) |
| ML-3 | Riconoscimento dell'attività fisica da smartwatch | Gaussian Naive Bayes, LDA, QDA | [FIA-traccia-ML-3-attivita-smartwatch](https://github.com/arco-group/FIA-traccia-ML-3-attivita-smartwatch) |

## Come si svolge

1. **Fork** del repository della traccia assegnata (un fork per coppia); il secondo studente viene aggiunto come collaboratore.
2. **Sviluppo in branch separati**: lo studente A cura il preprocessing, lo studente B i modelli; `config.py` e `main.py` sono in comune.
3. **Integrazione** tramite pull request interne al fork, con revisione reciproca e risoluzione di un conflitto in `config.py`.
4. **Relazione** in `REPORT.md` e tag `v1.0` sulla versione finale.
5. **Consegna**: pull request dal `main` del fork verso il `main` del repository della traccia, con i cognomi della coppia nel titolo. La pull request non va unita.

Le istruzioni complete, i dataset e un esempio di output atteso sono nel README di ciascuna traccia.
