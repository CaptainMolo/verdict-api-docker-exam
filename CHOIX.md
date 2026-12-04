# Mes choix d'architecture sont les suivants: 

## Le fichier .env (et le fichier d'exemple associé)
Pour définir les variables d'environnement attendues, j'ai simplement récupéré chaque variable définie dans config.py
J'ai laissé les valeurs par défaut, sauf pour VERDICT_NEIGHBORS qui j'ai descendu à 5.

## Le fichier Dockerignore
Je suis reparti du fichier proposé dans le cours. J'ai enlevé le dossier data. J'ai ajouté le fichier verdict_api_key.txt qui doit fournir une clef API. ce fichier a été créé à la racine du projet.

## Le fichier compose.yaml
Je suis parti du template fourni dans le cours.
J'ai ajouté un service tests qui cible l'image test du Dockerfile. Ce service se lance uniquement avec le profil "test".

## Le fichier Dockerfile
Je suis parti du template fourni dans le cours.

Ce Dockerfile est en multi-stage.
Une image de test a été créée dans l'étage 3 à partir de celle de l'étape "build" afin d'ajouter les libs nécessaires au test (pytest).
Le copie du data a été ajoutée. 

De nombreuses itérations ont été nécessaires pour passer la gate "trivy" (58 CVEs initialement)
Ainsi :
- curl a été enlevé afin de réduire la surface d'attaque.
- Les mises à jour Debian sont appliquées dans l'image finale avec `apt-get upgrade`.
- Le rapport actuel contient principalement des CVE Debian sans version fixe publiée. Trivy est configuré avec `ignore-unfixed` afin que la CI bloque seulement les vulnérabilités qui disposent d'un correctif disponible.

Afin de corriger les problèmes de permissions GHCR, les commandes suivantes ont été ajoutées :
```
ARG GITHUB_REPOSITORY
LABEL org.opencontainers.image.source="https://github.com/${GITHUB_REPOSITORY}"
```
## Le fichier build.yaml
Je suis parti du template fourni dans le cours.
- Environnement : 
J'ai précisé l'environnement concerné car j'ai été amené à créer le secret Github "verdict_api_key" dans l'environnement "prod".

- Build image de production : j'ai ciblé l'image "final" pour la production avec la transmission du GITHUB_REPOSITORY afin de corriger un problème de permission.

- Trivy : j'ai dû ajouter ignore-unfixed: "true" afin d'ignorer les CVE sans correctif connu.
- Publication GHCR : l'image reçoit le label OCI `org.opencontainers.image.source` afin d'être reliée au dépôt GitHub.