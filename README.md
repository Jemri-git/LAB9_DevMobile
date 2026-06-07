# LAB 9 : Consommer un Web Service PHP 8 depuis une Application Android avec Volley

## Présentation

Ce projet met en place une communication entre une application mobile Android et un backend local basé sur PHP/MySQL (XAMPP). L'objectif principal est d'enregistrer des informations sur des étudiants dans une base de données relationnelle, en passant par des requêtes HTTP POST envoyées depuis l'appareil mobile.

La couche réseau côté Android repose sur la bibliothèque **Volley**, qui gère la file d'attente des requêtes de manière asynchrone. Le traitement des réponses retournées par le serveur utilise **Gson** pour désérialiser le JSON en objets Java. L'ensemble du système suppose que le téléphone et le serveur partagent le même réseau local Wi-Fi.

---

## Structure du projet

### Côté Android

<img width="547" height="589" alt="image" src="https://github.com/user-attachments/assets/b4a562bf-1da3-4d28-baa7-a75a957488a6" />

### Côté PHP


<img width="362" height="400" alt="image" src="https://github.com/user-attachments/assets/e2f32022-269e-4f77-977d-e0041afcc6df" />

---

## Mise en place de l'environnement

### 1. Démarrer XAMPP

Ouvrir le panneau de contrôle XAMPP et activer les modules **Apache** et **MySQL**.


<img width="825" height="302" alt="image" src="https://github.com/user-attachments/assets/9a45088b-59b5-4e97-a15c-1949ee40e162" />

### 2. Créer la base de données

Accéder à **phpMyAdmin**, puis créer une base nommée `school1` contenant une table `etudiants` avec les champs suivants :

| Champ | Type | Description |
|---|---|---|
| `id` | INT (AUTO_INCREMENT) | Identifiant unique |
| `nom` | VARCHAR | Nom de famille |
| `prenom` | VARCHAR | Prénom |
| `ville` | VARCHAR | Ville de résidence |
| `sexe` | VARCHAR | Genre |

<img width="774" height="325" alt="mysql" src="https://github.com/user-attachments/assets/96e8eb9f-7c37-48f6-8ebb-2a8259154480" />

---

## Validation du service web

### Test avec Postman

Avant d'intégrer le service dans l'application mobile, il est recommandé de vérifier son bon fonctionnement depuis **Postman** en envoyant une requête POST avec les paramètres attendus.

<img width="1081" height="886" alt="postman" src="https://github.com/user-attachments/assets/524c4cb3-e208-4eba-963c-6b9e8975a21b" />

### Test depuis l'application Android

Une fois le service validé, lancer l'application sur un appareil physique ou un émulateur connecté au même réseau Wi-Fi que le serveur XAMPP.


<img width="448" height="921" alt="image" src="https://github.com/user-attachments/assets/f5ca1737-3f66-45b6-8edc-c0178df8d4d2" />


---

## Points de configuration obligatoires

### Autoriser le trafic HTTP non chiffré

Par défaut, Android bloque les connexions HTTP en clair depuis Android 9 (Pie). Pour contourner cette restriction dans un contexte de développement local :

Dans `AndroidManifest.xml` :

```xml
<application
    android:usesCleartextTraffic="true"
    ... >
```

### Autoriser les connexions externes dans XAMPP

Par défaut, XAMPP n'accepte les connexions que depuis `localhost`. Pour permettre l'accès depuis un appareil mobile sur le même réseau, modifier le fichier `httpd-xampp.conf` :

Remplacer :
```apache
Require local
```

Par :
```apache
Require all granted
```

---

## Pistes d'amélioration

- Retourner un retour visuel à l'utilisateur (Toast ou Snackbar) selon le résultat de la requête
- Intégrer un écran de consultation affichant la liste des étudiants via une `RecyclerView`
- Migrer vers HTTPS en générant un certificat auto-signé, afin de supprimer la dépendance à `usesCleartextTraffic`

---

## Technologies utilisées

| Technologie | Rôle |
|---|---|
| Android (Java/Kotlin) | Application mobile cliente |
| Volley | Gestion des requêtes HTTP asynchrones |
| Gson | Désérialisation des réponses JSON |
| PHP 8 | Service web côté serveur |
| MySQL | Stockage des données |
| XAMPP | Serveur local Apache + MySQL |
| Postman | Test et validation du service web |
