# MQTT Intrusion Detection with Machine Learning

Can a model tell if an MQTT packet is normal traffic or an attack? That's what we try to answer here, using real traffic from a healthcare IoT network.

This is an academic project. We had 4 weeks to do it.

**Team (A4 ESILV, OCC):** Eliott H., Maxence M., Regis S., Mayeul D.

---

## 1. The dataset

We use MQTTEEB-D, published on Mendeley Data. It was captured in a real lab (EEB lab, International University of Rabat) where health sensors send data through a Raspberry Pi 4 to a ThingsBoard server. Attacks were launched on this setup while PyShark recorded every packet.

We start from `MQTTEEB-D_cleaned_data.csv`:

- 222,813 packets, 13 columns
- 12 features from the TCP and MQTT headers (`tcp_len`, `tcp_flags`, `mqtt_msg`, `mqtt_qos`, ...)
- 1 `label` column: legitimate traffic or one of 5 attacks

| Class | Share | What it is |
|---|---|---|
| malformed | 47.4% | Corrupted packets sent to break the broker |
| dos | 18.8% | Flood of connections and messages |
| bruteforce | 12.3% | Guessing usernames and passwords |
| slowite | 9.0% | Slow DoS: many connections, very little data |
| legitimate | 7.9% | Normal traffic |
| flood | 4.6% | Huge payloads to overload the broker |

Note: the data is very imbalanced, and attacks are the majority (about 92%). This is the opposite of real life, so we use balanced accuracy and not accuracy.

**What we did to the data**

Week 2:
- Removed 246 rows with no label (222,567 rows left).
- Removed `timestamp` and `tcp_time_delta` so the model can't learn when attacks happened (data leakage).
- Converted the hexadecimal columns to integers.
- Made the target binary: `0` = legitimate, `1` = attack.
- Removed the duplicate rows (33,107 rows left). Saved in `Dataset/MQTTEEB-D_int.csv`.

Week 3:
- We changed our mind about the duplicates and **keep them**. In most attacks, repeating the same packet is the attack, and without the copies all 7 models lost balanced accuracy.
- We added one feature, `n_connect_5s`: the number of CONNECT packets in the last 5 seconds.
- Result (222,567 rows, 11 features + target): `Dataset/MQTTEEB-D_context.csv`. Weeks 3 and 4 use this file.

---

## 2. Install and run the project

You need Python 3 and these libraries:

```bash
git clone https://github.com/eliotthbn/Projet_machine_learning_OCC.git
cd Projet_machine_learning_OCC

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install pandas matplotlib scikit-learn notebook
jupyter notebook
```

Open each notebook from its own folder, because the paths are relative (`../Dataset/...`), and run it from top to bottom. Order:

1. `Week 1/EDA.ipynb`
2. `Week 2/Week2.ipynb` (writes `MQTTEEB-D_int.csv`)
3. `Week 3/Week3.ipynb` (writes `MQTTEEB-D_context.csv`)
4. `Week 4/Week4.ipynb` (reads `MQTTEEB-D_context.csv`)

---

## 3. Repository structure

```
Projet_machine_learning_OCC/
├── Dataset/
│   ├── MQTTEEB-D_cleaned_data.csv   # original data (222,813 rows)
│   ├── MQTTEEB-D_int.csv            # Week 2: numeric, no duplicates (33,107 rows)
│   └── MQTTEEB-D_context.csv        # Week 3: with duplicates + n_connect_5s (222,567 rows)
├── Governance_IA/                   # prompts and answers of the AI tools we used
│   ├── Sujet 1/
│   └── Sujet 2/
├── Week 1/
│   ├── EDA.ipynb                    # first exploration
│   ├── fig1_class_distribution.png
│   ├── goals.md
│   └── Projet_Machine_Learning_A4_OCC_Week-1.pdf
├── Week 2/
│   ├── Week2.ipynb                  # cleaning, split, baseline
│   ├── column_explanations.md
│   ├── hexa_to_int.md
│   ├── goals.md
│   └── Projet_Machine_Learning_A4_OCC_Week-2.pdf
├── Week 3/
│   ├── Week3.ipynb                  # models and experiments
│   ├── goals.md
│   └── Projet_Machine_Learning_A4_OCC_Week-3.pdf
├── Week 4/
│   ├── Week4.ipynb                  # final model and evaluation
│   ├── goals.md
│   └── Projet_Machine_Learning_A4_OCC_Week-4.pdf
└── README.md
```

---

## 4. Summary of the 4 weeks

**Week 1: project and data.** We chose the topic (intrusion detection on MQTT), downloaded MQTTEEB-D and made a first exploration: structure, missing values, class distribution.

**Week 2: data preparation and baseline.** We cleaned the data as described above and trained a baseline: a logistic regression with balanced class weights.

**Week 3: models and experiments.** We split the data in time order (60% train, 20% validation, 20% test, no shuffle). We compared a logistic regression (the baseline), a decision tree, a k-NN, a random forest and a gradient boosting, and tuned the random forest with a grid search. Keeping the duplicates and adding `n_connect_5s` gave the best results.

**Week 4: final evaluation.** Our final model is a random forest (90 trees, depth 5). We chose it over the k-NN because the scores are almost the same and it is faster. On the test set, its balanced accuracy is 0.772. It detects 95.3% of the attacks but recognizes only 59.1% of the legitimate traffic. The weak point is the small share of legitimate packets. Ideas to improve: add features to recognize legitimate traffic, and predict the type of attack and not only "attack or not".

---

## 5. References

- **Dataset:** MQTTEEB-D, Aqachtoul et al., Mendeley Data. https://data.mendeley.com/datasets/jfttfjn6tr/2
- **Scientific article of the dataset:** https://pmc.ncbi.nlm.nih.gov/articles/PMC12332880/
- **Other articles:** *MQTTset, a New Dataset for Machine Learning Techniques on MQTT* (Vaccari et al., 2020) and *CICIoT2023: A Real-Time Dataset and Benchmark for Large-Scale Attacks in IoT Environment* (Neto et al., 2023)
- **Model selection:** https://www.ibm.com/fr-fr/think/topics/model-selection
- **Course documents:** *Project Guidelines ML 2026* and *Lab 5 – Full Project* (ESILV, De Vinci)
