# 💾 AVHIRAL SD Card Cloner

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%20Windows%2011-blue)
![Language](https://img.shields.io/badge/Language-C%2B%2B-orange)
![GUI](https://img.shields.io/badge/GUI-Win32-success)
![Status](https://img.shields.io/badge/Status-Stable-brightgreen)
![License](https://img.shields.io/badge/License-AVHIRAL-lightgrey)

---

## 📌 Présentation

**AVHIRAL SD Card Cloner** est un utilitaire Windows permettant de sauvegarder et restaurer facilement des cartes microSD utilisées avec des systèmes embarqués Linux tels que :

- Debian
- Raspberry Pi OS
- Ubuntu
- Kali Linux
- DietPi
- LibreELEC
- et tout autre système basé sur une image brute.

L'objectif est de disposer d'un outil simple, rapide et autonome afin de sécuriser les environnements de développement avant toute modification importante.

Ce projet est notamment utilisé dans le cadre du développement du futur projet **IRON-WALL IA**.

---

# ✨ Fonctionnalités

- ✅ Interface graphique Win32 native
- ✅ Détection automatique des disques physiques jusqu'à **256 Go**
- ✅ Sauvegarde complète d'une carte microSD vers un fichier image (`.iso` / `.img`)
- ✅ Choix libre de l'emplacement du fichier image
- ✅ Restauration d'une image vers une nouvelle carte microSD
- ✅ Barre de progression avec pourcentage
- ✅ Journalisation des opérations en temps réel
- ✅ Icône intégrée à l'application
- ✅ Exécutable autonome
- ✅ Compatible Raspberry Pi

---

# 🚀 Cas d'utilisation

- Sauvegarde d'un Raspberry Pi avant une mise à jour.
- Duplication rapide d'environnements Linux embarqués.
- Création d'images de secours.
- Préparation de cartes microSD de développement.
- Sécurisation des prototypes matériels.
- Déploiement rapide de systèmes identiques.

---

# 📦 Utilisation

## Sauvegarder une carte SD

1. Insérer la carte microSD.
2. Lancer l'application en administrateur.
3. Sélectionner la carte source.
4. Cliquer sur :

```
Cloner SD vers image
```

5. Choisir l'emplacement du fichier `.iso`
6. Attendre la fin du clonage.

---

## Restaurer une image

1. Insérer la nouvelle carte microSD.
2. Lancer l'application en administrateur.
3. Sélectionner la carte destination.
4. Cliquer sur :

```
Restaurer vers nouvelle SD
```

5. Choisir l'image précédemment sauvegardée.
6. Attendre la fin de la restauration.

---

# ⚠️ Attention

Cet outil effectue des accès directs aux disques physiques.

Vérifiez toujours soigneusement :

- la carte source ;
- la carte destination.

Une mauvaise sélection peut entraîner une perte définitive des données.

---

# 🤝 Contributions

Les suggestions d'amélioration, remontées de bugs et contributions sont les bienvenues.

N'hésitez pas à ouvrir une **Issue** ou une **Pull Request**.

---

# © Licence

Copyright © AVHIRAL SAS

🌐 https://www.avhiral.com

DON PAYPAL : https://www.paypal.com/donate/?hosted_button_id=FSX7RHUT4BDRY
