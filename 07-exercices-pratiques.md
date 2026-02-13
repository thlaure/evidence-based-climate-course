# Module 7 : Exercices pratiques

**Durée :** 45 minutes
**Format :** Travaux dirigés individuels et en groupe

---

## Exercice 1 : Analyse critique d'affirmations (15 min)

### Consigne

Évaluez ces 5 affirmations couramment entendues. Pour chacune, déterminez :
1. Est-elle vraie, fausse, ou imprécise ?
2. Quelles informations manquent pour la vérifier ?
3. Quelle serait une formulation plus exacte ?

### Affirmations à analyser

**A. "Les voitures électriques polluent plus que les thermiques à cause de leurs batteries"**

**B. "Le numérique émet autant de CO2 que l'aviation mondiale"**

**C. "Planter des arbres est la solution au changement climatique"**

**D. "Le nucléaire produit des déchets dangereux pendant des millions d'années"**

**E. "Supprimer ses mails réduit significativement son empreinte carbone"**

---

### Correction Exercice 1

**A. Voitures électriques :**

❌ **FAUX** (dans la majorité des contextes)

**Analyse :**
- Fabrication batterie : 5-10 tonnes CO2eq supplémentaires vs thermique
- Usage (France, 200 000 km) : VE émet 10-15 tonnes, thermique 35-40 tonnes
- Bilan vie complète : VE émet **2-3× moins** que thermique (France)
- Variable selon mix électrique : avantage VE dès 30 000-50 000 km

**Formulation correcte :**
> "Les voitures électriques ont un impact de fabrication supérieur (+30-50%) mais émettent 2-3× moins sur leur cycle de vie dans les pays à électricité bas-carbone comme la France."

---

**B. Numérique vs aviation :**

⚖️ **IMPRÉCIS** (dépend du périmètre)

**Données :**
- Aviation mondiale : 2-3% émissions (avec traînées : 3,5-4%)
- Numérique : 2,5-4% émissions (selon périmètres)

**Formulation correcte :**
> "Le numérique et l'aviation ont des ordres de grandeur comparables (2-4% chacun des émissions mondiales), mais les périmètres de mesure diffèrent selon les études."

---

**C. Arbres solution climat :**

⚖️ **TRÈS INCOMPLET**

**Analyse :**
- Arbres stockent CO2 : OUI (**~200 kg CO2/arbre/vie**)
- Problèmes :
  - Temporaire (feux, décomposition = relargage)
  - Saturation (~10-15 Gt CO2 max théorique vs 40 Gt émis/an)
  - Risque substitution (planter au lieu de réduire)
  - Concurrence usage des sols

**Formulation correcte :**
> "La reforestation est un complément utile (potentiel 10-15 Gt CO2 cumulé) mais ne peut remplacer la réduction des émissions fossiles (40 Gt/an actuellement). C'est un outil parmi d'autres, pas LA solution."

---

**D. Déchets nucléaires millions d'années :**

⚖️ **PARTIELLEMENT VRAI, TROMPEUR**

**Nuances :**
- Déchets haute activité (3% volume total) : dangereux 100 000-1 000 000 ans
- Décroissance radioactivité : facteur 1000 après 300 ans
- Dangerosité relative : après 1000 ans < uranium naturel
- Volume : 1-2 m³/GWe/an (vs millions tonnes CO2 charbon)

**Formulation correcte :**
> "Les déchets nucléaires de haute activité restent radioactifs très longtemps (100 000+ ans) mais leur volume est faible (3% du total), ils sont confinés en site géologique profond, et leur radiotoxicité diminue fortement après quelques siècles."

---

**E. Supprimer emails :**

❌ **IMPACT NÉGLIGEABLE**

**Données :**
- 1000 emails supprimés : 3-10 kg CO2eq (estimation haute)
- Garder smartphone 1 an de plus : -25 à -50 kg CO2eq
- **Ratio : ×100 à ×1000**

**Formulation correcte :**
> "Supprimer des emails a un impact marginal (quelques kg CO2eq/an). Allonger la durée de vie de ses équipements est 100-1000× plus efficace."

---

## Exercice 2 : Mesure d'impact d'un site web (20 min)

### Objectif
Évaluer l'empreinte environnementale d'un site web avec outils gratuits

### Matériel nécessaire
- Ordinateur + connexion internet
- Navigateur (Chrome/Firefox)

### Sites à tester (au choix)
1. Site d'actualité : lemonde.fr
2. Site e-commerce : amazon.fr
3. Site institutionnel : education.gouv.fr
4. Votre propre site (si applicable)

### Étapes

**1. Website Carbon Calculator**
- Aller sur [websitecarbon.com](https://www.websitecarbon.com/)
- Entrer URL du site
- Noter résultats :
  - g CO2/visite
  - Propreté (%ile)
  - Estimation visites/an

**2. PageSpeed Insights**
- Aller sur [pagespeed.web.dev](https://pagespeed.web.dev/)
- Entrer URL
- Noter scores :
  - Performance (0-100)
  - Accessibilité
  - Bonnes pratiques
  - Suggestions amélioration (top 3)

**3. Extension GreenIT-Analysis** (si Chromium)
- Installer extension
- Visiter page
- Cliquer extension
- Noter :
  - EcoIndex (A-G)
  - Nb requêtes
  - Poids page (Mo)
  - Nb éléments DOM

### Analyse

**Questions :**
1. Quels sont les 3 plus gros leviers d'optimisation identifiés ?
2. Quel serait le gain estimé (g CO2) si ces optimisations étaient appliquées ?
3. Ces optimisations amélioreraient-elles aussi l'expérience utilisateur ? Comment ?

### Exemple de résultats attendus

**Site Le Monde (exemple hypothétique) :**
- Website Carbon : 2,5 g CO2/visite (plus propre que 65% sites)
- PageSpeed : Performance 45/100 (médiocre)
  - Suggestions : compresser images, réduire JS, lazy loading
- GreenIT : EcoIndex D, 180 requêtes, 3,2 Mo, 1850 éléments DOM

**Optimisations prioritaires :**
1. Compression images (-40% poids)
2. Lazy loading images hors viewport (-30 requêtes)
3. Minification JS/CSS (-15% poids code)

**Gain estimé :** -1 g CO2/visite (-40%) + amélioration temps chargement (-2s)

---

## Exercice 3 : Ébauche de stratégie RSE (cas pratique - 20 min)

### Contexte

**Entreprise fictive : "TechFlow"**
- Secteur : Développement logiciel (SaaS)
- Taille : 50 salariés
- CA : 5 M€/an
- Locaux : 1 bureau (500 m²)
- Clientèle : B2B (PME françaises)

**Situation actuelle :**
- Pas de stratégie RSE formalisée
- Flotte : 10 véhicules thermiques
- Serveurs : Hébergés chez OVH (France)
- Matériel : Renouvellement tous les 3 ans
- Télétravail : 2 jours/semaine
- Sensibilisation : Aucune

**Demande direction :**
Proposer 5 actions concrètes, chiffrées, réalistes pour réduire empreinte carbone de 30% en 3 ans.

### Consigne (travail en groupe 2-3 personnes)

**1. Identifier postes d'émissions principaux**
Estimer répartition (%) :
- Terminaux (fabrication + usage)
- Serveurs/hébergement
- Déplacements
- Locaux (chauffage, électricité)
- Autres

**2. Proposer 5 actions concrètes**

Pour chaque action, préciser :
- Description
- Réduction estimée (kg CO2eq/an)
- Coût (€)
- Délai de mise en œuvre
- Difficulté (1-5)

**3. Prioriser les actions**
Critères : Impact × Faisabilité / Coût

---

### Exemple de correction

**1. Estimation postes émissions (TechFlow) :**

| Poste | Part estimée | Détail calcul |
|-------|-------------|---------------|
| **Terminaux** | 45% | 50 employés × 300 kg CO2eq/ordinateur/an (fabrication+usage) = 15 tonnes |
| **Déplacements** | 30% | 10 véhicules × 12 000 km/an × 0,2 kg CO2/km = 24 tonnes + train + avion = 30 tonnes |
| **Locaux** | 15% | 500 m² × 50 kWh/m²/an × 0,06 kg CO2/kWh = 1,5 tonnes + gaz chauffage = 15 tonnes |
| **Serveurs** | 8% | Hébergement OVH : impact faible (mutualisé + mix FR bas-carbone) = 8 tonnes |
| **Autres** | 2% | Fournitures, consommables = 2 tonnes |
| **TOTAL** | 100% | **~100 tonnes CO2eq/an** |

**Objectif : -30% en 3 ans = -30 tonnes = 70 tonnes CO2eq/an**

---

**2. 5 Actions proposées :**

**ACTION 1 : Allonger durée de vie équipements (3 → 5 ans)**
- Réduction : **-10 tonnes CO2eq/an** (-33% poste terminaux)
- Coût : Économie ~50 k€/an (moins de renouvellement)
- Délai : Immédiat (décision politique d'achat)
- Difficulté : ⭐⭐ (résistance utilisateurs "vieux PC")
- **ROI : Excellent (gain financier + environnemental)**

**ACTION 2 : Politique achat reconditionné (50% parc)**
- Réduction : **-3 tonnes CO2eq/an**
- Coût : Économie ~15 k€/an
- Délai : 6 mois (sourcing, test)
- Difficulté : ⭐⭐
- **ROI : Très bon**

**ACTION 3 : Flotte automobile → électrique (10 véhicules)**
- Réduction : **-12 tonnes CO2eq/an** (thermique 200g/km → VE 50g/km, 12 000 km/an)
- Coût : +100 k€ (achat) mais -20 k€/an (carburant vs élec)
- Délai : 2 ans (remplacement progressif)
- Difficulté : ⭐⭐⭐ (coût initial, autonomie)
- **ROI : Moyen (5 ans amortissement)**

**ACTION 4 : Télétravail 3j/semaine (au lieu de 2)**
- Réduction : **-5 tonnes CO2eq/an** (trajets domicile-travail)
- Coût : Neutre (économie locaux compensée par équipements)
- Délai : 3 mois (accord RH)
- Difficulté : ⭐⭐⭐ (management, culture)
- **ROI : Bon (satisfaction salariés bonus)**

**ACTION 5 : Éco-conception services SaaS (optimisation code/serveurs)**
- Réduction : **-2 tonnes CO2eq/an** (réduction besoins serveurs -25%)
- Coût : Temps dev (~10 j/h) = ~15 k€
- Délai : 12 mois (refactoring progressif)
- Difficulté : ⭐⭐⭐⭐ (technique, priorisation backlog)
- **ROI : Moyen (+ réduction coûts hébergement ~3 k€/an)**

---

**TOTAL RÉDUCTION : -32 tonnes CO2eq/an (-32% vs objectif -30%) ✅**

**Investissement net : +100 k€ initiaux**
**Économies annuelles : 30-50 k€/an**
**Retour investissement : ~2-3 ans**

---

**3. Priorisation recommandée :**

1. **Action 1** (Allonger durée de vie) → Impact max, coût négatif (économie)
2. **Action 2** (Reconditionné) → Impact bon, coût négatif
3. **Action 4** (Télétravail) → Impact moyen, faisabilité haute, co-bénéfices
4. **Action 3** (Flotte électrique) → Impact élevé, faisabilité moyenne, coût amorti
5. **Action 5** (Éco-conception) → Impact faible direct, valeur long terme + image

---

## Exercice Bonus : Quiz rapide (5 min)

### 10 questions Vrai/Faux (auto-évaluation)

1. Le CO2 est le seul gaz à effet de serre préoccupant.
2. La fabrication d'un smartphone émet plus de CO2 que 2 ans d'utilisation (France).
3. Le nucléaire émet moins de CO2 que le solaire sur le cycle de vie.
4. Les data centers consomment 10% de l'électricité mondiale.
5. Recycler 100% des déchets électroniques résoudrait le problème des ressources.
6. L'éolien et le solaire ne peuvent jamais dépasser 30% du mix électrique.
7. La température mondiale a augmenté de 1,1°C depuis l'ère préindustrielle.
8. Supprimer 1000 emails équivaut à arrêter sa voiture pendant 1 semaine.
9. La France a un mix électrique parmi les moins carbonés au monde.
10. Il existe un consensus scientifique (>99%) sur l'origine anthropique du réchauffement.

### Réponses

1. **FAUX** - CH4 (méthane) est 84× plus puissant sur 20 ans
2. **VRAI** - 50-100 kg (fabrication) vs 10-20 kg (2 ans usage France)
3. **VRAI** - Nucléaire ~12 g CO2eq/kWh, Solaire ~45 g
4. **FAUX** - ~1-1,5% (chiffre souvent cité : 10%, erreur du Shift Project initiale)
5. **FAUX** - Recyclage ne récupère que 50-70% matériaux, certains perdus définitivement
6. **FAUX** - Danemark ~80% éolien, techniquement possible avec stockage/interconnexions
7. **VRAI** - +1,45°C en 2023 (vs 1850-1900)
8. **FAUX** - 1000 emails ~3-10 kg CO2, voiture 1 semaine ~50-100 kg (ratio ×10-30)
9. **VRAI** - ~60 g CO2eq/kWh (nucléaire+hydro), top 5 mondial
10. **VRAI** - 99,9% études peer-reviewed convergent (Cook et al. 2021, IPCC AR6)

**Score ≥8/10 : Excellent! Vous maîtrisez les ordres de grandeur**
**Score 6-7/10 : Bon, quelques révisions recommandées**
**Score <6/10 : Relire modules, attention aux chiffres souvent cités mais faux**

---

## Conclusion exercices pratiques

**Compétences développées :**
- ✅ Analyse critique d'affirmations courantes
- ✅ Utilisation d'outils de mesure concrets
- ✅ Application méthodologie RSE sur cas réel
- ✅ Priorisation actions selon impact/coût/faisabilité

**Message final :**
> La mise en pratique révèle souvent que les actions les plus efficaces ne sont pas les plus visibles ou "sexy". La rigueur méthodologique et les ordres de grandeur permettent de dépasser les idées reçues et d'agir efficacement.

---

**→ Retour au [README](README.md)**
