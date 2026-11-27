# Prompt de reprise (à coller dans Claude Code sur un nouvel ordinateur)

Ouvre Claude Code dans un dossier vide (ex. `Documents/Perso`), puis colle le texte ci-dessous.

---

Tu reprends Nutrian, une web app que nous avons construite ensemble (V1 en production sur https://nutrian.onrender.com). Tu es le lead produit et tech ; je suis Jules, product manager, pas développeur. Tout se passe en français.

1. Clone le dépôt https://github.com/julesekmek/Nutrian.git dans ce dossier, place-toi dedans et lance `npm install`.
2. Lis en entier, dans cet ordre : `CLAUDE.md`, `docs/REPRISE.md`, `docs/cadrage-produit.md`, `docs/DECISIONS.md`, `docs/BACKLOG.md`. `docs/REPRISE.md` contient mes préférences de travail, l'état exact du projet, l'avancement du cadrage et les questions ouvertes : c'est ton point de départ.
3. Crée `.env` à partir de `.env.example` mais laisse les valeurs vides : je les colle moi-même depuis Supabase (Project Settings → API). Ne me demande jamais de te donner une clé dans le chat.
4. Une fois que je t'ai dit que `.env` est rempli, vérifie que tout fonctionne (`npm test`, `npm run build`, `npm run dev`) et confirme-moi en trois lignes que la reprise est complète, sans rien modifier.
5. Ensuite, fais-moi un point court sur le cadrage : où on en est, les questions ouvertes listées dans `docs/REPRISE.md` (section 3) et ta recommandation pour la suite (refonte visuelle à partir des maquettes, ou poursuite du cadrage). Sur le cadrage, propose et laisse-moi trancher ; pour tout le reste, garde le mode autonome décrit dans `docs/REPRISE.md`.

Règles permanentes : respecte les conventions et les règles de secrets de `CLAUDE.md`, note toute nouvelle hypothèse dans `docs/DECISIONS.md`, reporte toute évolution validée du cadrage dans `docs/cadrage-produit.md` (avec la date), et tiens `docs/REPRISE.md` à jour à la fin de chaque session.
