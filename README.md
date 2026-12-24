# Gestion : chaîne CI/CD avec Jenkins et Docker

Ce projet automatise la mise en ligne d'une application web Java (JSP). À chaque `git push` sur `master`, Jenkins compile le projet, crée une image Docker, la publie sur Docker Hub, puis déploie et vérifie l'application.

L'application est volontairement simple : l'objectif du projet est la **chaîne CI/CD**.

## Fonctionnement

```mermaid
flowchart LR
    A[git push] --> B[Jenkins]
    B --> C[Build Maven]
    C --> D[Image Docker]
    D --> E[Docker Hub]
    E --> F[Déploiement]
    F --> G[Vérification]
```

| Étape | Rôle |
|---|---|
| Recuperer le projet | Clone la branche `master` depuis GitHub |
| Build Maven | Génère `target/Gestion.war` |
| Creer l image | Génère le `Dockerfile` et construit l'image |
| Push Docker Hub | Publie les tags `latest` et numéro de build |
| Deployer | Remplace l'ancien conteneur par le nouveau |
| Verifier l application | Attend que l'application réponde, sinon le build échoue |
| Nettoyer | Supprime les anciennes images du serveur |

## Technologies

- **Application** : JSP, Maven, Java 8, Tomcat 9
- **CI/CD** : Jenkins (pipeline déclaratif), Git, GitHub
- **Conteneurs** : Docker, Docker Hub
- **Serveur** : machine virtuelle Linux

## Lancer l'application

Aucune compilation manuelle n'est nécessaire : Jenkins récupère le code, le compile et publie l'image. Il suffit de lancer cette image avec Docker :

```bash
docker run -d --name gestion -p 8089:8080 milouchihadil/gestion:latest
```

Puis ouvrir <http://localhost:8089/Gestion/>.

## Choix techniques

- **Déclenchement par `pollSCM`** : Jenkins vérifie GitHub toutes les 2 minutes. Le serveur est sur un réseau local, donc GitHub ne peut pas l'appeler avec un webhook.
- **Versions traçables** : chaque image porte le numéro du build Jenkins.
- **Secrets protégés** : le token Docker Hub est stocké dans Jenkins Credentials, jamais dans le code.
- **Contexte Docker réduit** : seul le fichier `.war` est envoyé à Docker.
- **Contrôle après déploiement** : le build échoue si l'application ne répond pas.

## Liens

- Image Docker : [milouchihadil/gestion](https://hub.docker.com/r/milouchihadil/gestion)
