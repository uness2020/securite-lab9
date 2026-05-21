# Sécurité des applications mobiles - Lab 9

## Contexte & Périmètre

Ce laboratoire s'inscrit dans un cadre d'audit de sécurité défensif et autorisé. Vous êtes un consultant en sécurité mandaté pour évaluer la surface d'attaque d'une application Android. Votre mission est d'identifier les vulnérabilités potentielles sans les exploiter de manière offensive.

### Règles légales

- Toutes les analyses sont effectuées sur un émulateur contrôlé
- L'application testée est spécifiquement conçue pour ce laboratoire
- Aucune donnée réelle n'est manipulée
- Les techniques utilisées sont strictement défensives (analyse, non-exploitation)

### Scope

- Émulateur Android et application de test uniquement
- Analyse des composants Android exposés
- Identification des vulnérabilités de configuration
- Documentation des risques potentiels

## Prérequis

- Ordinateur avec Windows, macOS ou Linux
- Android Studio (version 4.0+) installé
- Émulateur Android configuré (API 28-30 recommandé)
- ADB (Android Debug Bridge) fonctionnel
- Drozer installé sur votre machine hôte
- Agent Drozer (.apk) disponible pour installation
- Application de test vulnérable (fournie : VulnerableApp.apk)

## Vérification de l'environnement

### Vérifier l'installation d'ADB

```bash
adb version
```

Résultat attendu : `Android Debug Bridge version 1.0.xx`

### Vérifier que l'émulateur est détecté

```bash
adb devices
```

Résultat attendu : Liste des appareils avec un émulateur marqué "device"

### Vérifier l'installation de Drozer

```bash
drozer
```

Résultat attendu : Affichage de l'aide Drozer

## Objectifs pédagogiques

1. Maîtriser l'utilisation de Drozer pour l'analyse de sécurité d'applications Android
2. Identifier les composants Android exposés et leurs vulnérabilités potentielles
3. Évaluer les risques de sécurité liés aux composants mal configurés
4. Documenter méthodiquement les résultats d'un audit de sécurité
5. Proposer des remédiations adaptées conformes aux standards OWASP MASVS

## Screenshots

| Fichier | Description |
|---------|-------------|
| Screenshot 2026-05-21 154320.png | Screenshot 1 |
| Screenshot 2026-05-21 154326.png | Screenshot 2 |
| Screenshot 2026-05-21 154337.png | Screenshot 3 |
| Screenshot 2026-05-21 154344.png | Screenshot 4 |
| Screenshot 2026-05-21 154352.png | Screenshot 5 |
