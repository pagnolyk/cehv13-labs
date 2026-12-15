# CEH v13 – Module 16: Wireless Security

## Lab 02 – Wireless Network Security Assessment

### 1. Présentation

Ce laboratoire s'inscrit dans le cadre de la formation Certified Ethical Hacker (CEH v13), Module 16 – Wireless Security.

Il porte sur l'identification des réseaux sans fil, l'analyse des points d'accès Wi-Fi et l'étude de certains mécanismes de sécurité associés aux protocoles WPS et WPA/WPA2.

Les différentes manipulations ont été réalisées dans un environnement de laboratoire autorisé à l'aide de Parrot Security.

### 2. Objectifs

- Configurer un environnement Linux dédié à l'audit Wi-Fi.
- Activer le mode Monitor sur un adaptateur sans fil compatible.
- Identifier les réseaux Wi-Fi environnants.
- Détecter les points d'accès compatibles avec WPS.
- Étudier les mécanismes de capture des communications sans fil.
- Comprendre le fonctionnement du WPA Handshake.
- Étudier les techniques de vérification d'une clé WPA/WPA2 à partir d'un dictionnaire.

### 3. Environnement technique

| Composant | Description |
|---|---|
| Virtualisation | VMware Workstation |
| Système d'exploitation | Parrot Security |
| Adaptateur réseau | Wi-Fi USB compatible Monitor Mode |
| Audit Wi-Fi | Aircrack-ng |
| Analyse réseau | Wireshark |

### 4. Outils utilisés

- Airmon-ng
- Airodump-ng
- Aireplay-ng
- Aircrack-ng
- Wash
- Wireshark

### 5. Travaux réalisés

**Étape 1 – Préparation de l'environnement**

Installation et configuration de VMware Workstation, création de la machine virtuelle et installation de Parrot Security.

**Étape 2 – Configuration de l'interface Wi-Fi**

Connexion de l'adaptateur Wi-Fi USB et préparation de l'interface pour les opérations d'analyse sans fil.

**Étape 3 – Identification des réseaux Wi-Fi**

Utilisation de Wash et Airodump-ng pour identifier les points d'accès et examiner leurs caractéristiques.

**Étape 4 – Capture et analyse du trafic**

Étude des communications sans fil et des mécanismes d'authentification WPA/WPA2 dans l'environnement de laboratoire.

**Étape 5 – Analyse du WPA Handshake**

Observation d'un WPA Handshake et étude du fonctionnement de la vérification d'une clé à partir d'un dictionnaire.

### 6. Documentation

Le rapport détaillé du laboratoire est disponible ici :

[Consulter le rapport PDF](Rapport/Rapport_Lab2_Wireless_Security.pdf)

Les captures d'écran des différentes manipulations sont disponibles dans le dossier `Captures/`.

### 7. Compétences développées

- Linux et administration système.
- Configuration des interfaces réseau sans fil.
- Analyse des réseaux Wi-Fi.
- Utilisation des outils d'audit Wireless.
- Compréhension des mécanismes WPS et WPA/WPA2.
- Analyse et documentation technique.

### 8. Avertissement

Toutes les manipulations présentées dans ce laboratoire sont destinées à des fins pédagogiques et doivent être réalisées exclusivement sur des équipements et réseaux pour lesquels une autorisation explicite a été obtenue.

---
**Formation :** Certified Ethical Hacker (CEH v13)  
**Module :** 16 – Wireless Security  
**Laboratoire :** Lab 02
