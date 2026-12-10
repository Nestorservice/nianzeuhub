# NianzeuHub — recherche de talents

Prototype web de découverte de professionnels. La page d’accueil propose des profils par domaine, et le code contient des écrans de recherche, profil et tableau de bord. L’accueil lit un jeu de profils local dans `src/lib/data` ; il ne faut pas confondre cet aperçu avec un annuaire de production connecté.

## Démarrer le front-end

Installez les dépendances avec `npm install`, puis lancez `npm run dev`. Le script lance Next.js en développement sur `http://localhost:9002`. `npm run typecheck` lance la vérification TypeScript.

## Organisation

- `src/app/` : routes et pages Next.js.
- `src/components/` : composants d’interface et cartes de talents.
- `backend/` et `docker-compose.yml` : service FastAPI et configuration PostgreSQL.
- `docs/blueprint.md` : notes de conception, à distinguer des parcours déjà implémentés.

Le service backend dispose aussi d’un [dépôt dédié](https://github.com/Nestorservice/nianzeuhub_backend). Les étapes ci-dessus concernent le front-end ; l’intégration complète n’a pas été testée ici.
