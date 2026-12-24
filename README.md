# CoLive

**CoLive** est une plateforme web de colocation étudiante : les propriétaires y publient leurs logements, les étudiants les recherchent, contactent l'hôte et réservent. Le projet a été réalisé en équipe dans le cadre d'une SAÉ à l'IUT de Reims.

## Fonctionnalités

- **Annonces** : création, modification et suppression, photos, équipements standards ou personnalisés, localisation sur une carte.
- **Recherche** : filtres par ville, type, dates de disponibilité, prix, surface et équipements.
- **Réservations** : calendrier des dates déjà prises, demande acceptée ou refusée par l'hôte, annulation.
- **Messagerie** : contacts et conversations entre utilisateurs.
- **Notifications en temps réel** : messages, réservations, avis et favoris, via Mercure.
- **Avis et favoris** : notes sur les logements, page d'avis par hôte, annonces favorites dans le profil.
- **Assistant** : chatbot d'aide utilisant l'API Mistral.
- **Administration** : validation des annonces, suppression des annonces et des avis.

## Stack technique

| Domaine | Technologies |
| :--- | :--- |
| **Back-end** | PHP 8.3+, Symfony 7.3, Doctrine ORM, API Platform |
| **Front-end** | Twig, Bootstrap 5, Stimulus, Turbo, Tom Select, Leaflet, Flatpickr |
| **Base de données** | MySQL 8 |
| **Temps réel** | Mercure |
| **Tests et qualité** | Codeception, PHP-CS-Fixer |
| **Conteneurs** | Docker, FrankenPHP |

## Structure du projet

```text
assets/             JavaScript et contrôleurs Stimulus
config/             Configuration Symfony
migrations/         Migrations Doctrine
src/Controller/     Pages et actions
src/Entity/         Modèle de données et ressources API
src/EventListener/  Déclenchement des notifications
src/Factory/        Génération des données de test
src/DataFixtures/   Chargement des données de test
templates/          Vues Twig
tests/              Tests fonctionnels Codeception
```

---

## Installation du projet

**Prérequis** : PHP 8.3 ou plus, Composer, la CLI Symfony et MySQL 8.

1. **Cloner le projet** :
    ```bash
    git clone https://github.com/Benahmed-Adam/CoLive.git
    cd CoLive
    ```
2. **Installer les dépendances PHP via Composer** :
    ```bash
    composer install
    ```

3. **Configuration des bases de données** :
   Copiez le fichier d'environnement et modifiez la ligne DATABASE_URL avec vos accès locaux :
    ```bash
    cp .env .env.local
    ```
4. **Ajout de la liaison avec la base de donnée** :
   Dans .env.local, modifiez la ligne comme ceci
    ````env
   DATABASE_URL="mysql://USER:PASSWORD@127.0.0.1:3306/colive?serverVersion=8.0"
    ````
5. **Initialiser la base de données**
    ````bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate --no-interaction
   ````
6. **Charger les données de test (Fixtures)** :
   Cette étape crée automatiquement des annonces, des avis et les comptes utilisateurs par défaut (dont l'admin).
    ````bash
   php bin/console doctrine:fixtures:load --no-interaction
    ````

Les étapes 5 et 6 peuvent être rejouées d'un coup avec `composer db`. **Attention** : cette commande supprime puis recrée la base.

### Variables d'environnement

À définir dans `.env.local` :

| Variable | Rôle |
| :--- | :--- |
| `DATABASE_URL` | Connexion à MySQL |
| `MISTRAL_API_KEY` | Clé de l'API Mistral, nécessaire au chatbot |
| `MERCURE_URL`, `MERCURE_PUBLIC_URL`, `MERCURE_JWT_SECRET` | Hub Mercure, nécessaire aux notifications |

Les valeurs Mercure par défaut sont des exemples : hors Docker, il faut lancer un hub et renseigner son adresse.

### Avec Docker

La configuration Docker fournit l'application, MySQL et Mercure :
```bash
docker compose build
docker compose up --wait
docker compose exec php php bin/console doctrine:fixtures:load --no-interaction
```
L'application est alors disponible sur https://localhost (certificat local à accepter). Les migrations sont appliquées au démarrage.

---

## Identifiants de test

Grâce aux fixtures, vous pouvez vous connecter immédiatement avec les comptes suivants :

| Rôle | Email | Mot de passe |
| :--- | :--- | :--- |
| **Administrateur** | `admin@colive.com` | `admin` |
| **Étudiant** | `test@example.com` | `password` |

- **Accès Admin** : Le dashboard de modération est accessible sur [http://localhost:8000/admin/dashboard](http://localhost:8000/admin/dashboard).

---

## Exécuter les Tests

Le projet inclut une suite de tests fonctionnels avec **Codeception** pour garantir la sécurité et le bon fonctionnement de la modération.

### Préparer la base de test :
```bash
php bin/console doctrine:database:create --env=test
php bin/console doctrine:schema:create --env=test
```

### Lancer les tests :
```bash
php vendor/bin/codecept run
```

`composer test:codeception` recrée la base de test puis lance la suite (sous Linux ou macOS), et `composer fix:cs` corrige le style du code.

## Démarrer le serveur
Utilisez le serveur local de Symfony pour lancer l'application :
```bash
composer start
```
- L'application est maintenant disponible sur http://localhost:8000

## API

API Platform expose en lecture les annonces et les avis. La documentation interactive est disponible sur `/api`.

## Équipe

- Adam Benahmed ([@Benahmed-Adam](https://github.com/Benahmed-Adam)) : notifications temps réel, équipements, filtres de recherche, protection des données personnelles
- Hugo Alfredo
- Eliott Betry
- Nathan Buffet
