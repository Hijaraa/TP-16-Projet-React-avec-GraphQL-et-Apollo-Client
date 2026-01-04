# Projet React avec GraphQL et Apollo Client

Application de gestion de comptes bancaires et de transactions développée avec React, GraphQL et Apollo Client.

## 📋 Description

Cette application permet de :
- Créer et gérer des comptes bancaires (Courant ou Épargne)
- Ajouter des transactions (Dépôts et Retraits)
- Visualiser la liste des comptes et leurs soldes
- Consulter l'historique des transactions

## 🛠️ Technologies utilisées

- **React** 18.3.1
- **GraphQL** 16.12.0
- **Apollo Client** 3.8
- **Tailwind CSS** 3.4.18
- **TypeScript** 5.9.3

## 📦 Installation

1. Clonez le dépôt :
```bash
git clone https://github.com/Hijaraa/TP-16-Projet-React-avec-GraphQL-et-Apollo-Client.git
cd TP-16-Projet-React-avec-GraphQL-et-Apollo-Client
```

2. Installez les dépendances :
```bash
npm install --legacy-peer-deps
```

## 🚀 Lancement

Assurez-vous que le serveur GraphQL est démarré sur `http://localhost:8082/graphql`, puis lancez l'application :

```bash
npm start
```

L'application sera accessible sur `http://localhost:3000`.

## 📁 Structure du projet

```
src/
├── apollo/
│   └── client.js          # Configuration Apollo Client
├── components/
│   ├── CompteList.js      # Liste des comptes
│   ├── CreateCompte.js    # Formulaire de création de compte
│   ├── TransactionForm.js # Formulaire de transaction
│   └── TransactionList.js # Liste des transactions
├── graphql/
│   ├── queries.ts         # Requêtes GraphQL
│   ├── mutations.ts       # Mutations GraphQL
│   ├── types.ts           # Types TypeScript
│   └── interfaces.ts      # Interfaces TypeScript
├── App.js                 # Composant principal
└── index.js               # Point d'entrée
```

## 🔧 Configuration

Le client Apollo est configuré pour se connecter au serveur GraphQL à l'adresse :
```
http://localhost:8082/graphql
```

Pour modifier cette configuration, éditez le fichier `src/apollo/client.js`.

## 📝 Fonctionnalités

### Gestion des comptes
- Création de comptes (Courant ou Épargne)
- Visualisation de tous les comptes
- Affichage du solde et de la date de création

### Gestion des transactions
- Ajout de transactions (Dépôt ou Retrait)
- Visualisation de toutes les transactions
- Affichage des détails du compte associé

## 🧪 Tests

Pour lancer les tests :
```bash
npm test
```

## 📦 Build

Pour créer une version de production :
```bash
npm run build
```

## 📄 Licence

Ce projet est un projet éducatif.

## 👤 Auteur

Projet développé dans le cadre du TP-16 - Projet React avec GraphQL et Apollo Client

