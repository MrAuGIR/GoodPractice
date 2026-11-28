# Plan — Mise à jour sécurité Symfony 7.4.x → ≥ 7.4.23 (backend)

## Contexte
Avis CERTFR-2026-AVI-1460 (9 GHSA Symfony du 04/11/2026, dont GHSA-3h27-hjv7-fqjx) :
filesystem, http-client, http-foundation, routing, security-http, serializer, yaml (json-path)
sont vulnérables **avant 7.4.23** (branche 7.x).

État de `backend/composer.lock` au 28/11/2026 :
- http-foundation, routing, security-http, http-client, yaml, framework-bundle : **7.4.13**
- filesystem 7.4.11, serializer 7.4.10
- Contrainte `extra.symfony.require = 7.4.*` → mise à jour **patch dans la même branche**, aucun changement de `composer.json` attendu.

Pertinent ici : l'API utilise security-http (lexik JWT + gesdinet refresh token) et serializer (API Platform).

## Étapes
1. **Branche** : depuis `develop` à jour → `git checkout -b fix/symfony-7.4.23-secu`
2. **Démarrer l'env** : `make start`
3. **Mise à jour** (dans le conteneur backend) :
   `make composer c='update "symfony/*" --with-all-dependencies'`
   - Vérifier : `make composer c='show "symfony/*"'` → tous les composants listés ≥ 7.4.23
   - `make composer c='audit'` → plus d'avis Symfony (noter les éventuels avis restants, ex. API Platform/lexik, sans les traiter dans cette PR sauf critique)
   - Le diff doit se limiter à `backend/composer.lock` (+ `symfony.lock` si recipes touchées — ne pas accepter de nouvelle recipe sans relecture)
4. **Non-régression** :
   - `make cc`
   - `make quality` (cs + phpstan) — si nouvelles dépréciations/erreurs PHPStan, corriger plutôt que baseliner
   - `make test-back` (et `make check` si temps)
   - Smoke test manuel : login JWT, refresh token, un endpoint API Platform en lecture/écriture
5. **Commit** : `[SECU] Symfony 7.4.x -> 7.4.23 (CERTFR-2026-AVI-1460)` → push → PR vers `develop`, puis `develop` → `master`.
6. **Déploiement** (cf. `docs/deploiement.md`) :
   - `./deploy/build.sh` (régénère `build/site/`, qui contient encore les anciennes versions) puis `SSH=… ./deploy/build.sh --push`
   - Sur le serveur : `php8.2-cli composer.phar install --no-dev --optimize-autoloader --classmap-authoritative` puis `php8.2-cli bin/console cache:clear`
   - Vérifier : `php8.2-cli composer.phar show symfony/http-foundation` → ≥ 7.4.23

## Hors périmètre (à décider séparément)
- `legacy/` (ancien site 2021, Symfony 5.3, branche sans correctif) : non déployé, non utilisé par `deploy/build.sh`.
  Le laisser tel quel, ou l'archiver/supprimer pour ne plus déclencher d'alertes d'audit. **Ne pas le servir en prod.**
