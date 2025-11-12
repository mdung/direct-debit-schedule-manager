# Gestionnaire de Planification des Prélèvements

Système de gestion des bandes de prélèvement automatique avec backend Spring Boot et frontend ReactJS.

## 🎯 Objectifs
- Gérer les calendriers des bandes de prélèvement par mois
- Modifier les informations des bandes (admin uniquement)
- Copier automatiquement les données du mois précédent

## 🏗️ Cấu trúc dự án
```
direct-debit-schedule-manager/
├── backend/                 # Spring Boot application
│   ├── src/main/java/
│   ├── src/main/resources/
│   └── pom.xml
├── frontend/               # ReactJS application
│   ├── src/
│   ├── public/
│   └── package.json
└── README.md
```

## 🚀 Cách chạy

### Backend (Spring Boot)
```bash
cd backend
mvn spring-boot:run
```

### Frontend (ReactJS)
```bash
cd frontend
npm install
npm start
```

## 📋 Fonctionnalités
- ✅ Gestion des bandes de prélèvement par mois
- ✅ Interface admin pour modification
- ✅ Validation des données
- ✅ Copie automatique depuis le mois précédent
- ✅ Sélecteur de calendrier pour les dates "# direct-debit-schedule-manager" 
