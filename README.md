# PGI Nordik Adventures

**Progiciel de Gestion Intégré (ERP)** de bureau développé en **WPF / .NET 8** pour l'entreprise fictive *Nordik Adventures*. L'application réunit la gestion des **stocks**, des **finances** et de la **relation client (CRM)** dans une interface Windows unique, avec authentification multi-rôles et persistance **MySQL**.

> Projet réalisé dans un cadre académique pour mettre en pratique le développement d'applications de bureau riches (WPF), l'architecture par modules et l'accès à une base de données relationnelle.

## Modules

| Module | Fonctionnalités |
|---|---|
| 📦 **Stocks & Achats** | Gestion des produits, fournisseurs, achats et historique des mouvements de stock |
| 💰 **Finances** | Journal comptable, états financiers, suivi comptable |
| 🤝 **CRM** | Clients, interactions, espace d'achat client |
| 📊 **Rapports** | Rapports de ventes et graphiques de synthèse |
| 🔐 **Authentification** | Connexion / inscription, gestion des rôles et des accès par module |

## Rôles

L'application distingue plusieurs profils d'accès :

- **Administrateur** — accès à tous les modules
- **Gestionnaire** — accès à tous les modules
- **Comptable** — orienté module Finances
- **Employé (Ventes)** — accès selon les permissions
- **Client** — accès à l'espace d'achat uniquement

> Des comptes de **démonstration locaux** (ex. `admin` / `admin123`) sont fournis dans [docs/IDENTIFIANTS_TEST.md](docs/IDENTIFIANTS_TEST.md). ⚠️ Ce sont des comptes de test destinés à une base locale de démonstration — sans aucune valeur en dehors de ce contexte.

## Stack technique

- **.NET 8** (`net8.0-windows`)
- **WPF** (Windows Presentation Foundation, XAML)
- **MySQL** via `MySql.Data` 9.1
- Architecture par fenêtres/modules (`Views/`, `Models/`, `Services/`, `Helpers/`)

## Prérequis

- [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0) (Windows)
- **MySQL Server** 8.x
- Visual Studio 2022 (recommandé) ou `dotnet` CLI

## Configuration de la base de données

⚠️ **Aucun identifiant n'est versionné.** La chaîne de connexion n'est plus codée en dur : elle est lue depuis un fichier de configuration non versionné, sinon depuis des variables d'environnement, sinon depuis des valeurs locales par défaut (sans mot de passe).

1. Copier le modèle de configuration :

   ```bash
   cp appsettings.json.example appsettings.json
   ```

2. Renseigner vos identifiants MySQL dans `appsettings.json` :

   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost;Database=NordikAdventuresERP;Uid=root;Pwd=VOTRE_MOT_DE_PASSE_MYSQL;"
     }
   }
   ```

   *Alternative* : définir les variables d'environnement `PGI_DB_SERVER`, `PGI_DB_NAME`, `PGI_DB_UID`, `PGI_DB_PWD`.

3. Créer la base et les tables en suivant les guides du dossier [`docs/`](docs/).

## Installation & lancement

```bash
# Restaurer et compiler
dotnet build

# Lancer l'application
dotnet run
```

Ou ouvrir le projet dans Visual Studio 2022 et lancer avec **F5**.

## Documentation détaillée

Le dossier [`docs/`](docs/) contient les guides d'installation et de dépannage :

- [Guide de démarrage rapide](docs/GUIDE_DEMARRAGE_RAPIDE.md)
- [Installation de la base de données (étape par étape)](docs/INSTALL_BDD_ETAPE_PAR_ETAPE.md)
- [Installation MySQL](docs/README_INSTALLATION_MYSQL.md)
- [Guide rapide SQL](docs/GUIDE_RAPIDE_SQL.md)
- [Résolution des erreurs de base de données](docs/RESOLUTION_ERREUR_BDD.md)
- [Valeurs des énumérations](docs/VALEURS_ENUM.md)
- [Identifiants de test (démo locale)](docs/IDENTIFIANTS_TEST.md)

## Licence

Distribué sous licence MIT. Voir [LICENSE](LICENSE).
