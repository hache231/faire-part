# 📄 CBFC Lisala — Générateur de Faire-part

> Outil interne développé pour le **Département de la Jeunesse Baptiste (ÉCODIM / Section AÎNÉ)**
> de l'Église Locale CBFC Lisala — 13ème Communauté Baptiste du Fleuve Congo (ECC).

Il permet de générer, personnaliser et exporter en PDF des faire-part officiels
à en-tête de l'église, au format **A4 portrait avec marges étroites**, prêts à imprimer ou à envoyer.

---

## 🎯 Contexte et motivation

La préparation des faire-part pour les activités de l'église (retraites spirituelles,
événements de la jeunesse, convocations, etc.) était un processus long et répétitif,
réalisé manuellement dans un traitement de texte à chaque occasion.

Cet outil a été créé pour **réduire ce temps de travail**, garantir une présentation
cohérente et professionnelle des courriers officiels, et permettre à n'importe quel
membre autorisé de générer un document en quelques secondes.

---

## ⚡ Pourquoi du web statique ?

Ce projet repose intentionnellement sur des **fichiers HTML / CSS / JavaScript purs**,
sans framework, sans serveur backend, sans base de données. Ce choix est motivé par
des contraintes concrètes de terrain :

| Contrainte | Solution apportée |
|---|---|
| **Urgence** — outil nécessaire rapidement | Pas de déploiement, pas de build : on ouvre le fichier et ça marche |
| **Ressources limitées** — pas de budget serveur | Fonctionne entièrement dans le navigateur, hébergement gratuit possible (GitHub Pages) |
| **Connectivité incertaine** | Utilisable **hors ligne**, même sans connexion internet |
| **Maintenance zéro** | Aucune dépendance serveur à surveiller ni mettre à jour |
| **Portabilité maximale** | Le dossier complet peut être copié sur une clé USB et utilisé sur n'importe quel poste |

---

## ✨ Fonctionnalités

- **Aperçu temps réel** — chaque champ modifié met à jour le document instantanément
- **Export PDF A4** — format portrait, marges étroites (1,27 cm), couleurs préservées
- **En-tête officielle** — logo, coordonnées, références réglementaires de l'église
- **Accès protégé** — mot de passe chiffré en SHA-256 via la Web Crypto API native
- **Session sécurisée** — `sessionStorage` isolé par onglet, déconnexion manuelle disponible

---

## 🔐 Sécurité

L'accès est protégé par un mot de passe dont l'empreinte **SHA-256** est stockée dans
le code via la Web Crypto API intégrée au navigateur. Le mot de passe en clair
n'apparaît nulle part dans les fichiers versionnés.

> 📖 Voir `CONFIG.md` *(fichier privé, non versionné)* pour la gestion du mot de passe
> et la procédure de renouvellement.

---

## 📁 Structure du projet

```
cbfc-lisala-faire-part/
├── login.html     ← Point d'entrée — page de connexion
├── index.html     ← Éditeur de faire-part avec aperçu temps réel
├── cfbc.jpg       ← Logo officiel de l'église
├── README.md      ← Ce fichier
├── .gitignore     ← Exclut CONFIG.md et les fichiers système
└── CONFIG.md      ← ⛔ Privé, non versionné — gestion du mot de passe
```

---

## 🚀 Utilisation

1. Clonez ou téléchargez le dépôt
2. Obtenez le mot de passe auprès du responsable (voir `CONFIG.md`)
3. Ouvrez `login.html` dans votre navigateur
4. Renseignez les champs du formulaire — l'aperçu se met à jour en temps réel
5. Cliquez sur **Exporter PDF — Format A4**
6. Dans le dialogue d'impression, sélectionnez **Enregistrer en PDF** et activez
   **« Graphiques d'arrière-plan »** pour conserver les couleurs et bordures

---

## 🛠️ Technologie

- **HTML5** — structure sémantique
- **Tailwind CSS** (CDN) — mise en page et styles utilitaires
- **JavaScript vanilla** — synchronisation temps réel, export, authentification
- **Web Crypto API** — hachage SHA-256 natif, aucune librairie tierce
- **CSS `@media print` + `@page`** — mise en page A4 précise pour l'export PDF

---

*© 2026 — Église CBFC Lisala · Département Jeunesse Baptiste · Section AÎNÉ*
