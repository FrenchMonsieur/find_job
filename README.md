# find_job – Recherche d'alternance et suivi des candidatures

Application web personnelle, faite avec **Symfony**, qui cherche des offres d'alternance en informatique via l'[API La Bonne Alternance](https://api.apprentissage.beta.gouv.fr) et suit mes candidatures jusqu'à la relance.
Projet de mon portfolio de BTS SIO option SLAM (octobre 2026), créé pour ne plus dépendre de LinkedIn et HelloWork.

> L'application est en ligne mais privée (un seul utilisateur, connexion obligatoire). Ce dépôt sert à montrer le code.

## Fonctionnalités

- Recherche d'offres par ville, rayon (10 à 100 km) et métier (développement, administration de systèmes, production et exploitation)
- Option pour ne garder que les offres publiées sur La Bonne Alternance
- Enregistrement des nouvelles offres uniquement, sans doublons
- Suivi en 5 onglets avec compteurs : Nouvelle, À postuler, Envoyée, Refusée, Pas intéressé
- Date de candidature notée automatiquement au passage en « Envoyée »
- Rappel de relance après 7 jours sans nouvelles, avec un bouton « J'ai relancé »
- Interface pensée pour le téléphone

## Technologies

| Technologie | Rôle |
| --- | --- |
| PHP 8.4 / Symfony 8.1 | Framework côté serveur |
| PostgreSQL + Doctrine ORM | Base de données (entité `Offre`) |
| Twig | Templates HTML |
| Symfony Security | Connexion et protection des pages |
| HttpClient | Appels aux API |
| API La Bonne Alternance | Offres d'alternance |
| API Géoplateforme (IGN) | Nom de ville → coordonnées GPS |
| alwaysdata (Apache) | Hébergement |

## Fonctionnement

```
Formulaire → OffreController → GeoClient ⇄ API Géoplateforme (ville → GPS)
                                    ↓
                    OffreImporter + OffreClient ⇄ API La Bonne Alternance
                                    ↓
                       Base de données (nouvelles offres)
                                    ↓
                             Liste à onglets
```

- `src/Controller/OffreController.php` : liste, recherche, changement de statut, relance
- `src/Controller/SecurityController.php` : connexion et déconnexion
- `src/Service/GeoClient.php` : transforme une ville en coordonnées GPS
- `src/Service/OffreClient.php` : appelle l'API La Bonne Alternance avec la clé d'accès
- `src/Service/OffreImporter.php` : trie les offres reçues et enregistre les nouvelles
- `src/Entity/Offre.php` : une offre et ses règles de suivi (statuts, relance après 7 jours)

## Sécurité

- Toutes les pages demandent d'être connecté
- Mot de passe stocké haché, dans une variable d'environnement
- Blocage 15 minutes après 5 essais de connexion ratés
- Jeton CSRF sur la connexion et sur chaque action
- Liste blanche pour le métier et le statut, rayon limité entre 1 et 200 km
- Clé de l'API dans `.env.local`, jamais dans Git
- En-têtes HTTP de sécurité (`X-Frame-Options`, `Strict-Transport-Security`…) et `noindex`

## Lancer le projet en local

Prérequis : PHP 8.4, Composer, la [CLI Symfony](https://symfony.com/download), PostgreSQL et une clé pour l'API La Bonne Alternance.

```bash
git clone https://github.com/FrenchMonsieur/find_job.git
cd find_job
composer install
```

Créer un fichier `.env.local` :

```
DATABASE_URL="postgresql://utilisateur:motdepasse@127.0.0.1:5432/find_job?serverVersion=16&charset=utf8"
LBA_API_TOKEN="ta_cle_api"
APP_PASSWORD_HASH='hash_genere_ci_dessous'
```

Générer le hash du mot de passe avec `php bin/console security:hash-password` (le mettre entre apostrophes simples, car il contient des `$`), puis :

```bash
php bin/console doctrine:database:create
php bin/console doctrine:schema:update --force
symfony server:start
```

Se connecter sur http://127.0.0.1:8000 avec l'identifiant `bou`.

## Pistes d'amélioration

- Message clair si une API ne répond pas
- Migrations Doctrine pour suivre l'évolution de la base
- Notes sur une offre et suppression d'une offre
- Messages de connexion en français
- Tests automatisés (règle des 7 jours avant relance)

---

Offres fournies par [La Bonne Alternance](https://labonnealternance.apprentissage.beta.gouv.fr/).
Auteur : Bou – [Portfolio](https://boundy-portfolio.netlify.app/) · [GitHub](https://github.com/FrenchMonsieur)
