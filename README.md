# SAFEGUARD AI — Sistema di Classificazione Eventi

## 📌 Descrizione

**SAFEGUARD AI** è un progetto dimostrativo di machine learning che simula un sistema intelligente per il monitoraggio ambientale.
Utilizza dati sintetici provenienti da sensori (movimento, suono e temperatura) per classificare eventi in quattro categorie:

* **NORMALE**
* **ANIMALE**
* **PERSONA**
* **EMERGENZA**

L’obiettivo è rilevare automaticamente situazioni potenzialmente rilevanti e suggerire azioni appropriate.

---

## ⚙️ Funzionamento

### 1. Generazione Dataset

Il dataset viene generato artificialmente usando distribuzioni uniformi per ogni classe:

| Classe    | Movimento  | Suono (dB) | Temperatura (Δ°C) |
| --------- | ---------- | ---------- | ----------------- |
| NORMALE   | Basso      | Basso      | Neutra            |
| ANIMALE   | Medio      | Medio      | Leggermente alta  |
| PERSONA   | Alto       | Alto       | Alta              |
| EMERGENZA | Molto alto | Molto alto | Critica           |

---

### 2. Visualizzazione

Il sistema produce un grafico a barre che mostra le **medie dei sensori per classe**:

* File salvato: `safeguard_grafico.png`

---

### 3. Addestramento Modello

Viene utilizzato un modello:

* **Random Forest Classifier**
* Suddivisione dati: 80% training / 20% test

Metriche:

* **Accuratezza**
* **Matrice di confusione**

Output salvati:

* `safeguard_risultati.png`

---

### 4. Valutazione

Il modello valuta quanto bene riesce a distinguere tra le classi tramite:

* Accuratezza complessiva
* Errori di classificazione (confusion matrix)

---

### 5. Simulatore Eventi

Il sistema testa nuovi input simulati e restituisce:

* Classe predetta
* Azione suggerita

Esempio:

```
'Foglia caduta' → NORMALE: Nessuna azione.
'Gatto sul divano' → ANIMALE: Annotato. Nessun allarme.
'Possibile incendio' → EMERGENZA: ALLERTA — Chiamata emergenza!
```

---

## 🚀 Requisiti

Installa le librerie necessarie:

```bash
pip install numpy pandas matplotlib scikit-learn
```

---

## ▶️ Esecuzione

Esegui lo script Python:

```bash
python safeguard_ai.py
```

---

## 📂 Output Generati

* `safeguard_grafico.png` → Analisi visiva sensori
* `safeguard_risultati.png` → Matrice di confusione

---

## 🧠 Possibili Miglioramenti

* Uso di dati reali da sensori IoT
* Aggiunta di nuovi parametri (luce, umidità, vibrazione)
* Modelli più avanzati (es. reti neurali)
* Sistema di alert in tempo reale (SMS / app)

---

## 📜 Licenza

Progetto educativo/dimostrativo — libero utilizzo per studio e sperimentazione.

---

## 👨‍💻 Autori
Villari Ilaria
Gaia La Spina
Bisicchia Flora
Bisicchia Dora
Pulvirenti Nicolas
