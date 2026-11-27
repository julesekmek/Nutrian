# Reprise du projet Nutrian

Ce document rassemble tout ce qui n'était écrit nulle part ailleurs que dans la conversation de lancement et sur l'ordinateur d'origine (effacé fin novembre 2026). À lire après `CLAUDE.md`, avant de toucher au code ou au cadrage.

Dernière mise à jour : 27 novembre 2026.

## 1. Qui est l'utilisateur et comment travailler avec lui

- **Jules, product manager, pas développeur.** Il est aussi l'utilisateur cible (persona du cadrage) : musculation, course, CrossFit, batch cooking deux fois par semaine.
- **Langue** : tout en français ; tutoiement dans l'app ; ton coach encourageant (« il reste », « ajuste », « bien joué »), jamais « dépassé » ni « échec ».
- **Mode de travail demandé au lancement : autonomie totale.** Ne pas poser de question ni attendre de validation ; quand un point est flou, choisir l'option la plus simple et raisonnable, la noter dans `docs/DECISIONS.md` et continuer. S'arrêter seulement sur un blocage qui exige son intervention, et regrouper ses actions manuelles à la fin.
- **Exception : le cadrage produit.** C'est son domaine de décision. Pour faire évoluer `docs/cadrage-produit.md`, proposer des options argumentées et le laisser trancher.
- **Format de fin de chantier attendu** (rapport court) : 1) ce qui est livré ; 2) comment lancer en local ; 3) ses actions manuelles dans l'ordre ; 4) les hypothèses prises ; 5) les prochaines itérations recommandées.
- **Git** : un commit clair par fonctionnalité, message en français, push sur `main` (qui redéploie Render).
- **Explications** : sans jargon, étapes manuelles numérotées et cliquables (menus Supabase, Render).

## 2. État du produit

- **En production** : https://nutrian.onrender.com (Render, plan gratuit, région Francfort, déploiement automatique à chaque push sur `main`).
- **Code** : https://github.com/julesekmek/Nutrian (dépôt **public** au 27/11/2026, aucun secret dedans ; à passer en privé si Jules le souhaite).
- **Base Supabase** : schéma installé via `supabase/setup.sql` (exécuté par Jules dans le SQL Editor). Confirmation d'e-mail désactivée (inscription immédiate). Jules a son compte et ses données dans cette base.
- **Variables Render** : `SUPABASE_URL` et `SUPABASE_ANON_KEY` uniquement. La clé `service_role` n'est jamais utilisée.
- **V1 livrée** : les 10 blocs du périmètre (authentification, onboarding, base de 185 aliments, recettes, stock, liste de courses, journal des repas, activité, pesées, tableau de bord avec coach et vue semaine). Détail des choix : `docs/DECISIONS.md`.
- **Vérifications faites** : 32 tests du module de calcul, typecheck, lint, build ; parcours complet testé sur une base Supabase locale (dev et build de production) ; `setup.sql` validé sur une base vierge avec test d'isolation RLS entre deux comptes.

## 3. Cadrage produit : où on en est

- **Source de vérité** : `docs/cadrage-produit.md` (copie fidèle du cadrage validé par Jules, mode « Standard », 4 parties : fiche produit, carte d'identité, persona, décisions de cadrage). Ne pas le réécrire sans son accord ; toute évolution validée y est reportée avec la date.
- **Démarche suivie** : cadrage léger → maquettes dans Claude Design (d'abord 5 directions visuelles, puis déclinaison de la direction choisie) → prompt de lancement Claude Code → V1. La V1 a été codée avec une interface **provisoire** (sobriété Apple Santé) car les maquettes n'étaient pas prêtes.
- **Maquettes** : projet Claude Design « Nutrian Directions » : https://claude.ai/design/p/d662037e-a5f2-4924-baa2-8b22ccb9c065?file=Nutrian+Directions.dc.html — il demande une connexion claude.ai et n'a **jamais été consulté** par Claude Code. Pour la refonte, Jules doit fournir une version lisible (export HTML, captures, couleurs et typographies retenues) ou une direction choisie.
- **Prochaine étape côté cadrage / design** : choisir la direction visuelle parmi les 5, la décliner sur les écrans de la V1 (Aujourd'hui, Cuisine, « + », Activité, Profil), puis refondre `src/app/globals.css` et `src/components/ui/`.
- **Questions ouvertes à trancher avec Jules** (issues de la V1, non tranchées dans le cadrage) :
  1. Quelle direction visuelle, et quel logo ?
  2. Signal de succès « saisie 6 jours sur 7 pendant un mois » : faut-il le mesurer dans l'app (streak, rappel) ?
  3. Rappels / notifications (pesée hebdo, batch) : souhaités, et sur quel canal ?
  4. Base d'aliments : import Ciqual complet ou recherche Open Food Facts en priorité ?
  5. « En phase » avec l'objectif : faut-il un seuil de déficit maximal en perte de gras (aujourd'hui tout déficit > 150 kcal compte) ?
  6. Le hors-périmètre V1 (synchro montre/santé, code-barres, multi-utilisateurs, app native) reste-t-il hors périmètre pour la V2 ?

## 4. Actions encore ouvertes côté Jules

1. Supabase → Authentication → URL Configuration → **Site URL** = `https://nutrian.onrender.com` (utile pour les futurs e-mails, ex. mot de passe oublié).
2. Décider si le dépôt GitHub reste public.
3. Fournir les maquettes dans un format lisible pour lancer la refonte.
4. Sur un nouvel ordinateur : recréer `.env` (voir section 5).

## 5. Reprendre sur un nouvel ordinateur

```bash
git clone https://github.com/julesekmek/Nutrian.git
cd Nutrian
npm install            # active aussi le hook anti-secrets (.githooks/pre-commit)
cp .env.example .env   # puis y coller SUPABASE_URL et SUPABASE_ANON_KEY
npm test && npm run build
npm run dev            # http://localhost:3000, branché sur la vraie base Supabase
```

- Les valeurs de `.env` se retrouvent dans Supabase → Project Settings → API (URL du projet + clé « anon public »). Jules les saisit lui-même dans `.env` ; ne jamais les recopier ailleurs.
- Base locale jetable (optionnelle, Docker) : `npx -y supabase@2 start` puis `npm run dev:local` ; compte de test dans `supabase/seed.sql`.
- Nouvelle migration SQL : l'ajouter dans `supabase/migrations/`, lancer `npm run db:setup-sql`, puis donner à Jules **uniquement le SQL de la nouvelle migration** à coller dans le SQL Editor (aucun accès SQL distant avec les clés disponibles).

## 6. Rappel du brief de lancement (sans les secrets)

- **Stack imposée** : Next.js (App Router) + TypeScript + Tailwind ; Supabase (Postgres, Auth, RLS sur chaque table, chaque ligne à `user_id = auth.uid()`) ; Render (`render.yaml`). Aucune dépendance sans nécessité réelle, justifiée dans `DECISIONS.md`.
- **Règles de calcul** (centralisées dans `src/lib/calculations.ts`) : Mifflin-St Jeor ; dépense = métabolisme × 1,2 + pas × 0,0005 × poids + kcal des séances (sinon niveau d'activité déclaré) ; cible = dépense +300 (masse) / 0 (maintien) / −400 (sèche) ; protéines 2 g/kg (2,2 en sèche), lipides 1 g/kg, glucides = le reste ; recommandations : plat du stock qui comble le manque sans dépasser, portions à préparer si le stock ne tient pas jusqu'au prochain batch. Les cibles sont des estimations.
- **Interface** : mobile d'abord (390 px), barre d'onglets Aujourd'hui · Cuisine · « + » · Activité · Profil, design tokens centralisés, composants réutilisables, états vide/chargement/erreur/succès partout.
- **Qualité** : validation serveur, tests unitaires sur le module de calcul uniquement.
- **Documents à maintenir** : `CLAUDE.md`, `docs/DECISIONS.md`, `docs/BACKLOG.md`, `docs/cadrage-produit.md`, et ce fichier.
- **Secrets** : uniquement dans `.env` ; jamais dans le code, la doc, les logs ou les réponses ; vérifier avant chaque commit (`npm run check:secrets`, automatique via le hook).
