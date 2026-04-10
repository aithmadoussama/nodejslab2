# 🌦️ Projet : Météo en Temps Réel (Node.js + WebSocket)

## 📌 Description
Ce projet est une application **Node.js** qui permet de diffuser des données météorologiques en temps réel à l’aide de **WebSocket**.  
Les données météo sont lues à partir d’un fichier CSV et envoyées automatiquement aux clients connectés.

---

## 🚀 Technologies utilisées
- Node.js
- WebSocket (ws)
- CSVtoJSON
- Nodemon (développement)

---

## 📂 Structure du projet
```
meteo-realtime/
│
├── index.js            # Serveur principal
├── package.json        # Dépendances Node.js
├── data/               # Fichiers CSV (météo)
└── node_modules/       # Dépendances
```

---

## ⚙️ Installation

### 1. Cloner ou extraire le projet
```bash
unzip meteo-realtime.zip
cd meteo-realtime
```

### 2. Installer les dépendances
```bash
npm install
```

---

## ▶️ Lancer le projet

### Mode normal :
```bash
node index.js
```

### Mode développement (avec nodemon) :
```bash
npx nodemon index.js
```

---

## 🌐 Fonctionnement

1. Le serveur Node.js démarre  
2. Il lit les données météo depuis un fichier CSV  
3. Une connexion WebSocket est ouverte  
4. Les données sont envoyées automatiquement aux clients connectés en temps réel  

---

## 📡 Exemple de données envoyées
```json
{
  "ville": "Marrakech",
  "temperature": 28,
  "humidite": 40,
  "etat": "ensoleillé"
}
```

---

## 🧠 Objectif pédagogique
- Comprendre le fonctionnement du **temps réel (real-time)**
- Utiliser **WebSocket en JavaScript**
- Manipuler des fichiers **CSV**
- Créer un serveur Node.js simple

---

## Demonstration 

https://github.com/user-attachments/assets/017aa00b-d802-4e70-a604-de3896d6c7fd


## 👨‍🏫 Auteur
AIt Hmad Oussama
---

## 📌 Améliorations possibles
- Ajouter une interface web (HTML + JS)
- Stocker les données dans une base de données
- Ajouter des graphiques (Chart.js)
- Déployer sur un serveur en ligne

---

## 🏁 Conclusion
Ce projet montre comment construire une application de **météo en temps réel** avec Node.js et WebSocket.
```
