# Pipeline CI/CD d'une API Spring Boot, jusqu'à Kubernetes

Projet de mise en pratique DevOps : une petite API (une calculatrice en Spring Boot) sert de support pour construire une chaîne d'intégration et de déploiement continus complète, testée automatiquement à chaque étape.

## Ce que fait le pipeline

Le `Jenkinsfile` enchaîne cinq étapes :

1. **Package** : compilation et tests unitaires avec Gradle (`./gradlew build`).
2. **Docker build** : création de l'image de l'application (`dockerfile`).
3. **Docker push** : envoi de l'image vers un registre Docker privé.
4. **Déploiement sur staging** : lancement d'un conteneur de l'application.
5. **Test d'acceptation** : vérification du service déployé, via un script (`acceptance_test.sh`) et des scénarios Cucumber (`StepDefinitions.java`, `AcceptanceTest.java`).

Le conteneur de staging est arrêté à la fin, quel que soit le résultat.

## Déploiement Kubernetes

- `deployment.yaml` : déploiement de l'application en 3 réplicas.
- `service.yaml` : exposition du service dans le cluster.

## Technologies

Java · Spring Boot · Gradle · JUnit · Cucumber · Jenkins · Docker · Kubernetes

## Ce que ce projet montre

- Automatiser toute la chaîne, du code au déploiement.
- Tester ce qui est réellement déployé, pas seulement le code.
- Préparer une mise en production fiable, avec plusieurs réplicas.

---
Auteur : [Brandon NGAHI](https://www.linkedin.com/in/brandon-ngahi), chef de projet IA.
