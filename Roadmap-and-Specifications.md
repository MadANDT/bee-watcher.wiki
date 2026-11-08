# Ruche connectée – Feuille de route et cahier des charges

Nov 11, 2026 - @MatteoANDT

## 1. Contexte et objectifs

L'objectif est de transformer un projet scolaire IoT (ruche connectée STM32WL / LoRaWAN / The Things Network) en un produit vitrine déployé en ligne, livré d'ici le 30 décembre 2026 (la fin du dernier sprint reste fixée au 13 décembre ; la fin de décembre sert de marge), qui prouve des compétences full-stack, base de données et DevOps.

**Ce que le projet doit démontrer**

- Une chaîne complète, du capteur à l'écran : électronique, LoRaWAN, webhook, API, base de données, interface, jumeau 3D.
- Une approche ingénieur : architecture documentée, tests, conteneurs, déploiement reproductible.
- Une sensibilité développement durable : biodiversité, suivi non invasif des colonies d'abeilles, ruche autonome en énergie solaire.

**Périmètre « produit vitrine »**

- Dans le périmètre : tableau de bord d'une ruche (et de quelques ruches simulées), historique des mesures, alertes simples, pages d'information sur l'apiculture, jumeau numérique 3D, déploiement Docker puis Kubernetes, démo accessible par un lien.
- Hors périmètre : gestion multi-organisations, facturation, application mobile native, apprentissage automatique avancé, redéveloppement du firmware.
- Principe clé : la démo vit sans dépendre du matériel physique : des jeux de données ouverts déjà enregistrés sont importés dans PostgreSQL. Faute de matériel LoRaWAN, la simulation de trames TTN est écartée du MVP et reportée en bonus (webhook ou MQTT) ; la démo s'appuie sur des données prélevées dans des bases en ligne existantes (candidats retenus : MSPB sur Zenodo et un jeu Kaggle de mesures horaires ; abeilles.ch sert de référence pour l'interface ; DataSuds en attente d'accès).

## 2. Architecture cible

La plateforme se compose de 5 services conteneurisés, dont le webhook TTN en bonus ; pour le MVP, seul l’import de démo écrit les mesures.

&#91;embedded content: architecture cible · 5 services conteneurisés\]

L’interface web et le jumeau 3D (en couleur) ne lisent que l’API, jamais la base directement. Si le bonus TTN est traité, les trames de la vraie ruche passeront par le webhook d’ingestion, qui écrit dans la même base.

## 3. Cahier des charges fonctionnel

Le MVP regroupe 19 exigences réparties en 6 modules ; les 6 exigences « Bonus » ne sont traitées que si le calendrier le permet. Les mesures retenues (température, humidité et pression internes/externes, poids, couvrement nuageux, pluie) suivent les jeux de démo ; batterie et solaire sont reportés avec la chaîne TTN en bonus.

| Réf. | Module | Exigence | Priorité |
| --- | --- | --- | --- |
| F1 | Ingestion | Un script d'import (Python, pandas) charge les jeux de démo (Kaggle, MSPB) dans PostgreSQL : nettoyage, normalisation des unités, rejouable | MVP |
| F2 | Ingestion | Modèle de mesures commun et documenté : température interne/externe (°C), humidité interne/externe (%), pression interne/externe (Pa), poids (kg), couvrement nuageux (%), pluie (0/1) | MVP |
| F3 | Ingestion | Séries de démo complétées si besoin par des données synthétiques réalistes (poids, cycle jour/nuit, événement d'essaimage), car les jeux retenus n'ont pas tous de poids | MVP |
| F4 | Ingestion | Chaîne TTN : webhook (JSON uplink\_message) avec décodage des octets testé, ou récupération via MQTT ; rejeu de trames réelles, mesures batterie et solaire | Bonus |
| F5 | Base de données | Schéma PostgreSQL : ruches, capteurs, mesures, alertes, utilisateurs, avec migrations versionnées | MVP |
| F6 | Base de données | Index et requêtes d'agrégation (moyenne horaire/journalière) performantes sur plusieurs mois de données | MVP |
| F7 | Base de données | Extension TimescaleDB pour les séries temporelles | Bonus |
| F8 | API | API REST : liste des ruches, détail, dernières mesures, historique filtré par période, alertes | MVP |
| F9 | API | Documentation OpenAPI / Swagger générée automatiquement | MVP |
| F10 | API | Authentification simple (compte démo en lecture, compte apiculteur) | MVP |
| F11 | API | Règles d'alerte : poids qui chute brutalement (essaimage possible), température ou humidité hors plage | MVP |
| F12 | Interface web | Tableau de bord : état courant, courbes sur 24 h / 7 j / 30 j pour chaque mesure | MVP |
| F13 | Interface web | Liste des ruches et vue détail, affichage des alertes | MVP |
| F14 | Interface web | Design responsive (mobile, tablette, bureau), thème clair ; charte graphique cohérente | MVP |
| F15 | Interface web | Mode sombre, bilingue FR/EN | Bonus |
| F16 | Pages apiculture | 4 à 6 pages éditoriales : cycle de vie de la colonie, rôle des abeilles dans la biodiversité, menaces (varroa, frelon asiatique, pesticides), ce que mesurent les capteurs et pourquoi | MVP |
| F17 | Pages apiculture | Page « Le projet » : schéma de la chaîne technique, électronique, énergie solaire, enjeux de développement durable | MVP |
| F18 | Jumeau 3D | Modèle 3D de la ruche (corps, hausses, toit, panneau solaire) navigable à la souris et au toucher | MVP |
| F19 | Jumeau 3D | Couleurs et indicateurs liés aux dernières mesures (température, humidité, poids) ; clic sur un élément pour afficher sa donnée | MVP |
| F20 | Jumeau 3D | Curseur temporel pour rejouer l'évolution passée de la ruche | Bonus |
| F21 | Jumeau 3D | Chargement d'un modèle glTF modélisé sous Blender | Bonus |
| F22 | Déploiement | `docker compose up` lance toute la plateforme (base, API, web, import de démo) en une commande | MVP |
| F23 | Déploiement | Manifestes Kubernetes (Deployments, Services, Ingress, Secrets, base en StatefulSet) testés sur un cluster local | MVP |
| F24 | Déploiement | Pipeline CI : tests, build des images, publication sur un registre | MVP |
| F25 | Déploiement | Démo publique en ligne avec HTTPS | Bonus |

## 4. Choix techniques et exigences non fonctionnelles

La stack recommandée privilégie des technologies très demandées en entreprise, tout en restant réalisable seul en 6 semaines. Pour ce premier projet, l'API est écrite en Python avec FastAPI ; Spring Boot pourra faire l'objet d'un second projet.

| Couche | Recommandation | Pourquoi |
| --- | --- | --- |
| API REST | FastAPI (Python 3.12) + SQLAlchemy + Alembic | Rapide à écrire, documentation OpenAPI native, validation des données par typage |
| Base de données | PostgreSQL 16 (TimescaleDB en bonus) | Standard du marché, bon support des séries temporelles |
| Interface web | React + TypeScript + Vite, graphiques avec Recharts | Écosystème large, bonne base pour le 3D |
| Jumeau 3D | Three.js via React Three Fiber, modèle construit en primitives | Aucune dépendance à un modèle externe, rendu dans le navigateur |
| Pages apiculture | Pages MDX ou Markdown intégrées à l'application | Contenu facile à écrire et à versionner |
| Import de démo | Script Python (pandas) en conteneur dédié | Charge et normalise les jeux de démo (Kaggle, MSPB) dans PostgreSQL |
| Conteneurs | Docker, Docker Compose, images multi-étapes | Démarrage en une commande |
| Orchestration | Kubernetes via kind ou k3s, manifestes YAML (Helm en bonus) | Réaliste, gratuit, reproductible en local |
| CI/CD | GitHub Actions + registre GHCR | Gratuit pour un dépôt public |
| Hébergement démo | VPS économique avec Docker Compose ou k3s, ou service cloud gratuit | Évite le coût d'un cluster managé |

**Exigences non fonctionnelles**

- Qualité : tests unitaires sur le décodage et les règles d'alerte, 1 à 2 tests d'intégration sur l'API, couverture indicative supérieure à 60 %.
- Performance : tableau de bord affiché en moins de 2 s sur 30 jours de données agrégées.
- Sécurité : aucun secret dans le dépôt (variables d'environnement, Secrets Kubernetes), mots de passe hachés, jeton de webhook TTN vérifié, CORS restreint.
- Accessibilité et sobriété : contrastes conformes, images légères, page d'accueil sous 1 Mo ; cohérent avec le message de développement durable.
- Documentation : README avec schéma d'architecture, commande de démarrage, captures d'écran et GIF de démo ; dépôt public sur GitHub.

## 5. Feuille de route

Six sprints, dont le premier dure dix jours, s'achèvent le 13 décembre ; la livraison est fixée au 30 décembre, avec un produit complet hors 3D dès le 22 novembre.

&#91;embedded content: feuille de route · 6 sprints, 4 jalons\]

La semaine 6 est volontairement légère (finitions, documentation, vidéo) ; la période du 14 au 30 décembre sert de marge. Si un sprint dérape, on abandonne d’abord les tâches « bonus » de la liste ci-dessous, jamais les jalons.

## 6. Liste des tâches

Chaque tâche porte le sprint prévu (S1 à S6, voir la feuille de route) ; les tâches marquées « bonus » sont à sauter en premier en cas de retard.

### Cadrage et dépôt (S1)

- [ ] Créer le dépôt GitHub public (monorepo : `api`, `web`, `simulator`, `deploy`, `docs`) avec licence et .gitignore
- [ ] Rédiger le README initial, figer ce cahier des charges et l'intégrer au Wiki du dépôt
- [ ] Bonus : exporter 1 à 2 jours de trames réelles de TTN et noter le format du payload
- [ ] Figer la liste des mesures et leurs unités (voir F2), et inspecter les jeux de démo retenus (MSPB sur Zenodo, jeu Kaggle de températures et humidité horaires ; DataSuds en attente d'accès) : variables, trous dans les séries, licences

### Base de données et ingestion (S1)

- [ ] Concevoir le modèle de données (schéma entité-relation)
- [ ] Écrire les migrations (ruches, capteurs, mesures, alertes, utilisateurs)
- [ ] Lancer PostgreSQL via Docker Compose avec données de démo
- [ ] Bonus : webhook d'ingestion TTN avec validation du jeton, ou récupération via MQTT
- [ ] Bonus : décodeur de payload TTN et ses tests unitaires
- [ ] Écrire le script d'import des données de démo (Kaggle, MSPB) avec pandas : nettoyage, unités, 3 à 5 ruches, séries synthétiques pour le poids

### API (S2)

- [ ] Endpoints ruches, dernières mesures, historique avec agrégation horaire/journalière
- [ ] Authentification (compte démo en lecture seule et compte apiculteur)
- [ ] Moteur de règles d'alerte (poids, température, batterie) avec tests
- [ ] Documentation OpenAPI et gestion propre des erreurs
- [ ] Tests d'intégration de l'API avec une base de test éphémère
- [ ] Bonus : TimescaleDB et agrégats continus

### Interface web (S3)

- [ ] Maquettes simples (3 écrans : accueil, tableau de bord, ruche) et charte graphique
- [ ] Initialiser le projet React, la navigation et le client d'API typé
- [ ] Tableau de bord : indicateurs courants, courbes 24 h / 7 j / 30 j, alertes
- [ ] Vue batterie et production solaire
- [ ] Rédiger et intégrer 4 à 6 pages sur l'apiculture et la biodiversité, avec sources citées
- [ ] Page « Le projet » avec schéma de la chaîne technique
- [ ] Responsive, accessibilité de base, audit Lighthouse
- [ ] Bonus : mode sombre et version anglaise

### Jumeau numérique 3D (S4)

- [ ] Prototype Three.js : scène, lumière, caméra orbitale
- [ ] Modélisation de la ruche en primitives (corps, hausses, toit, support, panneau solaire)
- [ ] Liaison aux données : couleur selon la température, jauge de poids, indicateur de batterie
- [ ] Interactions : survol, clic sur un élément, fiche de détail
- [ ] Intégration dans l'interface et optimisation des performances sur mobile
- [ ] Bonus : curseur temporel de rejeu ; modèle glTF Blender

### Conteneurisation, Kubernetes et CI (S5)

- [ ] Dockerfiles multi-étapes pour l'API, le web et le simulateur
- [ ] Docker Compose complet avec healthchecks
- [ ] Cluster local (kind ou k3s) et manifestes : Deployments, Services, ConfigMap, Secrets, StatefulSet PostgreSQL, Ingress
- [ ] Pipeline GitHub Actions : tests, build, publication des images
- [ ] Déployer la démo publique avec HTTPS (bonus selon le budget)
- [ ] Bonus : chart Helm ou Kustomize

### Finitions et portfolio (S6)

- [ ] Corriger les bugs, passer en revue les alertes et les cas limites
- [ ] Compléter le README : architecture, démarrage rapide, captures, GIF
- [ ] Enregistrer une vidéo de démo de 60 à 90 secondes
- [ ] Rédiger la fiche projet du portfolio (problème, solution, stack, apprentissages)
- [ ] Mettre à jour la ligne « Développeur IoT et capteur » du CV avec le lien de la démo

## 7. Risques, plan de repli et intégration au portfolio

Le risque principal est le calendrier : 6 semaines de sprints (plus la marge jusqu'au 30 décembre) pour 4 chantiers techniques, dont 2 nouveaux pour vous si vous découvrez Kubernetes et Three.js. La parade est de livrer un projet complet de bout en bout dès la fin du sprint 3, puis d'enrichir.

| Risque | Impact | Parade |
| --- | --- | --- |
| Kubernetes prend plus de temps que prévu | Livraison de la démo retardée | Docker Compose reste la démo publique ; Kubernetes est validé en local avec kind et documenté |
| Jumeau 3D trop ambitieux | Sprint 4 dépassé | Rester en primitives Three.js, abandonner le curseur temporel et le modèle Blender |
| Pas de matériel ni de données réelles disponibles | Démo peu crédible | Données de démo importées de jeux ouverts dès S1 ; webhook TTN et trames réelles en bonus |
| Contenu apiculture long à rédiger | Pages en retard | Limiter à 4 pages, 300 à 500 mots chacune, sources citées ; relecture en S6 |
| Dispersion des fonctionnalités | MVP incomplet | Ne démarrer un Bonus que si les tâches MVP du sprint sont cochées |
| Coût d'hébergement | Démo hors ligne | Démo sur VPS économique ou offre gratuite ; vidéo et captures en secours |

**Intégration au portfolio**

- Un lien unique vers la démo en ligne (compte démo en lecture seule) et un lien vers le dépôt GitHub.
- Une fiche projet en 5 blocs : contexte et enjeux, architecture (schéma), fonctionnalités, difficultés rencontrées, apprentissages.
- Une vidéo ou un GIF de 60 à 90 secondes, avec le jumeau 3D en vedette.
- Intégration possible dans une page de portfolio par `iframe`, ou simple carte avec capture d'écran et bouton vers la démo.
- Une ligne de CV mise à jour : « Développeur IoT et capteur » avec la stack et le lien de la démo.
