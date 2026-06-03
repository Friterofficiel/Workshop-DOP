---
code: SDC-COMU-DOP
title: Atelier — You build it, you run it
version: 1.1.0-etudiant
template: classic
authors:
  - Sélim RINAZ
updated: 2026-06-03
tags: [sdc-comu, orientation, DOP, CI-CD, Kubernetes, observabilité, SRE, etna3]
---

# [header] SDC-COMU / Atelier DOP / You build it, you run it

# [module] Modalites

| Type | Description |
| - | - |
| Depot | $$RENDU$$ |
| Fichiers requis | `.github/workflows/ci.yml` (ou `.gitlab-ci.yml`), `k8s/`, `README.md` |
| Correction | Restitution orale |
| Duree | 3h30 |
| Effectif | Groupe de 25 |
| Referent | Ziad Bengherabi |

# [goals] Objectifs

- Construire un pipeline CI/CD fonctionnel sur une application existante en partant de zéro.
- Dockeriser un service et le déployer sur un cluster K3s.
- Ajouter une couche d'observabilité minimale et comprendre ce qu'elle révèle.
- Identifier les responsabilités réelles d'un DevOps Engineer, d'un SRE et d'un Platform Engineer.

# [context] Contexte

"You build it, you run it." Cette phrase, attribuée à Werner Vogels (CTO Amazon), résume ce que le mouvement DevOps a changé dans l'industrie. Avant, les développeurs livraient un binaire et l'équipe ops se débrouillait. Aujourd'hui, l'équipe qui construit le service est responsable de sa disponibilité en production.

Ce changement de paradigme a créé des métiers nouveaux — et profondément transformé ceux qui existaient. Le DevOps Engineer, le SRE (Site Reliability Engineer), le Platform Engineer : ce ne sont pas des ops qui ont appris à coder, ni des devs qui ont appris Linux. Ce sont des profils hybrides avec une question obsessionnelle en commun : est-ce que ce système va tenir sous charge, et est-ce qu'on le saura avant que les utilisateurs s'en plaignent ?

Aujourd'hui, tu prends un service existant — un `order-service` Python/FastAPI fourni par l'intervenant — et tu construis l'infrastructure qui le fait tourner de manière fiable et observable.

# [project] Consignes

## Avant de commencer

**Prérequis poste (à faire avant de démarrer) :**

1. Docker installé : `docker --version`
2. kubectl installé : `kubectl version --client`
3. Placer le kubeconfig fourni par l'intervenant :
   ```bash
   mkdir -p ~/.kube
   cp kubeconfig-workshop.yaml ~/.kube/config
   kubectl get nodes   # doit afficher workshopdop Ready
   ```
4. Configurer la résolution DNS locale (remplacer `XX` par ton numéro) :
   ```bash
   echo "172.16.249.161 order-service.etudiant-XX.workshop.local" | sudo tee -a /etc/hosts
   ```
5. Vérifier l'accès au cluster :
   ```bash
   kubectl config set-context --current --namespace=etudiant-XX
   kubectl get all   # doit retourner "No resources found"
   ```

**Récupérer le service :**

L'intervenant fournit le dépôt contenant `order-service/`. Clone-le et explore la structure :

```
order-service/
├── app/
│   ├── main.py        ← application FastAPI, endpoints + middleware
│   ├── database.py    ← accès SQLite
│   ├── metrics.py     ← métriques Prometheus
│   └── chaos.py       ← injection de pannes
├── tests/
├── Dockerfile
└── requirements.txt
```

Endpoints disponibles :
- `GET /health` → état du service
- `GET /orders` → liste des commandes
- `POST /orders` → créer une commande (`{"item": "pizza", "quantity": 2}`)
- `GET /metrics` → métriques Prometheus
- `POST /chaos` → injecter une panne (`{"mode": "slow_response"}`)

---

## Phase 1 — Dockerisation et pipeline CI (60 min)

### Étape 1 — Comprendre le Dockerfile

Ouvre `order-service/Dockerfile`. Il utilise un **build multi-stage** :

- **Stage `builder`** : installe les dépendances Python
- **Stage `runner`** : image finale qui ne contient que ce qui est nécessaire à l'exécution

> Pourquoi multi-stage ? Pour réduire la taille de l'image. Un Dockerfile naïf avec une seule image donne ~900MB. Le multi-stage donne ~150MB.

**Tester le Dockerfile localement :**

```bash
cd order-service

# Builder l'image
docker build -t order-service:latest .

# Vérifier la taille
docker images order-service

# Lancer le container
docker run -d -p 8000:8000 --name os order-service:latest

# Tester
curl localhost:8000/health
# {"status":"ok"}

curl -X POST localhost:8000/orders \
  -H "Content-Type: application/json" \
  -d '{"item":"pizza","quantity":2}'

# Nettoyer
docker stop os && docker rm os
```

**Livrable :** l'image se build sans erreur, `curl localhost:8000/health` retourne `{"status":"ok"}`.

---

### Étape 2 — Créer le pipeline CI

Crée le fichier `.github/workflows/ci.yml` à la racine du dépôt. Le pipeline doit exécuter **dans cet ordre** :

1. **Lancer les tests** (`pytest tests/ -v`)
2. **Builder l'image Docker** (seulement si les tests passent)
3. **Pousser l'image** vers Docker Hub (seulement si le build réussit)

Structure de base pour démarrer :

```yaml
name: CI

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install and test
        run: |
          cd order-service
          pip install -r requirements.txt
          pytest tests/ -v

  build-and-push:
    needs: test   # attend que les tests passent
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: ./order-service
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/order-service:latest
```

**Configurer les secrets dans GitHub :**

Dépôt → Settings → Secrets and variables → Actions → New repository secret :
- `DOCKER_USERNAME` : ton identifiant Docker Hub
- `DOCKER_PASSWORD` : un **token** Docker Hub (pas le mot de passe — hub.docker.com → Account Settings → Security → New Access Token)

**Pousser et vérifier :**

```bash
git add .github/workflows/ci.yml
git commit -m "ci: add GitHub Actions pipeline"
git push origin main
```

Onglet **Actions** du dépôt → le workflow doit afficher un cercle vert.

**Livrable :** pipeline vert sur `main`, image visible sur Docker Hub.

---

## Phase 2 — Déploiement sur K3s (60 min)

### Connexion au cluster

L'intervenant te distribue un fichier `kubeconfig-workshop.yaml`. Configure kubectl pour l'utiliser :

```bash
mkdir -p ~/.kube
cp kubeconfig-workshop.yaml ~/.kube/config

# Vérifier la connexion
kubectl get nodes

# Se positionner dans ton namespace (remplacer XX par ton numéro)
kubectl config set-context --current --namespace=etudiant-XX

# Vérifier — doit retourner "No resources found"
kubectl get all
```

> **Namespace** : ton espace isolé dans le cluster. Tes ressources ne sont pas visibles par les autres étudiants.

---

### Étape 1 — Générer les squelettes

Plutôt que d'écrire le YAML à la main, génère un squelette valide avec `kubectl` :

```bash
mkdir k8s

kubectl create deployment order-service \
  --image=<ton-dockerhub-username>/order-service:latest \
  --port=8000 \
  --dry-run=client -o yaml > k8s/deployment.yaml

kubectl create service clusterip order-service \
  --tcp=8000:8000 \
  --dry-run=client -o yaml > k8s/service.yaml
```

> `--dry-run=client -o yaml` : génère le YAML sans rien créer dans le cluster.

---

### Étape 2 — Enrichir `k8s/deployment.yaml`

Le squelette est valide mais incomplet. Tu dois ajouter dans `spec.template.spec.containers[0]` :

**a) Un nom sur le port container** (utilisé par le PodMonitor en phase 3) :

```yaml
ports:
  - name: http
    containerPort: 8000
```

**b) La variable d'environnement pour SQLite** :

```yaml
env:
  - name: DB_PATH
    value: /data/orders.db
```

**c) La `readinessProbe`** :

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10
```

> Sans `readinessProbe`, Kubernetes envoie du trafic au pod dès qu'il démarre — avant même que l'application soit prête à répondre. La probe évite les erreurs 502 au démarrage.

**d) La `livenessProbe`** :

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 15
  periodSeconds: 20
```

> La `livenessProbe` redémarre automatiquement un pod qui ne répond plus (deadlock, état corrompu).

**e) Les limites de ressources** :

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "100m"
  limits:
    memory: "128Mi"
    cpu: "250m"
```

> `requests` : ce que K8s réserve pour ton pod. `limits` : le maximum consommable (le pod est tué s'il dépasse). Sur un cluster partagé, c'est obligatoire.

---

### Étape 3 — Vérifier `k8s/service.yaml`

Le squelette généré est suffisant. Vérifie que le `selector` correspond bien aux labels de ton deployment :

```yaml
spec:
  selector:
    app: order-service   # doit correspondre aux labels du pod dans deployment.yaml
  ports:
    - port: 8000
      targetPort: 8000
```

> Le Service est l'adresse réseau stable devant tes pods. Quand un pod redémarre et change d'IP, le Service continue de router correctement vers lui.

---

### Étape 4 — Déployer et vérifier

```bash
# Valider sans déployer
kubectl apply --dry-run=client -f k8s/

# Déployer
kubectl apply -f k8s/

# Suivre le démarrage
kubectl get pods -w
# Attendre que READY soit 1/1 et STATUS soit Running

# Tester
kubectl port-forward svc/order-service 8000:8000 &
curl localhost:8000/health
# {"status":"ok"}
```

**Livrable :** `kubectl get pods` montre le service en état `Running`.

---

### Étape 5 — Ingress (optionnel)

Pour exposer le service via une URL sans `port-forward` :

```yaml
# k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: order-service
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - host: order-service-etudiant-XX.workshop.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 8000
```

---

## Phase 3 — Observabilité : voir ce qui se passe (45 min)

> Un système qui tourne sans observabilité, c'est un système dont tu ne sais pas s'il est en train de mourir lentement.

### Étape 1 — Vérifier les métriques

Le service expose déjà un endpoint `/metrics` au format Prometheus :

```bash
# Le port-forward de la phase 2 est toujours actif
# Si tu as fermé le terminal : kubectl port-forward svc/order-service 8000:8000 &
curl localhost:8000/metrics | grep http_
```

Tu dois voir deux métriques :
- `http_requests_total` — nombre de requêtes reçues (par endpoint, méthode, statut HTTP)
- `http_request_duration_seconds` — latence des requêtes (en buckets pour calculer P50/P99)

---

### Étape 2 — Déclarer un PodMonitor pour que Prometheus scrape ton service

kube-prometheus-stack utilise les CRDs `PodMonitor` pour la découverte des cibles. Crée `k8s/pod-monitor.yaml` :

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: order-service
  namespace: monitoring
  labels:
    release: prometheus
spec:
  namespaceSelector:
    any: true
  selector:
    matchLabels:
      app: order-service
  podMetricsEndpoints:
    - port: http
      path: /metrics
```

```bash
kubectl apply -f k8s/pod-monitor.yaml

# Accéder à l'UI Prometheus
kubectl port-forward svc/prometheus-kube-prometheus-prometheus -n monitoring 9090:9090 &
```

Ouvrir `http://localhost:9090/targets` — ton service doit apparaître avec **State = UP**.

---

### Étape 3 — Créer un dashboard Grafana

```bash
# Récupérer le mot de passe Grafana
kubectl get secret prometheus-grafana -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 -d && echo

# Accéder à Grafana
kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80 &
# → http://localhost:3000  (login: admin)
```

Dans Grafana : **Dashboards** → **New** → **New Dashboard** → **Add visualization** → datasource **Prometheus**.

Créer 4 panels avec ces requêtes PromQL :

**Taux de requêtes par seconde :**
```promql
rate(http_requests_total[1m])
```

**Taux d'erreur (requêtes 5xx) :**
```promql
rate(http_requests_total{http_status=~"5.."}[1m])
/ rate(http_requests_total[1m])
```

**Latence P99 :**
```promql
histogram_quantile(0.99,
  rate(http_request_duration_seconds_bucket[1m])
)
```

**Latence moyenne :**
```promql
rate(http_request_duration_seconds_sum[1m])
/ rate(http_request_duration_seconds_count[1m])
```

Générer du trafic pour alimenter les graphes :

```bash
for i in $(seq 1 100); do
  curl -s localhost:8000/orders > /dev/null
  curl -s -X POST localhost:8000/orders \
    -H "Content-Type: application/json" \
    -d '{"item":"pizza","quantity":2}' > /dev/null
done
```

**Livrable :** les 4 panels affichent des données dans Grafana.

---

### Étape 4 — Identifier une panne

L'intervenant active une panne sur le service. Regarde tes 4 panels et identifie :
- Quelle métrique change ?
- Est-ce la latence, le taux d'erreur, ou les deux ?
- Quel endpoint est affecté ?

---

### Étape 5 — Écrire une règle d'alerte

Crée `k8s/alert-rule.yaml` :

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: order-service-alerts
  labels:
    release: prometheus   # requis pour que l'opérateur Prometheus prenne en compte la règle
spec:
  groups:
    - name: order-service
      rules:
        - alert: HighErrorRate
          expr: |
            rate(http_requests_total{http_status=~"5.."}[1m])
            / rate(http_requests_total[1m]) > 0.05
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "Taux d'erreur > 5% sur order-service"
            description: "Taux actuel : {{ $value | humanizePercentage }} depuis 1 minute."
```

```bash
# La règle doit être dans le namespace monitoring pour être prise en compte
kubectl apply -f k8s/alert-rule.yaml -n monitoring
```

Vérifie dans Prometheus (`http://localhost:9090/alerts`) que la règle `HighErrorRate` apparaît.

> `for: 1m` : l'alerte ne se déclenche qu'après 1 minute continue au-dessus du seuil — pour éviter les faux positifs.

**Livrable :** les métriques apparaissent dans Grafana, la règle d'alerte est visible dans Prometheus.

---

## Phase 4 — Restitution et discussion métier (45 min)

Chaque étudiant présente en 3 minutes :
1. Ce qu'il a mis en place (pipeline, déploiement, observabilité)
2. Un incident fictif qu'il aurait détecté grâce à ses métriques
3. Une chose qu'il changerait pour tenir 99,9% de disponibilité

L'intervenant anime ensuite une discussion sur les métiers du domaine :

- **DevOps Engineer** : construit et maintient les pipelines CI/CD et les environnements.
- **SRE (Site Reliability Engineer)** : définit et tient les SLO, gère les incidents, automatise.
- **Platform Engineer** : construit l'infrastructure interne sur laquelle les équipes produit déploient.
- **Cloud Architect** : conçoit les architectures cloud à grande échelle, pilote les choix de plateforme.

# [deliverables] Livrables

| Fichier | Contenu attendu |
|---------|----------------|
| `.github/workflows/ci.yml` | Pipeline : test → build → push, avec `needs` entre les jobs |
| `k8s/deployment.yaml` | `readinessProbe` + `livenessProbe` + `resources` + annotations Prometheus |
| `k8s/service.yaml` | `ClusterIP` port 8000, `selector` correct |
| `k8s/ingress.yaml` | (optionnel) exposition externe |
| `k8s/alert-rule.yaml` | Règle `HighErrorRate > 5%` avec label `release: prometheus` |
| `README.md` | Comment déclencher le pipeline, déployer sur K3s, accéder à Grafana |

# [tips] Conseils

- Commence le pipeline CI avec le build de l'image avant d'y ajouter les tests. Un pipeline qui échoue à cause d'un test raté est plus difficile à déboguer qu'un pipeline qui échoue à cause d'une config Actions manquante.
- Valide toujours ton YAML avant d'appliquer : `kubectl apply --dry-run=client -f k8s/`
- Les `readinessProbe` et `livenessProbe` semblent optionnelles — elles ne le sont pas en production. Mets-les dès le départ.
- Si un pod ne démarre pas : `kubectl describe pod <nom>` puis lire la section **Events** en bas.

## Ressources

- GitHub Actions documentation : https://docs.github.com/en/actions
- K3s (Kubernetes léger) : https://k3s.io/
- Kubernetes Deployments : https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Prometheus client Python : https://github.com/prometheus/client_python
- The Site Reliability Workbook (Google) : https://sre.google/workbook/table-of-contents/
- "You build it, you run it" — Werner Vogels (2006) : https://www.allthingsdistributed.com/2006/11/working_backwards.html
