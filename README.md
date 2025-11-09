---
title: "TP React – Consommer une API avec fetch() et axios"
auteur: "Jamila Dabachine"
filiere: "Master Technologies Émergentes en Éducation – ENS Marrakech"
annee_universitaire: "2024 / 2025"
objectif: |
  Ce TP a pour but d’apprendre à consommer une API dans React en utilisant deux méthodes :
  - la fonction native fetch()
  - la librairie axios
  L’objectif est de comparer leur fonctionnement, gérer le chargement, les erreurs et structurer le code proprement.
---

# 🎯 Objectifs pédagogiques

- Comprendre la différence entre `fetch()` et `axios`
- Charger des données depuis une API publique
- Afficher des listes d’articles et d’utilisateurs dans React
- Gérer le **chargement**, les **erreurs** et les **données**
- Structurer correctement son code React

---

# 🧩 Étape 1 – Création du projet
npx create-react-app tp-api-react
cd tp-api-react
npm start
⚙️ Étape 2 – Installer Axios
npm install axios
Axios est une librairie qui simplifie les requêtes HTTP et la gestion des réponses.
<img width="480" height="674" alt="image" src="https://github.com/user-attachments/assets/2e158de1-5a47-49db-9349-33cf5fbea582" />

#  ✅ Étape 6 – Vérification du résultat

<img width="1755" height="848" alt="image" src="https://github.com/user-attachments/assets/e9a669c5-3fc4-4090-ad87-f0e900132ed9" />

👥 La liste des utilisateurs, leurs emails et leurs villes via axios

🔄 Un bouton pour recharger les données
