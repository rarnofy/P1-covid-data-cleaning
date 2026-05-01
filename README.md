\# 🧹 Analyse COVID-19 — Nettoyage \& Exploration de Données



> \*\*Question analysée :\*\* Quels pays et régions ont été les plus touchés par la première vague COVID-19 (Jan–Juil 2020) et quels facteurs expliquent les différences de mortalité ?



\---



\## 📊 Résultats clés



| Indicateur | Valeur |

|-----------|--------|

| Cas confirmés mondiaux | 16,480,485 |

| Taux de mortalité mondial | 3.97% |

| Taux de guérison mondial | 57.5% |

| Pays le plus touché | USA (4,290,259 cas) |

| Mortalité la plus haute | Yemen (28.6%) |



\---



\## 🔍 Insights principaux



1\. \*\*Americas en explosion\*\* — croissance exponentielle non maîtrisée en juillet 2020

2\. \*\*Europe stabilisée\*\* — l'effet des confinements est visible dès juin

3\. \*\*Mortalité très variable\*\* — de 28.6% au Yemen à <1% dans certains pays asiatiques

4\. \*\*Forte corrélation\*\* entre cas confirmés et décès (r=0.91)



\---



\## 📂 Structure du projet

\---



\## 🛠️ Stack technique



!\[Python](https://img.shields.io/badge/Python-3.10-blue)

!\[Pandas](https://img.shields.io/badge/Pandas-2.0-green)

!\[Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-orange)

!\[Seaborn](https://img.shields.io/badge/Seaborn-0.13-red)

!\[Jupyter](https://img.shields.io/badge/Jupyter-Notebook-yellow)



\---



\## 📈 Visualisations



\### Distribution des cas confirmés

!\[Distribution](outputs/02\_distribution\_cas.png)



\### Top 10 pays les plus touchés

!\[Top 10](outputs/03\_top10\_pays.png)



\### Évolution par région WHO

!\[Evolution](outputs/05\_evolution\_regions.png)



\### Taux de mortalité par pays

!\[Mortalite](outputs/06\_taux\_mortalite.png)



\---



\## ⚙️ Reproduire l'analyse



```bash

\# 1. Cloner le repo

git clone https://github.com/\[ton-username]/P1\_nettoyage\_donnees.git

cd P1\_nettoyage\_donnees



\# 2. Installer les dépendances

pip install pandas numpy matplotlib seaborn jupyter



\# 3. Télécharger le dataset

\# https://www.kaggle.com/datasets/imdevskp/corona-virus-report

\# → Placer covid\_19\_clean\_complete.csv dans data/raw/



\# 4. Lancer les notebooks dans l'ordre

jupyter notebook

```



\---



\## 🔄 Pipeline de traitement



\---



\## ⚠️ Limites de l'analyse



\- Données jusqu'au 27/07/2020 — couvre uniquement la 1ère vague

\- Taux de dépistage très variable selon les pays (sous-notification possible)

\- Définition de "guéri" différente selon les pays

\- Corrélation ≠ causalité



\---



\## 📁 Dataset



\- \*\*Source :\*\* \[COVID-19 World Data — Kaggle](https://www.kaggle.com/datasets/imdevskp/corona-virus-report)

\- \*\*Auteur dataset :\*\* Devakumar K.P

\- \*\*Période :\*\* 22 janvier 2020 → 27 juillet 2020

\- \*\*Pays couverts :\*\* 187 pays, 6 régions WHO



\---



\*Projet réalisé dans le cadre d'un portfolio Data Analyst junior.\*  

\*Auteur : RAOTOARIFENO Sendranarivo Victorien |  | rarnofy@gmail.com\*

