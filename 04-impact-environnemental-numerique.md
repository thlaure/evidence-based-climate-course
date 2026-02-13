# Module 4 : Impact environnemental du numérique

**Durée :** 1h00
**Objectif :** Évaluer l'impact du numérique avec méthodologie critique et ordres de grandeur

---

## Introduction : Mesurer l'impact - Un défi méthodologique

### Pourquoi c'est complexe ?

**Le numérique = système 3-tiers :**
1. **Terminaux** (smartphones, ordinateurs, objets connectés)
2. **Réseaux** (antennes, fibres, câbles sous-marins)
3. **Data centers** (serveurs, stockage)

**Chaque tier a :**
- Phase de fabrication (extraction, manufacturing)
- Phase d'usage (électricité)
- Phase de fin de vie (recyclage, déchets)

**Difficulté majeure :** Périmètres variables selon études → résultats non comparables directement

---

## 1. Méthodologie : Comment mesure-t-on l'impact ?

### 1.1 L'Analyse de Cycle de Vie (ACV)

**Principe :** Comptabiliser tous les impacts sur l'ensemble du cycle de vie

**Phases d'une ACV numérique :**

```
EXTRACTION → FABRICATION → TRANSPORT → USAGE → FIN DE VIE
    ↓            ↓             ↓          ↓          ↓
Mines      Assemblage    Logistique  Électricité  Recyclage
Énergie    Eau           Carburants  Réseau       Déchets
Pollution  Chimie        Émissions   Refroidis.   Pollution
```

**Indicateurs mesurés :**
| Indicateur | Unité | Ce qu'il mesure |
|------------|-------|-----------------|
| **Émissions GES** | kg CO2eq | Contribution au changement climatique |
| **Énergie primaire** | MJ | Consommation totale d'énergie |
| **Eau** | L | Consommation eau douce |
| **Ressources abiotiques** | kg Sb eq | Épuisement ressources minérales |
| **Déchets électroniques** | kg | Volume DEEE |

**Source méthodologique :** Normes ISO 14040 et 14044

### 1.2 Périmètres et hypothèses : Lecture critique

**Exemple concret : "Empreinte d'un email"**

Différentes études donnent : 0,3 g CO2eq à 50 g CO2eq

**Raisons des écarts :**

| Hypothèse | Estimation basse | Estimation haute |
|-----------|------------------|------------------|
| **Taille email** | 10 ko (texte seul) | 1 Mo (PJ) |
| **Stockage** | Supprimé immédiatement | Conservé 10 ans |
| **Périmètre** | Envoi seul | Fabrication terminaux incluse |
| **Mix électrique** | France (60 g CO2/kWh) | Mondial (450 g CO2/kWh) |
| **Nombre destinataires** | 1 | 100 (liste diffusion) |

**Conclusion méthodologique :**
> Aucune étude n'est "fausse", mais les périmètres diffèrent. **Toujours vérifier les hypothèses avant de comparer.**

**Vidéo recommandée :** [Nowtech - L'impact des emails](https://www.youtube.com/watch?v=xEkC3C_wDXs) (analyse critique des chiffres)

---

## 2. Ordres de grandeur : Répartition de l'impact

### 2.1 Chiffres globaux (avec réserves)

**⚠️ Important préliminaire :** Les chiffres ci-dessous proviennent d'études avec méthodologies différentes. Ils donnent des **ordres de grandeur**, pas des valeurs absolues.

**Impact du numérique mondial (estimations 2020-2023) :**

| Source | % GES mondial | Équivalence | Année |
|--------|---------------|-------------|--------|
| **The Shift Project** | 3,7% | ≈ Aviation civile | 2019* |
| **IEA** | 2-3% | Variable selon périmètre | 2022 |
| **GreenIT.fr** | 3,8% | ~2 Gt CO2eq | 2020 |

***Correction importante :** Le rapport initial du Shift Project (2019) contenait une erreur méthodologique (surestimation trafic vidéo). Version corrigée (2020) donne des chiffres plus bas.

**Source actuelle recommandée :** [IEA Digitalization & Energy 2023](https://www.iea.org/)

**Fourchette consensus actuel : 2,5-4% émissions mondiales de GES**

### 2.2 Répartition entre tiers (données ADEME/ARCEP France, 2022)

**Empreinte carbone du numérique en France (16,9 Mt CO2eq/an) :**

| Tier | Part de l'impact | Dont fabrication | Dont usage |
|------|------------------|------------------|------------|
| **Terminaux utilisateurs** | 78-81% | 65-70% | 8-10% |
| **Data centers** | 14-16% | 5-8% | 8-10% |
| **Réseaux** | 5-6% | 2-3% | 3-4% |

**Visualisation :** [Rapport ADEME/ARCEP 2022](https://www.arcep.fr/uploads/tx_gspublication/etude-numerique-environnement-ademe-arcep-volet02-synthese_janv2022.pdf)

### 2.3 Message clé n°1 : Fabrication > Usage

**Pour un smartphone :**
- Fabrication : 50-100 kg CO2eq (75-85% impact total)
- Usage (2 ans, France) : 10-20 kg CO2eq (15-25%)

**Pour un ordinateur portable :**
- Fabrication : 200-300 kg CO2eq (80%)
- Usage (4 ans, France) : 50-100 kg CO2eq (20%)

**Implication :**
> **Allonger la durée de vie** des équipements = levier d'impact le plus important

**Calcul :** Passer de 2 à 4 ans d'usage → **-50% d'impact annualisé** (fabrication amortie sur 2× plus longtemps)

**Source :** [ADEME Face cachée du numérique](https://librairie.ademe.fr/consommer-autrement/4098-face-cachee-du-numerique-9791029716904.html), [Étude GreenIT 2020](https://www.greenit.fr/etude-empreinte-environnementale-du-numerique-mondial/)

### 2.4 Comparaison avec d'autres activités (France)

**Pour contextualiser (empreinte annuelle moyenne/personne) :**

| Activité | kg CO2eq/an | % empreinte totale |
|----------|-------------|--------------------|
| **Numérique total** | 250-300 | 2,5-3% |
| → Terminaux | 200 | 2% |
| → Usage internet | 50-100 | 0,5-1% |
| **Alimentation** | 2 500 | 25% |
| **Transport** | 2 300 | 23% |
| **Logement** | 2 000 | 20% |
| **Biens de consommation** | 1 500 | 15% |
| **Total empreinte France** | ~10 000 | 100% |

**Conclusion :**
- Numérique = impact réel mais **pas le poste principal** (2-3%)
- Alimentation, transport, logement = **leviers prioritaires** (70%)
- Cela ne signifie pas qu'on doit ignorer le numérique, mais hiérarchiser actions

---

## 3. Analyse critique des chiffres courants

### 3.1 "Le numérique va consommer 10% de l'électricité mondiale"

**Origine :** Rapport Shift Project 2019 (non corrigé)

**Erreur identifiée :** Surestimation du trafic vidéo (confusion kilo vs mega)

**Estimation corrigée (IEA 2023) :**
- **Data centers :** ~1% électricité mondiale
- **Réseaux :** ~1,5%
- **Total :** ~2,5% (pas 10%)

**Tendance :** Stable voire en légère baisse malgré croissance usages (gains efficacité)

**Source :** [IEA Data Centres and Data Transmission Networks 2023](https://www.iea.org/reports/data-centres-and-data-transmission-networks)

### 3.2 "Supprimer 30 emails = économiser une ampoule 24h"

**Analyse (déjà vue Module 1) :**
- Hypothèses non précisées
- Ordres de grandeur variables (0,3 g à 50 g/email)
- Comparaison trompeuse (énergie vs carbone, ampoule LED vs incandescente)

**Verdict :** ❌ Affirmation imprécise et peu utile pour prioriser actions

**Alternative factuelle :**
> "Supprimer des emails *volumineux stockés pendant des années* a un impact marginal sur votre empreinte globale. Conserver votre smartphone 1 an de plus a un impact **100-1000× supérieur**."

### 3.3 "Le streaming vidéo représente 60% du trafic Internet"

**Statut :** ✅ **Vrai** (données Sandvine 2023)

**Mais attention à l'interprétation :**

**Faux raisonnement :**
> "60% trafic = 60% impact environnemental"

**Réalité :**
- Impact ≠ volume de données (pas linéaire)
- Efficacité réseau augmente plus vite que trafic
- Impact surtout sur terminaux (écran, décodage)

**Données IEA :**
- Trafic Internet : ×15 entre 2010-2023
- Consommation data centers : ×2 seulement
- → **Découplage** grâce à gains d'efficacité

**Conclusion nuancée :**
> Le streaming vidéo a un impact, mais pas proportionnel au volume de données. Réduire qualité de 1080p à 720p peut diviser par 2 le débit sans impact perceptible pour beaucoup d'usages.

---

## 4. Sobriété numérique : Efficacité mesurée

### 4.1 Actions individuelles et leur impact réel

**Hiérarchie d'efficacité (impact décroissant) :**

| Action | Impact annuel | Efficacité |
|--------|---------------|------------|
| **Garder smartphone 4 ans au lieu de 2** | **-25 à -50 kg CO2eq** | ⭐⭐⭐⭐⭐ |
| **Acheter reconditionné vs neuf** | **-40 à -80 kg CO2eq** | ⭐⭐⭐⭐⭐ |
| **Réparer au lieu de remplacer** | -30 à -100 kg CO2eq | ⭐⭐⭐⭐⭐ |
| **Garder ordinateur 6 ans au lieu de 4** | -25 à -50 kg CO2eq | ⭐⭐⭐⭐ |
| **Désactiver vidéo en visio (non nécessaire)** | -5 à -10 kg CO2eq | ⭐⭐ |
| **Réduire qualité streaming** | -2 à -5 kg CO2eq | ⭐ |
| **Supprimer emails** | -0,1 à -0,5 kg CO2eq | ⚠️ Marginal |
| **Désactiver Bluetooth** | <0,01 kg CO2eq | ⚠️ Négligeable |

**Source :** Estimations basées sur ACV (ADEME, GreenIT, studies)

**Règle 80/20 appliquée au numérique :**
> 80% de l'impact vient de 20% des actions → **Focus sur renouvellement équipements**

### 4.2 Le reconditionné : Données chiffrées

**Étude ADEME 2022 :**

**Smartphone reconditionné vs neuf :**
- Réduction impact : **-77% à -91%** (selon niveau de reconditionnement)
- Économie : 40-80 kg CO2eq

**Ordinateur reconditionné vs neuf :**
- Réduction impact : **-65% à -85%**
- Économie : 130-220 kg CO2eq

**Marché du reconditionné (France, 2023) :**
- 3 millions d'équipements vendus
- Évite ~200 000 tonnes CO2eq/an
- Croissance : +15%/an

**Freins identifiés :**
- Garantie perçue comme insuffisante
- Image "produit occasion"
- Disponibilité limitée certains modèles

**Leviers :**
- Allongement garanties légales (2 ans → 3-5 ans)
- Labels qualité (Back Market, Recommerce, etc.)
- Incitations fiscales (bonus réparation)

**Source :** [The Conversation - ADEME Reconditionnement](https://theconversation.com/impact-environnemental-des-smartphones-le-reconditionne-fait-de-77-a-91-mieux-que-le-neuf-174976)

---

## 5. Effet rebond : Quand l'efficacité ne suffit pas

### 5.1 Définition et mécanisme

**Paradoxe de Jevons (1865) :**
> Amélioration de l'efficacité énergétique → augmentation de la consommation totale

**Appliqué au numérique :**

**Exemple : Réseaux mobiles**

| Génération | Efficacité énergétique (Wh/Go) | Consommation/utilisateur | Consommation totale réseau |
|------------|--------------------------------|--------------------------|----------------------------|
| **3G (2010)** | 10 Wh/Go | 2 Go/mois | Référence 100 |
| **4G (2020)** | 2 Wh/Go (-80%) | 20 Go/mois (+900%) | **+80%** |
| **5G (2025)** | 0,5 Wh/Go (-95% vs 3G) | 100 Go/mois (+4900% vs 3G) | **Projection +150% vs 3G** |

**Résultat :** Malgré efficacité ×20, consommation totale augmente

**Mécanisme :**
- Efficacité → réduction coût/Go → nouveaux usages (4K, cloud gaming, etc.)
- Nouveaux usages → augmentation volume → annulation gains efficacité

### 5.2 Exemples d'effet rebond numérique

**Cloud storage :**
- "Stockage illimité gratuit" → accumulation de fichiers non triés
- Centres de données : consommation stable malgré volume ×1000 (efficacité compensée par usage)

**Qualité vidéo :**
- Écrans 4K → fichiers 4× plus lourds
- Souvent indiscernable de 1080p sur écrans <50 pouces

**Objets connectés :**
- Chaque appareil individuellement peu énergivore
- Multiplication (maison : 10-50 objets) → impact cumulé significatif

**Visioconférences :**
- Remplace déplacements → gain carbone potentiel
- Mais : réunions plus fréquentes (facilité) → temps écran augmente

### 5.3 Solutions : Découpler usage et impact

**Stratégies complémentaires :**

1. **Efficacité** : Améliorer le rendement énergétique (continuer)
2. **Sobriété** : Questionner les besoins et usages
3. **Régulation** : Encadrer certains usages (ex: auto-play vidéos)
4. **Conception** : Intégrer contraintes ressources dès le design

**Exemple concret : Auto-play vidéos**
- Désactivation par défaut sur plateformes → **-30% de trafic inutile**
- Simple changement de design, impact mesurable

**Article recommandé :** [The Conversation - Effet rebond numérique](https://theconversation.com/leffet-rebond-quand-la-surconsommation-annule-les-efforts-de-sobriete-197707)

---

## 6. Data centers : Mythes et réalités

### 6.1 Consommation électrique

**Chiffres actuels (IEA 2023) :**
- Consommation mondiale data centers : ~**250-350 TWh/an**
- **1-1,5% de l'électricité mondiale**
- Stable depuis 2015 malgré ×10 demande de calcul

**Pourquoi stabilité ?**
- Amélioration efficacité serveurs : +20%/an
- Virtualisation : meilleur taux d'utilisation (15% → 60%)
- Migration vers clouds hyper-efficients (Google, AWS, Azure)

**PUE (Power Usage Effectiveness) :**
- Années 2000 : PUE = 2,0 (50% pertes refroidissement)
- 2023 (hyperscalers) : PUE = 1,1-1,2 (10-20% pertes)
- Meilleur : Google (1,08), OVH (1,1-1,3)

### 6.2 Refroidissement : Innovations

**Méthodes de refroidissement :**

| Méthode | PUE typique | Exemple |
|---------|-------------|---------|
| **Climatisation classique** | 1,8-2,0 | Data centers anciens |
| **Free cooling** (air extérieur) | 1,2-1,4 | Nordiques (Islande, Finlande) |
| **Liquid cooling** | 1,05-1,15 | Microsoft, OVH |
| **Immersion** | 1,02-1,03 | Projets pilotes |

**Exemple : Microsoft sous l'eau**
- Projet Natick (Écosse) : data center immergé
- Refroidissement naturel (océan)
- Résultat : pannes -88%, PUE ~1,05

### 6.3 Mix énergétique des data centers

**Engagement hyperscalers (2023) :**
- Google : 100% EnR (certifications)
- Apple : 100% EnR (depuis 2018)
- Microsoft : 100% EnR (objectif 2025)
- Amazon : 100% EnR (objectif 2025)

**Nuance importante :**
- "100% EnR" ≠ alimenté en temps réel par EnR
- Mécanisme : achat de certificats verts (compensation)
- Impact réel : encourage développement EnR mais pas toujours sur le même réseau

**Localisation optimale :**
- Islande, Norvège : EnR + froid naturel → PUE ~1,1, 20 g CO2eq/kWh
- France : nucléaire → 60 g CO2eq/kWh
- Pologne : charbon → 750 g CO2eq/kWh

**Impact géographique :** Serveur en Islande vs Pologne = **×35-40 différence d'empreinte carbone**

---

## 7. Ressources critiques et déchets électroniques

### 7.1 Extraction de matériaux : Impacts sociaux et environnementaux

**Matériaux dans un smartphone (exemple iPhone) :**
- Or, argent, cuivre, cobalt, lithium, terres rares, tantale...
- **30-50 métaux** différents pour un seul appareil

**Cobalt (batteries) :**
- 60% de la production mondiale : **RDC (Rép. Dém. du Congo)**
- Conditions de travail : 40 000 enfants dans mines artisanales (estimation ONG)
- Salaire : 1-2 $/jour
- Pollution eau : cadmium, uranium (co-extraction)

**Terres rares (aimants, écrans) :**
- 90% production : **Chine**
- Extraction : rejet acides, métaux lourds, radioactivité (thorium/uranium)
- 1 tonne terres rares = 2 000 tonnes déchets miniers

**Sources :**
- [Washington Post - Cobalt](https://www.washingtonpost.com/graphics/business/batteries/congo-cobalt-mining-for-lithium-ion-battery/)
- [UNCTAD - Minerals Value Chains](https://unctad.org/topic/commodities)

### 7.2 Déchets électroniques (DEEE)

**Volume mondial (2022) :**
- **62 millions de tonnes/an** (+8%/an)
- Projection 2030 : **75 millions tonnes**

**Composition moyenne DEEE :**
- Plastiques : 15-20%
- Métaux ferreux : 50%
- Métaux non-ferreux : 13%
- Métaux précieux : 0,5% (or, argent, palladium)
- Terres rares : <0,1%
- Substances dangereuses : 2-5% (plomb, mercure, cadmium)

**Taux de recyclage :**
- Taux officiel collecte : ~**17-20%**
- 80-83% : non recyclés (exportation, décharges, incinération)

**Valeur inexploitée :**
- Or dans DEEE mondial : ~60 milliards $/an (perdu)
- Recyclage optimal pourrait récupérer 95% métaux précieux

**Obstacles au recyclage :**
- Complexité démontage (collages, assemblages miniaturisés)
- Mélange de matériaux hétérogènes
- Coût recyclage > valeur matériaux récupérés (pour certains)
- Export illégal vers pays à faible régulation

**Source :** [WEEE Forum Global E-waste Monitor](https://weee-forum.org/)

---

## 8. Messages clés et nuances

### 8.1 Ce qu'on peut affirmer avec confiance

1. ✅ **Fabrication >> Usage** : 75-85% impact terminaux = phase de fabrication
2. ✅ **Terminaux >> Data centers/Réseaux** : 80% impact = terminaux utilisateurs
3. ✅ **Durée de vie = levier principal** : +2 ans usage = -50% impact annualisé
4. ✅ **Reconditionné efficace** : -77% à -91% impact vs neuf
5. ✅ **Effet rebond réel** : Gains efficacité annulés par croissance usages
6. ✅ **Déchets électroniques croissants** : +8%/an, 17% recyclés seulement

### 8.2 Incertitudes et débats

1. ⚖️ **Part du numérique dans émissions mondiales** : 2,5-4% (selon périmètres)
2. ⚖️ **Projection future** : Scénarios divergents (stagnation ou doublement d'ici 2030)
3. ⚖️ **Impact streaming** : Impact réel controversé (efficacité vs volume)
4. ⚖️ **Bilan télétravail** : Variable selon contexte (logement, transports évités, équipements)
5. ⚖️ **5G** : Plus efficiente mais induit nouveaux usages (bilan net incertain)

### 8.3 Hiérarchie des actions (synthèse)

**Priorité 1 (impact ⭐⭐⭐⭐⭐) :**
- Allonger durée de vie équipements (+2-4 ans)
- Acheter reconditionné
- Réparer au lieu de remplacer

**Priorité 2 (impact ⭐⭐⭐) :**
- Choisir équipements durables et réparables (indices réparabilité)
- Recycler correctement (circuits officiels)

**Priorité 3 (impact ⭐⭐) :**
- Désactiver vidéo visio quand non nécessaire
- Réduire qualité streaming (720p vs 4K)
- Limiter objets connectés superflus

**Priorité 4 (impact marginal ⭐) :**
- Nettoyage emails/cloud
- Désactivation Bluetooth/WiFi non utilisés
- Mode avion nocturne

**Conclusion pratique :**
> Concentrer efforts sur priorités 1-2 (renouvellement) plutôt que sur optimisations marginales (emails, etc.)

---

## 9. Exercice : Analyser un article

### Consigne (individuel - 10 min)

Lisez cet extrait d'article :

> **"Netflix pollue autant que la Belgique : 300 millions de tonnes de CO2 en 2023"**
>
> Source hypothétique : Article de presse généraliste

**Questions :**
1. Ce chiffre vous semble-t-il plausible ? (ordre de grandeur)
2. Quelles informations manquantes sont nécessaires pour évaluer cette affirmation ?
3. Comment vérifieriez-vous cette affirmation ?

### Correction (discussion)

**1. Vérification ordre de grandeur :**

**Belgique :**
- Émissions totales : ~100 Mt CO2eq/an
- Affirmation dit 300 Mt → **×3 Belgique** → Suspicion : probablement faux

**Netflix monde (estimation) :**
- 250 millions abonnés
- Consommation moyenne : 3h/jour × 365j = 1100h/an
- Streaming ~0,1-0,3 kWh/h (terminal + réseau + data center)
- Total : 250M × 1100h × 0,2 kWh = 55 TWh/an
- Mix électrique mondial (450 g CO2eq/kWh) : 55 × 0,45 = **~25 Mt CO2eq/an**

**Conclusion :** 300 Mt = **×12 estimation haute** → Très probablement **faux**

**2. Informations manquantes :**
- Périmètre : Uniquement streaming ? Ou fabrication terminaux, bureaux Netflix, etc. ?
- Méthodologie : ACV ? Quels tiers inclus ?
- Source des données : Étude citée ? Auto-déclaration Netflix ?

**3. Vérification :**
- Chercher rapport original (si existe)
- Comparer avec études IEA, ADEME (ordre de grandeur secteur)
- Vérifier cohérence avec consommation électrique data centers mondiaux (~300 TWh, tout le secteur)

**Conclusion générale :**
> Chiffre probablement erroné ou fortement exagéré. Importance de la vérification des ordres de grandeur avant de partager/accepter une affirmation.

---

## Conclusion du module

**Vous devriez maintenant :**
- ✅ Comprendre la méthodologie ACV et ses limites
- ✅ Connaître les ordres de grandeur du numérique (2-4% GES mondiaux)
- ✅ Identifier les leviers d'action prioritaires (durée de vie équipements)
- ✅ Analyser de manière critique les affirmations sur l'impact numérique
- ✅ Contextualiser l'effet rebond et ses implications

**Message final :**
> Le numérique a un impact réel mais souvent mal quantifié et mal priorisé. L'esprit critique et les ordres de grandeur sont essentiels pour éviter de se perdre dans des actions symboliques peu efficaces.

---

**→ Passez au [Module 5 : Éco-conception - Principes et pratiques](05-eco-conception-principes-pratiques.md)**
