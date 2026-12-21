# Solar System — Pipeline DevSecOps

Application web **Node.js / Express / MongoDB** (affichage du système
solaire) servant de support à un **pipeline CI/CD DevSecOps complet** :
détection de secrets, analyse de composition logicielle (SCA), analyse
statique de code (SAST), scan de vulnérabilités d'image conteneur, et test
dynamique de l'application déployée (DAST), avant déploiement sur
Docker/Kubernetes et EC2.

L'application elle-même est volontairement simple : l'intérêt du dépôt est
la **chaîne de sécurité intégrée au pipeline** (`Jenkinsfile`), qui illustre
une démarche *shift-left* — détecter les vulnérabilités le plus tôt possible
dans le cycle de développement plutôt qu'en production.

> Projet pédagogique : certaines valeurs (IP EC2, image Docker Hub) sont des
> valeurs de démonstration à ne pas réutiliser telles quelles. Les
> identifiants MongoDB ne sont volontairement **pas** versionnés — voir
> [Secrets Kubernetes](#secrets-kubernetes).

---

## Sommaire

- [Objectif du projet](#objectif-du-projet)
- [Architecture](#architecture)
- [Pipeline DevSecOps — vue d'ensemble](#pipeline-devsecops--vue-densemble)
- [Les 5 couches de sécurité du pipeline](#les-5-couches-de-sécurité-du-pipeline)
  - [1. Détection de secrets — Gitleaks](#1-détection-de-secrets--gitleaks)
  - [2. SCA (dépendances) — OWASP Dependency-Check](#2-sca-dépendances--owasp-dependency-check)
  - [3. SAST (code statique) — SonarQube](#3-sast-code-statique--sonarqube)
  - [4. Scan d'image conteneur — Trivy](#4-scan-dimage-conteneur--trivy)
  - [5. DAST (test dynamique) — OWASP ZAP](#5-dast-test-dynamique--owasp-zap)
- [Gates qualité/sécurité : bloquant vs informatif](#gates-qualitésécurité--bloquant-vs-informatif)
- [Reporting & visibilité](#reporting--visibilité)
- [Arborescence du dépôt](#arborescence-du-dépôt)
- [API](#api)
- [Installation & exécution locale](#installation--exécution-locale)
- [Tests & couverture de code](#tests--couverture-de-code)
- [Conteneurisation (Docker)](#conteneurisation-docker)
- [Déploiement Kubernetes](#déploiement-kubernetes)
  - [Secrets Kubernetes](#secrets-kubernetes)
- [Variables d'environnement](#variables-denvironnement)
- [Axes d'amélioration sécurité](#axes-damélioration-sécurité)

---

## Objectif du projet

Démontrer la mise en place d'un pipeline **DevSecOps** de bout en bout sur
une application Node.js réelle (code, dépendances, image, API en
fonctionnement), avec :

- de la sécurité "as code" (configuration des scans versionnée avec le
  pipeline, pas des contrôles manuels) ;
- plusieurs **lignes de défense complémentaires** couvrant des surfaces
  d'attaque différentes (code source, dépendances tierces, image conteneur,
  application exposée) ;
- des **gates de qualité/sécurité** configurables, certains bloquants,
  d'autres volontairement informatifs selon la maturité souhaitée ;
- des rapports exploitables (HTML/JUnit) publiés automatiquement dans
  Jenkins pour chaque étape.

## Architecture

**Architecture applicative :**

```
Navigateur ──HTTP──▶ Express (app.js, port 3000) ──Mongoose──▶ MongoDB Atlas
     ▲                      │
     └── index.html / app-controller.js (servis en statique par Express)
```

- **Frontend** : HTML/CSS/JS statique servi par `express.static`.
- **Backend** : serveur Express unique (`app.js`), routes métier +
  endpoints techniques (health checks, doc OpenAPI).
- **Base de données** : MongoDB Atlas, modélisée via Mongoose.
- **Conteneurisation** : image Docker `node:18-alpine3.17`.
- **Orchestration** : manifestes Kubernetes (`k8s/`).
- **CI/CD** : `Jenkinsfile` déclaratif pilotant build, tests et l'ensemble
  de la chaîne de sécurité décrite ci-dessous.

**Architecture du pipeline DevSecOps :**

![Architecture du pipeline DevSecOps](architecture/Image1.png)

```
GitHub (push code) ──▶ Jenkins (checkout, "scan repo")
   ──▶ [1] Gitleaks (secrets)
   ──▶ [2] OWASP Dependency-Check (SCA)
   ──▶ [3] SonarQube (SAST & Quality Gates)
   ──▶ Docker (build image)
   ──▶ [4] Trivy (image scanning)
   ──▶ Amazon EC2 (déploiement, "running app")
   ──▶ [5] OWASP ZAP (DAST)
   ──▶ Rapports consolidés ──▶ email ──▶ Actor (équipe / développeur)
```

Le pipeline est déclenché automatiquement à chaque `push` sur le dépôt
GitHub. Jenkins orchestre l'ensemble des étapes de bout en bout (checkout,
scans de sécurité, build, scan d'image, déploiement sur EC2, DAST), puis
consolide les rapports générés par chaque outil et les transmet à l'acteur
(développeur/équipe sécurité) — dans ce pipeline de démonstration, cet envoi
correspond au bloc `emailext` présent (mais désactivé) dans le `Jenkinsfile`
(voir [Reporting & visibilité](#reporting--visibilité)).

## Pipeline DevSecOps — vue d'ensemble

```
Commit ──▶ [1] Gitleaks ──▶ Install ──▶ [2] OWASP Dependency-Check ──▶ Tests unitaires
     ──▶ Code Coverage ──▶ [3] SonarQube (SAST + Quality Gate) ──▶ Build image Docker
     ──▶ [4] Trivy (scan image) ──▶ Push Docker Hub ──▶ Deploy EC2 ──▶ [5] OWASP ZAP (DAST)
```

Chaque étape correspond à une phase différente du cycle de vie applicatif,
et donc à une **surface d'attaque différente** :

| # | Étape Jenkins              | Phase SDLC            | Surface couverte                          |
|---|-----------------------------|------------------------|--------------------------------------------|
| 1 | Gitleaks Scan                | Commit / code source   | Secrets commités (clés, mots de passe...)  |
| 2 | OWASP Dependencies Check     | Build (dépendances)    | CVE connues dans les librairies npm        |
| 3 | SAST – SonarQube              | Build (code)           | Qualité, bugs, vulnérabilités dans le code |
| 4 | Trivy Vulnerability Scanner   | Post-build (image)     | OS + librairies de l'image Docker finale   |
| 5 | DAST – OWASP ZAP               | Post-déploiement       | API réellement exposée, en conditions réelles |

Cette combinaison illustre la **défense en profondeur** : un composant
malveillant ou vulnérable qui échappe à un contrôle (ex. une dépendance non
détectée par le SCA) a encore de bonnes chances d'être repéré plus loin dans
la chaîne (scan d'image, DAST).

## Les 5 couches de sécurité du pipeline

### 1. Détection de secrets — Gitleaks

```groovy
gitleaks detect --source ./ \
    --report-path=gitleaks-report.json \
    --report-format=json \
    --exit-code 0
```

- **Ce qu'il fait** : scanne le dépôt (fichiers + historique Git) à la
  recherche de motifs correspondant à des secrets (clés d'API, tokens,
  identifiants de base de données, clés privées…) pour éviter qu'un secret
  commité par erreur ne se retrouve exposé publiquement.
- **Pourquoi en premier** : c'est le contrôle le plus en amont possible —
  un secret qui fuite dans Git reste récupérable même après suppression du
  fichier (il faut réécrire l'historique), d'où l'intérêt de le bloquer dès
  le commit/CI.
- **Configuration actuelle** : `--exit-code 0` → le scan est **informatif**,
  il ne fait pas échouer le build (rapport publié dans Jenkins mais le
  pipeline continue même en cas de détection). `.talismanrc` (voir
  `.gitignore`) indique qu'un second outil de détection de secrets
  (Talisman) a aussi été évalué côté pré-commit.

### 2. SCA (dépendances) — OWASP Dependency-Check

```groovy
dependencyCheck additionalArguments: '''
    --scan ./ --out ./ --format ALL --disableYarnAudit --prettyPrint
''', odcInstallation: 'owasp-dc'

dependencyCheckPublisher failedTotalCritical: 2, pattern: 'dependency-check-report.xml', stopBuild: false
```

- **Ce qu'il fait** : analyse de composition logicielle (*Software
  Composition Analysis*) — identifie les dépendances npm du projet
  (`package.json`/`package-lock.json`) et les confronte à la base NVD (CVE
  connues) pour détecter des versions vulnérables.
- **Seuil configuré** : le build est marqué en échec si **2 vulnérabilités
  critiques ou plus** sont détectées (`failedTotalCritical: 2`), mais
  `stopBuild: false` laisse le pipeline continuer (le résultat du build est
  dégradé sans interrompre l'exécution) — permet de garder de la visibilité
  sur les étapes suivantes plutôt que de stopper net.
- **Complémentaire de Trivy** : Dependency-Check regarde les *dépendances
  applicatives déclarées* (npm) ; Trivy (étape 4) regarde en plus les
  paquets du **système d'exploitation** de l'image finale — les deux se
  recoupent peu.

### 3. SAST (code statique) — SonarQube

```groovy
$SONAR_SCANNER_HOME/bin/sonar-scanner \
    -Dsonar.projectKey=devsecops-tutore-project \
    -Dsonar.sources=app.js \
    -Dsonar.javascript.lcov.reportPaths=./coverage/lcov.info

waitForQualityGate(abortPipeline: true)
```

- **Ce qu'il fait** : analyse statique du code source (sans l'exécuter) pour
  détecter bugs, *code smells* et vulnérabilités (ex. injections, mauvaises
  pratiques cryptographiques, gestion d'erreurs). Le rapport de couverture
  de tests (lcov, généré à l'étape précédente) est injecté pour croiser
  couverture et zones à risque.
- **Gate réellement bloquant** : `waitForQualityGate(abortPipeline: true)`
  interrompt le pipeline si le *Quality Gate* SonarQube n'est pas respecté —
  c'est la seule étape du pipeline qui stoppe immédiatement l'exécution en
  cas d'échec (hors échec de tests unitaires).

### 4. Scan d'image conteneur — Trivy

```groovy
trivy image espoir10/devsecops-tutore:$GIT_COMMIT --severity LOW,MEDIUM,HIGH --exit-code 0 --format json -o trivy-image-LOW-MEDIUM-results.json
trivy image espoir10/devsecops-tutore:$GIT_COMMIT --severity CRITICAL      --exit-code 0 --format json -o trivy-image-CRITICAL-results.json
```

- **Ce qu'il fait** : scanne l'image Docker **construite** (donc après
  build) à la recherche de CVE dans les paquets du système (Alpine) et les
  librairies embarquées — une couche que le SCA (étape 2) ne voit pas.
- **Deux rapports séparés** par sévérité (LOW/MEDIUM/HIGH vs CRITICAL),
  convertis ensuite en HTML et JUnit (templates officiels Trivy) pour être
  publiés comme rapport de tests dans Jenkins.
- **Configuration actuelle** : `--exit-code 0` sur les deux scans → la
  détection de vulnérabilités, même critiques, ne bloque pas le build (choix
  à durcir en environnement de prod, par ex. `--exit-code 1` sur CRITICAL).

### 5. DAST (test dynamique) — OWASP ZAP

```groovy
docker run -v $(pwd):/zap/wrk/:rw ghcr.io/zaproxy/zaproxy zap-api-scan.py \
    -t http://3.87.188.210/api-docs/ \
    -f openapi \
    -r zap_report.html -j zap_json_report.json -x zap_xml_report.xml \
    -c zap_ignore.rules -I ".*"
```

- **Ce qu'il fait** : à la différence des étapes précédentes (statiques),
  ZAP attaque l'**application réellement déployée** (après l'étape "Deploy
  to AWS") en s'appuyant sur sa spécification OpenAPI (`/api-docs`,
  `oas.json`) pour connaître automatiquement toutes les routes à tester
  (`/planet`, `/os`, `/live`, `/ready`…). C'est le seul contrôle qui valide
  le comportement de sécurité de l'application **en conditions réelles**
  (en-têtes HTTP, erreurs serveur, fuite d'informations, etc.).
- **Règles d'exclusion** : `zap_ignore.rules` et `IgnoreAlerts.context`
  désactivent certaines alertes sur les URLs de démonstration — notamment
  les en-têtes de sécurité manquants (CSP, `X-Content-Type-Options`,
  anti-clickjacking, `X-Powered-By`, Permissions-Policy) et l'intégrité des
  ressources (SRI). Dans un contexte réel, la correction (ajout de ces
  en-têtes via un middleware comme `helmet`) serait préférable à
  l'exclusion — voir [Axes d'amélioration](#axes-damélioration-sécurité).

## Gates qualité/sécurité : bloquant vs informatif

| Étape                       | Comportement en cas d'échec                                    |
|------------------------------|------------------------------------------------------------------|
| Gitleaks                      | Informatif (`exit-code 0`) — rapport publié, build continue      |
| OWASP Dependency-Check        | Dégrade le build si ≥ 2 critiques, mais ne l'arrête pas (`stopBuild: false`) |
| Tests unitaires               | **Bloquant** — un test en échec arrête le pipeline               |
| Code Coverage                 | Non bloquant — passe le build en `UNSTABLE` (`catchError`)       |
| SonarQube Quality Gate        | **Bloquant** (`abortPipeline: true`)                              |
| Trivy (image)                 | Informatif (`exit-code 0` sur toutes les sévérités)               |
| OWASP ZAP (DAST)              | Informatif — rapport publié, pas de seuil d'échec configuré      |

Avoir un mélange de gates bloquants et informatifs est un choix assumé pour
ce pipeline de démonstration (obtenir d'abord de la visibilité sur toutes
les couches avant de durcir progressivement les seuils) — point à savoir
justifier/discuter en entretien.

## Reporting & visibilité

Chaque outil génère un rapport d'analyse (JSON, HTML ou XML selon le cas)
qui est automatiquement publié dans Jenkins. Ces rapports permettent
d'avoir une **visibilité centralisée** sur l'état de la sécurité de
l'application à chaque étape du pipeline, sans avoir à consulter chaque
outil séparément :

- `dependency-check-report.html` → **OWASP DEPENDENCY Report**
- `coverage/lcov-report/index.html` → **Code Coverage HTML Report**
- `zap_report.html` → **OWASP ZAP DAST REPORT**
- `gitleaks-report.html` → **Gitleaks Report**
- `trivy-image-LOW-MEDIUM-results.html` / `trivy-image-CRITICAL-results.html` → **Trivy image report**
- Résultats de tests unitaires et Dependency-Check également exposés au
  format **JUnit** (`junit` step), pour un suivi de tendance dans
  l'historique des builds.

Le schéma d'architecture fait également apparaître une étape finale
**"Rapports → email → Actor"** : une fois toutes les analyses exécutées,
une synthèse est envoyée par email à l'équipe (développeur / responsable
sécurité) plutôt que de les obliger à consulter Jenkins pour chaque build.
Dans ce dépôt, cette brique correspond au bloc `emailext` du `Jenkinsfile`
(section `post { failure { ... } }`), actuellement **commenté** — activé, il
notifierait automatiquement l'acteur en cas d'échec de pipeline (stage en
erreur, message, lien vers le build) plutôt que de le laisser aller chercher
les rapports manuellement dans Jenkins.

## Arborescence du dépôt

```
.
├── app.js                  # Serveur Express : routes API + fichiers statiques
├── app-controller.js       # JS front (appels fetch vers l'API)
├── app-test.js             # Tests unitaires Mocha/Chai de l'API
├── index.html              # Page unique de l'application
├── oas.json                # Spécification OpenAPI (exposée via /api-docs, consommée par ZAP)
├── package.json / package-lock.json
├── Dockerfile              # Image de l'application
├── .dockerignore
├── Jenkinsfile              # Pipeline CI/CD DevSecOps (voir ci-dessus)
├── IgnoreAlerts.context     # Contexte OWASP ZAP (exclusions DAST)
├── zap_ignore.rules         # Règles d'alertes ZAP ignorées (complément DAST)
├── architecture/
│   └── Image1.png           # Schéma d'architecture du pipeline DevSecOps
├── k8s/
│   ├── deployment.yml       # Deployment Kubernetes de l'app
│   ├── service.yml          # Service NodePort (port 3000 → nodePort 30080)
│   ├── configmap.yml        # Configuration non sensible (MONGO_URI)
│   └── secret.example.yaml  # Template du Secret mongo-secret (sans valeur réelle)
└── README.md
```

## API

Routes définies dans `app.js` (spec complète : `oas.json`, servie à
l'exécution sur `/api-docs` — c'est cette spec que consomme OWASP ZAP) :

| Méthode | Route       | Description                                                   |
|---------|-------------|----------------------------------------------------------------|
| GET     | `/`         | Sert `index.html`                                               |
| GET     | `/api-docs` | Retourne la spécification OpenAPI (`oas.json`)                  |
| POST    | `/planet`   | Body `{ "id": <0-8> }` → retourne les données de la planète     |
| GET     | `/os`       | Infos hôte (hostname du pod, `NODE_ENV`)                        |
| GET     | `/live`     | Liveness probe — `{ "status": "live" }`                         |
| GET     | `/ready`    | Readiness probe — `{ "status": "ready" }`                       |

## Installation & exécution locale

Prérequis : Node.js + npm, accès à une base MongoDB (Atlas ou locale).

```bash
npm install

export MONGO_URI="mongodb+srv://<cluster>/<db>"
export MONGO_USERNAME="<utilisateur>"
export MONGO_PASSWORD="<mot_de_passe>"

npm start
# → http://localhost:3000
```

## Tests & couverture de code

```bash
npm test          # Mocha + Chai (chai-http), rapport JUnit via mocha-junit-reporter
npm run coverage  # nyc : rapports lcov / cobertura / text / json-summary, seuil 90% de lignes
```

Les tests (`app-test.js`) couvrent les 8 planètes (Mercure → Neptune) ainsi
que les endpoints `/os`, `/live` et `/ready`. Ce socle de tests alimente
aussi le rapport de couverture consommé par SonarQube (étape 3).

## Conteneurisation (Docker)

```bash
docker build -t devsecops-tutore:local .
docker run -p 3000:3000 \
  -e MONGO_URI="..." -e MONGO_USERNAME="..." -e MONGO_PASSWORD="..." \
  devsecops-tutore:local
```

Image basée sur `node:18-alpine3.17` (image minimale pour réduire la
surface d'attaque), dépendances installées avant copie du code (cache de
build), port exposé `3000`. C'est cette image qui est ensuite scannée par
Trivy avant push et déploiement.

## Déploiement Kubernetes

Manifestes dans `k8s/` :

- `configmap.yml` : `MONGO_URI` (non sensible).
- `secret.example.yaml` : **template** du `Secret` `mongo-secret` attendu par
  `deployment.yml` (clés `MONGO_USERNAME` / `MONGO_PASSWORD`) — à titre
  indicatif uniquement, sans valeur réelle. Le fichier `k8s/secret.yaml`
  réel (avec les vraies valeurs) n'est **jamais versionné** (voir
  `.gitignore`) : voir [Secrets Kubernetes](#secrets-kubernetes) ci-dessous
  pour la façon correcte de le générer.
- `deployment.yml` : 1 réplique du conteneur `frontend`, variables injectées
  depuis le ConfigMap et le Secret.
- `service.yml` : `Service` de type `NodePort`, port `3000` → `nodePort
  30080`.

```bash
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secret.yaml   # généré localement, voir section suivante — jamais committé
kubectl apply -f k8s/deployment.yml
kubectl apply -f k8s/service.yml
```

### Secrets Kubernetes

Le base64 utilisé par un `Secret` Kubernetes est un **encodage, pas un
chiffrement** : toute personne ayant accès au fichier (ou à l'historique
Git s'il y était committé) peut retrouver les identifiants en clair en une
commande (`base64 -d`). Ce dépôt ne versionne donc **aucun secret réel** —
`k8s/secret.yaml` est ignoré par Git et seul un template
(`k8s/secret.example.yaml`, sans valeur) est committé.

Pour générer le vrai `Secret` sans jamais l'écrire en clair dans un fichier
versionné, deux approches :

1. **Création impérative (minimum recommandé)**, à partir de variables
   d'environnement ou des *credentials* déjà stockés côté Jenkins (ce dépôt
   définit déjà `mongo-db-username` / `mongo-db-password` comme
   *credentials* Jenkins pour le déploiement Docker — le même mécanisme
   peut alimenter le `Secret` Kubernetes) :

   ```bash
   kubectl create secret generic mongo-secret \
     --from-literal=MONGO_USERNAME="$MONGO_USERNAME" \
     --from-literal=MONGO_PASSWORD="$MONGO_PASSWORD" \
     --dry-run=client -o yaml | kubectl apply -f -
   ```

   Le secret n'existe alors que dans le cluster (et dans le store de
   *credentials* Jenkins, déjà chiffré), jamais dans un fichier Git.

2. **Gestionnaire de secrets dédié**, pour un usage GitOps où l'on veut
   pouvoir committer une référence versionnée sans exposer la valeur :
   - [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) :
     chiffre le `Secret` avec la clé publique du contrôleur du cluster ;
     seul ce contrôleur peut le déchiffrer, le `SealedSecret` chiffré peut
     alors être committé sans risque.
   - [External Secrets Operator](https://external-secrets.io/) + HashiCorp
     Vault / AWS Secrets Manager : le cluster va chercher le secret dans un
     coffre externe au moment du déploiement, aucune valeur ne transite par
     Git.

## Variables d'environnement

| Variable         | Utilisée par           | Description                                  |
|------------------|------------------------|-----------------------------------------------|
| `MONGO_URI`      | `app.js`, Jenkins, K8s | URI de connexion MongoDB (sans identifiants)   |
| `MONGO_USERNAME` | `app.js`, Jenkins, K8s | Utilisateur MongoDB                            |
| `MONGO_PASSWORD` | `app.js`, Jenkins, K8s | Mot de passe MongoDB                           |

En Jenkins, ces valeurs proviennent des *credentials* `mongo-db-cred`,
`mongo-db-username`, `mongo-db-password`. En Kubernetes, `MONGO_URI` vient du
`ConfigMap` et les identifiants du `Secret`.

## Axes d'amélioration sécurité

Pistes identifiées en analysant le pipeline. Deux ont été corrigées dans ce
dépôt (voir ci-dessous) ; les autres sont volontairement laissées en l'état
dans ce projet pédagogique mais à mentionner comme preuve de recul critique
sur sa propre configuration :

- ~~Secrets Kubernetes en clair (base64)~~ — **corrigé** : `k8s/secret.yaml`
  n'est plus versionné (ignoré par Git), seul un template sans valeur
  (`k8s/secret.example.yaml`) est committé ; voir
  [Secrets Kubernetes](#secrets-kubernetes) pour la génération correcte du
  secret réel (création impérative via `kubectl create secret`, ou Sealed
  Secrets / External Secrets Operator pour un usage GitOps).
- ~~Tag d'image figé au déploiement~~ — **corrigé** : l'étape "Deploy to AWS"
  redéploie désormais `espoir10/devsecops-tutore:$GIT_COMMIT`, l'image
  précisément construite, scannée (Trivy) et poussée par ce même build —
  plus de décalage entre l'image validée par le pipeline et celle réellement
  déployée.
- **Gates trop permissifs pour un usage prod** — Gitleaks et Trivy tournent
  avec `exit-code 0` (jamais bloquants) ; en prod, un secret détecté ou une
  CVE **CRITICAL** dans l'image devrait a minima faire échouer le build.
- **En-têtes de sécurité HTTP absents et ignorés plutôt que corrigés** — les
  règles ZAP (`zap_ignore.rules`) masquent des alertes légitimes (CSP,
  `X-Content-Type-Options`, anti-clickjacking, `X-Powered-By`) au lieu de les
  corriger ; un simple middleware `helmet` sur `app.js` réglerait la
  majorité de ces points.
- **Déploiement par SSH direct avec arrêt/suppression manuelle du
  conteneur** — pas de stratégie de rollback ni de déploiement
  progressif (blue/green, rolling update) ; une migration vers l'orchestration
  Kubernetes déjà présente dans `k8s/` (au lieu du `docker run` SSH sur EC2)
  permettrait des déploiements plus sûrs.
- **Pas de scan d'Infrastructure as Code** — les manifestes Kubernetes et le
  `Dockerfile` ne sont pas eux-mêmes analysés (ex. Checkov, Trivy config,
  Kubesec) alors que le code applicatif, les dépendances et l'image le sont.

---

*Projet pédagogique DevSecOps — dérivé du projet "Solar System" de
Siddharth Barahalikar.*
