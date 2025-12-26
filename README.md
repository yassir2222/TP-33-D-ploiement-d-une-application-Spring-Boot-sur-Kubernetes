# Demo Spring Boot sur Kubernetes

Ce projet démontre comment déployer une application Spring Boot sur Kubernetes avec Minikube.

## 📋 Prérequis

- Java 17
- Maven (ou utiliser le wrapper Maven inclus)
- Docker
- Minikube
- kubectl

## 🏗️ Structure du Projet

```
demo-k8s/
├── src/
│   └── main/
│       ├── java/com/example/demok8s/
│       │   ├── DemoK8sApplication.java
│       │   └── api/HelloController.java
│       └── resources/
│           └── application.properties
├── k8s/
│   ├── configmap.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── Dockerfile
└── pom.xml
```

## 🚀 Démarrage Rapide

### 1. Construction du JAR

```bash
./mvnw clean package -DskipTests
```

Le JAR sera généré dans `target/demo-k8s-0.0.1-SNAPSHOT.jar`.

### 2. Construction de l'image Docker

```bash
docker build -t demo-k8s:1.0.0 .
```

### 3. Démarrage de Minikube

```bash
minikube start --driver=docker
```

### 4. Chargement de l'image dans Minikube

```bash
minikube image load demo-k8s:1.0.0
```

### 5. Création du namespace

```bash
kubectl create namespace lab-k8s
```

### 6. Déploiement sur Kubernetes

Appliquer les manifests dans l'ordre :

```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

### 7. Vérification du déploiement

```bash
# Vérifier les pods
kubectl get pods -n lab-k8s

# Vérifier les services
kubectl get svc -n lab-k8s

# Voir les logs d'un pod
kubectl logs -f <pod-name> -n lab-k8s
```

## 🧪 Test de l'Application

### Option 1 : Depuis l'intérieur d'un pod

```bash
kubectl exec -n lab-k8s <pod-name> -- wget -O- -q http://localhost:8080/api/hello
```

### Option 2 : Via port-forward

```bash
kubectl port-forward -n lab-k8s svc/demo-k8s-service 9090:8080
```

Puis accéder à : `http://localhost:9090/api/hello`

### Option 3 : Via minikube service

```bash
minikube service demo-k8s-service -n lab-k8s --url
```

### Réponse attendue

```json
{
  "message": "Hello from ConfigMap in Kubernetes",
  "status": "OK"
}
```
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
## 📝 Configuration

### ConfigMap

Le message de l'application est configuré via ConfigMap dans [k8s/configmap.yaml](demo-k8s/k8s/configmap.yaml) :

```yaml
data:
  app.message: "Hello from ConfigMap in Kubernetes"
```

### Deployment

- **Replicas** : 2
- **Image** : demo-k8s:1.0.0
- **Port** : 8080
- **Readiness Probe** : `/api/hello` (délai initial: 30s)
- **Liveness Probe** : `/actuator/health` (délai initial: 60s)

### Service

- **Type** : NodePort
- **Port interne** : 8080
- **NodePort** : 30080

## 🔧 Commandes Utiles

### Kubectl

```bash
# Lister tous les pods dans le namespace
kubectl get pods -n lab-k8s -o wide

# Décrire un pod
kubectl describe pod <pod-name> -n lab-k8s

# Voir les événements
kubectl get events -n lab-k8s --sort-by='.lastTimestamp'

# Redémarrer le deployment
kubectl rollout restart deployment/demo-k8s-deployment -n lab-k8s

# Scaler le deployment
kubectl scale deployment/demo-k8s-deployment -n lab-k8s --replicas=3
```

### Minikube

```bash
# Obtenir l'IP de Minikube
minikube ip

# Accéder au dashboard
minikube dashboard

# Voir les images dans Minikube
minikube image ls

# Arrêter Minikube
minikube stop

# Supprimer le cluster
minikube delete
```

## 🧹 Nettoyage

Pour supprimer toutes les ressources :

```bash
kubectl delete -f k8s/service.yaml
kubectl delete -f k8s/deployment.yaml
kubectl delete -f k8s/configmap.yaml
kubectl delete namespace lab-k8s
```

Pour arrêter Minikube :

```bash
minikube stop
```

## 📚 Endpoints Disponibles

| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/hello` | GET | Retourne un message de salutation |
| `/actuator/health` | GET | Health check de l'application |

## 🐛 Dépannage

### Les pods ne démarrent pas (CrashLoopBackOff)

```bash
# Vérifier les logs
kubectl logs <pod-name> -n lab-k8s

# Vérifier les événements
kubectl describe pod <pod-name> -n lab-k8s
```

### L'image n'est pas trouvée

Assurez-vous d'avoir chargé l'image dans Minikube :

```bash
minikube image load demo-k8s:1.0.0
minikube image ls | grep demo-k8s
```

### Les probes échouent

Si l'application prend du temps à démarrer, augmentez les `initialDelaySeconds` dans [k8s/deployment.yaml](demo-k8s/k8s/deployment.yaml).

## 📖 Ressources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)

## 👤 Auteur

Lab Kubernetes - Projet de démonstration

## 📄 Licence

Ce projet est à des fins éducatives.
