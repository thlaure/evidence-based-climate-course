# Module 5 : Éco-conception - Principes et pratiques

**Durée :** 45 minutes
**Objectif :** Appliquer les principes d'éco-conception de manière mesurable et efficace

---

## Introduction : Au-delà du "green IT"

L'éco-conception numérique n'est pas une mode ou un label marketing. C'est l'application de la méthode scientifique et des données factuelles pour réduire l'impact environnemental tout en améliorant la qualité des services numériques.

**Rappel du Module 4 :**
- 80% impact = terminaux (fabrication)
- Levier principal = allonger durée de vie
- Éco-conception logicielle = contribution à cet objectif

---

## 1. Définition et périmètre

### 1.1 Définition (ISO 14062)

> "Intégration des aspects environnementaux dans la conception et le développement de produits."

**Appliqué au numérique :**
- Réduire ressources nécessaires (CPU, RAM, stockage, bande passante)
- Augmenter compatibilité avec matériel ancien
- Faciliter maintenance et évolution
- Optimiser cycle de vie complet

### 1.2 Les 3 piliers de l'éco-conception numérique

```
FONCTIONNALITÉS ←→ PERFORMANCE ←→ IMPACT
      ↑                ↑              ↑
   Sobriété      Efficacité      Mesurabilité
```

**1. Sobriété fonctionnelle**
- Questionner utilité de chaque fonctionnalité
- Prioriser besoins réels vs désirs
- Éviter feature creep

**2. Efficacité technique**
- Optimiser code, algorithmes, ressources
- Choisir technologies appropriées
- Minimiser gaspillage

**3. Mesurabilité**
- Métriques objectives
- Suivi évolution
- Transparence méthodologique

---

## 2. Méthodologie : Appliquer l'ACV au numérique

### 2.1 Périmètre d'une ACV service numérique

**Les 3 tiers (rappel Module 4) :**

| Tier | Phase fabrication | Phase usage |
|------|-------------------|-------------|
| **Terminaux** | 65-70% impact | 8-10% impact |
| **Réseaux** | 2-3% impact | 3-4% impact |
| **Data centers** | 5-8% impact | 8-10% impact |

**Leviers d'action par tier :**

**Terminaux :**
- ✅ Compatibilité matériel ancien (impact fabrication amorti)
- ✅ Optimisation front-end (moins de CPU/RAM)
- ✅ Réduction poids pages (moins de bande passante)

**Réseaux :**
- ✅ Compression données
- ✅ Cache intelligent
- ✅ Réduction requêtes HTTP

**Data centers :**
- ✅ Optimisation algorithmes (moins de calcul)
- ✅ Choix hébergeur bas-carbone
- ✅ Dimensionnement adapté

### 2.2 Métriques de mesure

**Frontend (pages web) :**
- Poids total (Mo)
- Nombre requêtes HTTP
- Complexité DOM (nombre éléments)
- Temps chargement (s)
- **→ EcoIndex (A-G)** synthèse normalisée

**Backend (serveurs) :**
- Temps CPU par requête (ms)
- Mémoire utilisée (Mo)
- Nombre requêtes DB par transaction
- Taux cache-hit (%)

**Outils (rappel Module 7) :**
- Website Carbon Calculator
- GreenIT-Analysis
- PageSpeed Insights
- Lighthouse

---

## 3. Bonnes pratiques front-end (basées sur données)

### 3.1 Images et médias

**Impact mesuré :**
- Images = 50-70% du poids moyen d'une page web
- Optimisation images = levier n°1

**Actions concrètes (par ordre d'impact) :**

| Action | Gain typique | Difficulté |
|--------|--------------|------------|
| **Compression images** | -40-60% poids | ⭐ Facile |
| **Format moderne (WebP/AVIF)** | -25-35% vs JPEG | ⭐⭐ Moyen |
| **Lazy loading** | -30% requêtes initiales | ⭐ Facile |
| **Responsive images** | -20-50% selon device | ⭐⭐⭐ Complexe |
| **Éviter vidéos auto-play** | -100% si pas vue | ⭐ Facile |

**Exemple chiffré :**
Page e-commerce avant : 3,5 Mo (dont 2,8 Mo images)
- Compression : 2,8 Mo → 1,4 Mo
- WebP : 1,4 Mo → 1,0 Mo
- Lazy loading : chargement initial -60%
**Total après : 1,0 Mo (-71%)**

### 3.2 JavaScript et CSS

**Constat :** JavaScript = 2ème poste de poids + impact CPU fort

**Actions mesurables :**

| Pratique | Impact | Mesure |
|----------|--------|--------|
| **Éviter librairies lourdes inutiles** | -50-200 Ko/lib | Bundlephobia |
| **Tree shaking** | -20-40% JS non utilisé | Webpack/Vite |
| **Minification** | -30-40% taille | Automatisable |
| **Defer/async scripts** | Temps chargement -20-50% | Lighthouse |
| **CSS critique inline** | First paint -30-50% | Critical CSS |

**Exemple décision éclairée :**

Besoin : requêtes AJAX

Option A : jQuery (30 Ko gzippé)
Option B : Fetch API native (0 Ko)

Impact sur 100 000 visiteurs/mois :
- Bande passante : 3 Go économisés
- CPU serveur : -10% (moins de parsing JS)
- Temps chargement utilisateur : -0,3s
**→ Choix : Fetch API (sauf si besoin autres fonctions jQuery)**

### 3.3 Fonts (polices)

**Données :**
- Font personnalisée : 50-300 Ko
- Font système : 0 Ko

**Options par ordre d'impact :**
1. Utiliser fonts système (Arial, Helvetica, etc.) → 0 Ko
2. Variable fonts (1 fichier vs 4-6) → -60-80%
3. Sous-setting (caractères utilisés uniquement) → -50-70%
4. Font-display: swap (éviter FOIT) → meilleure UX

**Décision :** Évaluer si font custom justifie +100-300 Ko

---

## 4. Bonnes pratiques back-end

### 4.1 Algorithmes et complexité

**Big O notation (rappel informatique) :**

| Complexité | Temps (n=1000) | Temps (n=1M) | Exemple |
|------------|----------------|--------------|---------|
| **O(1)** | 1 µs | 1 µs | Hash table lookup |
| **O(log n)** | 10 µs | 20 µs | Recherche dichotomique |
| **O(n)** | 1 ms | 1 s | Parcours tableau |
| **O(n log n)** | 10 ms | 20 s | Tri efficace |
| **O(n²)** | 1 s | 11 jours | Double boucle naïve |

**Impact concret :**
API avec 1000 req/s, algorithme O(n²) vs O(n log n)
- O(n²) : 1000 req × 1s = 1000s CPU/s → **Impossible**
- O(n log n) : 1000 req × 10ms = 10s CPU/s → Faisable avec 10-15 cœurs

**→ Optimiser algorithmes = réduire besoins serveurs = moins de fabrication matériel**

### 4.2 Base de données

**Requêtes SQL optimisées :**

❌ **Anti-pattern (N+1 queries) :**
```sql
SELECT * FROM users;  -- 1 requête
-- Puis pour chaque user :
SELECT * FROM orders WHERE user_id = ?;  -- N requêtes
-- Total : 1 + N requêtes
```

✅ **Optimisé (JOIN) :**
```sql
SELECT users.*, orders.*
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
-- Total : 1 requête
```

**Impact mesuré (1000 users) :**
- N+1 : 1001 requêtes, ~5s
- JOIN optimisé : 1 requête, ~50ms
**Gain : ×100 performance, -99% charge DB**

**Autres optimisations mesurables :**
- Index sur colonnes filtrées : ×10-100 vitesse
- SELECT champs nécessaires (vs SELECT *) : -20-50% données transférées
- LIMIT sur requêtes liste : évite surcharge mémoire
- Connection pooling : -30-50% overhead connexion

### 4.3 Cache et mise en cache

**Hiérarchie du cache (du plus proche au plus loin) :**

| Niveau | Vitesse | Économie | Mise en œuvre |
|--------|---------|----------|---------------|
| **Browser cache** | < 1ms | ⭐⭐⭐⭐⭐ | HTTP headers (Cache-Control) |
| **CDN cache** | 10-50ms | ⭐⭐⭐⭐ | Cloudflare, Fastly |
| **App cache (Redis)** | 1-5ms | ⭐⭐⭐ | Redis, Memcached |
| **DB query cache** | 10-50ms | ⭐⭐ | MySQL query cache, Postgres |

**Exemple mesuré (page produit e-commerce) :**
- Sans cache : 500ms génération (200 requêtes DB)
- Avec Redis (24h TTL) : 5ms pour 99% requêtes
- **Impact : -99% charge serveur, -99% charge DB**

**Règle :** Cacher tout ce qui peut l'être avec TTL adapté au besoin métier

---

## 5. Choix d'hébergement

### 5.1 Critères de sélection

**PUE (Power Usage Effectiveness) :**
- Mesure efficacité énergétique data center
- PUE = Énergie totale / Énergie IT
- Objectif : PUE < 1,3 (bon), < 1,2 (excellent)

**Mix énergétique :**
- OVH France (Strasbourg) : mix FR ~60 g CO2/kWh, PUE 1,1-1,3
- AWS Europe (Irlande) : mix IE ~300 g CO2/kWh, PUE 1,2
- Hetzner (Allemagne) : mix DE ~380 g CO2/kWh, PUE 1,3
**→ Facteur ×5-6 d'écart carbone selon localisation**

### 5.2 Dimensionnement adapté

**Sur-provisioning typique :**
- CPU : 80-90% inutilisé (pics rares)
- RAM : 60-70% inutilisée
- Stockage : 50-60% non utilisé

**Solutions :**
- Auto-scaling (ajustement automatique charge)
- Serverless (paiement à l'usage réel)
- Conteneurisation (meilleur taux utilisation)

**Exemple mesuré :**
Site vitrine, 10 000 visites/mois
- Serveur dédié (toujours allumé) : 50W × 24h × 30j = 36 kWh/mois
- Serverless (temps exécution réel) : ~0,5 kWh/mois
**Économie : ×72 (mais coût € parfois supérieur)**

---

## 6. ROI de l'éco-conception (données empiriques)

### 6.1 Bénéfices mesurés

**Performance :**
- Temps chargement -50% → Taux conversion +10-20% (source : Google)
- Chaque 100ms délai → -1% conversion (Amazon)

**Coûts :**
- Bande passante -40% → -40% coûts CDN
- Besoins serveurs -30% → -30% coûts hébergement

**SEO :**
- PageSpeed score +20 points → +5-10% trafic organique

**Accessibilité :**
- RGAA compatible → +10-15% audience potentielle (personnes handicap)

### 6.2 Cas d'étude (source GreenIT.fr)

**LinkedIn - Refonte éco-conçue :**
- Temps serveur / ×100
- Consommation bande passante ÷2
- Compatibilité anciens devices +40%
- **ROI : Économies infrastructure > coûts refonte en < 1 an**

**BBC - Optimisation pages :**
- Poids pages -80% (5 Mo → 1 Mo)
- Temps chargement ÷3
- Trafic mobile (pays faible débit) +25%

---

## 7. Limites et compromis de l'éco-conception

### 7.1 Limites techniques

**Cas où optimisation difficile :**
- Applications temps réel (visio, gaming) : latence critique
- Traitement données massives : puissance nécessaire
- Fonctionnalités complexes : arbitrage fonctionnalité/impact

**Exemple :** Modèles IA génératifs
- GPT-4 : ~1 GWh entraînement (≈ 400 tonnes CO2)
- Utilité réelle vs coût environnemental : débat ouvert

### 7.2 Compromis fonctionnalité/impact

**Pas toujours binaire :**
- Vidéo auto-play : impact élevé, utilité marketing (mesurable)
- Animations riches : impact moyen, UX améliorée (subjectif)
- Analytics détaillés : impact faible, valeur métier (dépend business)

**Méthode décision :**
1. Mesurer impact
2. Mesurer valeur métier
3. Comparer alternatives moins impactantes
4. Décider en connaissance de cause

### 7.3 Effet rebond (rappel Module 4)

**Optimiser ≠ Réduire consommation totale**

Si site ×2 plus rapide → utilisateurs restent ×2 plus longtemps → consommation stable

**Mitigation :** Sobriété fonctionnelle en complément d'efficacité

---

## 8. Référentiels et standards

### 8.1 RGESN (France)

**Référentiel Général d'Écoconception de Services Numériques**
- 79 critères
- 8 catégories (stratégie, spécifications, architecture, UX/UI, contenus, frontend, backend, hébergement)
- Niveaux conformité : Bronze (50%), Argent (75%), Or (90%)

**Exemple critères :**
- 2.1 : Limiter nombre de requêtes HTTP
- 3.3 : Proposer mode sombre (économie énergie écran OLED)
- 7.1 : Minifier CSS/JS
- 8.2 : Choisir hébergeur avec PUE < 1,5

### 8.2 GR491 (INR - 491 bonnes pratiques)

Plus exhaustif que RGESN, catégorisé par métier :
- Product Owner : définir besoins, prioriser fonctionnalités
- UX Designer : parcours optimisés, dark patterns évités
- Développeur : code optimisé, bonnes pratiques
- Ops : hébergement, monitoring

**Disponible :** [gr491.isit-europe.org](https://gr491.isit-europe.org/)

---

## 9. Messages clés et actions prioritaires

### 9.1 Hiérarchie d'actions (par impact)

**Priorité 1 (⭐⭐⭐⭐⭐) :**
1. Supprimer fonctionnalités inutilisées (analytics → <5% utilisation)
2. Optimiser images (compression, formats modernes)
3. Limiter dépendances JS (choisir bibliothèques légères)

**Priorité 2 (⭐⭐⭐⭐) :**
4. Optimiser algorithmes (complexité Big O)
5. Mise en cache agressive
6. Lazy loading ressources

**Priorité 3 (⭐⭐⭐) :**
7. Choisir hébergeur bas-carbone
8. Minification/compression
9. Optimisation requêtes DB

**Priorité 4 (⭐⭐) :**
10. Dark mode
11. Pré-chargement sélectif
12. Service Workers

### 9.2 Éviter le "green washing"

❌ **Faux éco-conception :**
- Ajouter logo "site vert" sans mesures concrètes
- Acheter compensations carbone sans réduire
- Communiquer sur efforts marginaux (emails) en ignorant priorités

✅ **Vraie éco-conception :**
- Mesures avant/après avec outils
- Transparence méthodologie
- Focus sur leviers réels (images, JS, algorithmes)
- Amélioration continue mesurable

### 9.3 Co-bénéfices de l'éco-conception

**Corrélations positives (données empiriques) :**
- Performance ↑ → Conversion ↑
- Accessibilité ↑ → Audience ↑
- Optimisation ↑ → Coûts infra ↓
- Code simple ↑ → Maintenabilité ↑

**→ Éco-conception = qualité logicielle**

---

## Conclusion du module

**Vous devriez maintenant :**
- ✅ Comprendre la méthodologie ACV appliquée au numérique
- ✅ Connaître les bonnes pratiques mesurables (frontend/backend)
- ✅ Savoir prioriser actions selon impact réel
- ✅ Identifier les limites et compromis
- ✅ Utiliser les référentiels (RGESN, GR491)

**Message final :**
> L'éco-conception n'est pas une contrainte mais une opportunité d'améliorer qualité, performance et pérennité des services numériques. Les données montrent que sites éco-conçus sont généralement aussi meilleurs en UX, accessibilité et coûts.

---

**→ Passez au [Module 6 : RSE - Stratégie et mise en œuvre](06-rse-strategie-mise-en-oeuvre.md)**
