# 📊 ANALYSE INTÉGRÉE — ANOMALIES, SOCIAL & SPORT (BÉNIN)  
## Challenge ANIP – Tâche 2 : Exploration & Analyse

### 👤 Auteur  
**ABDOULAYE Hadalou**  
Développeur Web Full Stack & Machine Learning  
Licence en Économie Appliquée – Université d’Abomey-Calavi (UAC), Bénin  
📧 hadalouabdoulaye8@gmail.com  

---

## 🔍 Analyse des anomalies détectées

L’analyse exploratoire des données nationales (2015–2024) et départementales (2021) révèle une **stabilité structurelle remarquable** des indicateurs démographiques et sociaux du Bénin :

- La **population totale** croît de manière régulière à un rythme annuel moyen de **+2,5 %**, passant de **11,360,681 millions en 2015** à **14,462,724 millions en 2024**, sans rupture ni décélération brutale.  
- Le **taux d’alphabétisation des adultes** progresse de façon linéaire, passant de **38.9 % en 2017** à **47.1 % en 2022**, malgré l’absence de données pour les années 2019, 2020 et 2021.  
- Le **PIB par habitant** suit une trajectoire ascendante continue, passant de **1,002 USD en 2015** à **1,485 USD en 2024**, en cohérence avec les projections de la BCEAO et de la Banque mondiale.

Cette **absence d’anomalies internes** témoigne d’une **résilience institutionnelle et démographique forte**, caractéristique d’un pays en transition démographique maîtrisée.

> ⚠️ **Anomalie de complétude** :  
> Les données sportives du Ministère des Sports ne couvrent que **2015–2017**. Le département de **l’Atacora** présente des **valeurs manquantes** pour toutes les variables d’équipement sportif.  
>   
> **Choix méthodologique** :  
> - Imputation à **zéro** pour l’Atacora (hypothèse conservatrice).  
> - Croisement des données sportives **2017** avec les données démographiques **2021**.

---

## 📈 Anomalie macroéconomique confirmée : Déflateur du PIB

Conformément aux résultats de la détection automatisée :

### Déflateur du PIB – pic en 2022
- **Années détectées** : [2022]
- **Interprétation** : Hausse du déflecteur du PIB due à la crise inflationniste mondiale post-pandémie (guerre en Ukraine, chocs énergétiques)
- **Traitement** : Conservation des valeurs réelles (pas d'imputation) — signal économique valide

Le **déflateur du PIB** atteint **104,14 en 2022** (base 100 en 2015), soit **+3,5 points** au-dessus de la tendance stable (100–101). Cette valeur dépasse de **plus de 2 écarts-types** la moyenne historique.

> 💡 **Insight stratégique** :  
> Ce pic justifie des **politiques de résilience immédiates** : réserves stratégiques, diversification commerciale, filets sociaux indexés sur l’inflation.

---

## 🗺️ Disparités territoriales confirmées par détection statistique

Les méthodes **IQR** et **Z-score** ont identifié les départements suivants comme **atypiques** :

- **Densité de population** : départements atypiques = **['Littoral', 'Ouémé']**  
  → Cohérent avec les densités extrêmes : **10 789 hab/km²** (Littoral) et **1 056 hab/km²** (Ouémé).
- **Naissances attendues** : **aucun département atypique**  
  → Confirme une **répartition démographique cohérente**.

> 💡 **Insight stratégique** :  
> Le **Littoral** et **l’Ouémé** nécessitent des **politiques différenciées** en logement, transport et services de base.

---

## 🌍 Analyse nationale (2015–2024)

### 🔹 Éducation  
- **Alphabétisation féminine (2022)** : **36.4 %**  
- **Alphabétisation masculine (2022)** : **57.9 %**  
- **Écart de genre** : **21.5 points** → priorité nationale.

### 🔹 Santé  
- **Mortalité infantile** : baisse continue (**93,9 → 55,0** entre 1996 et 2018).

### 🔹 Démographie  
- **Fécondité (2018)** : **5.7 enfants/femme**, en baisse structurelle.

---

## 🗺️ Analyse départementale (2021)

### 🔹 Pression démographique  
- **Plus de naissances** : **Atlantique (58,402)**  
- **Moins de naissances** : **Donga (23,104)**

### 🔹 Population jeune  
- **Plus de nourrissons (0–11 mois)** : **Atlantique (51,402)** → besoins accrus en santé maternelle et infantile.

### 🔹 Dimension sportive (2015–2017)  
- **Pôles de loisirs** : **27 → 361** (+1 233 %)  
- **Progrès dans Collines, Donga, Mono** (de 0 à plusieurs équipements)  
- **Déficit persistant** dans ces mêmes départements vs. Atlantique/Ouémé.

---

## 🧮 Indicateurs dérivés calculés

Les indicateurs suivants ont été créés pour l’analyse :

- **Part population 0–14 ans** = `(pop_0_11mois + pop_1_4ans + pop_5_9ans + pop_10_14ans) / population_2021`  
- **Taux de naissances (‰)** = `births_expected / population_2021 * 1000`  
- **Équipements sportifs / 10 000 hab** = `(stades + pôles_loisirs) / population_2021 * 10 000`  
- **Écart genre alphabétisation** = `male_literacy_rate - female_literacy_rate`

---

## 💡 Recommandations actionnables

1. **Éducation des filles** : cibler **Alibori** et **Atacora**.  
2. **Infrastructures sportives** : accélérer les investissements dans **Mono, Donga, Collines**.  
3. **Santé maternelle** : renforcer les maternités dans **Atlantique** et **Borgou**.  
4. **Sport-santé** : intégrer des campagnes de vaccination dans les événements sportifs.  
5. **Planification urbaine** : adapter les politiques dans **Littoral** et **Ouémé**.

---

## 📖 Sources et documentation

- **Données démographiques départementales** : Ministère de la Santé du Bénin (2021)  
- **Données économiques nationales** : BCEAO EDEN (2015–2024)  
- **Indicateurs sociaux** : Banque mondiale, UNESCO UIS  
- **Projections démographiques** : UN WPP 2024  
- **Données sportives** : Ministère des Sports du Bénin (2015–2017)

---

## ⚙️ Choix méthodologiques (détecteurs d’anomalies)

- **Détection d’anomalies** : méthode **IQR** (seuil = 1.5 × écart interquartile) et **Z-score** (seuil = 3σ).  
- **Imputation** : valeurs manquantes pour l’Atacora imputées à **0**.  
- **Croisement temporel** : données sportives **2017** croisées avec données démographiques **2021**.  
- **Normalisation** : création d’indicateurs par habitant pour comparaisons équitables.
