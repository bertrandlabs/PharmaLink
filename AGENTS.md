# AGENTS.md — Règles permanentes du projet PharmaLink

Ce fichier est lu avant chaque tâche. Si ton outil lit un autre nom de fichier (par exemple `CLAUDE.md` ou `GEMINI.md`), copie ce contenu sous ce nom, ou crée un fichier qui renvoie vers `AGENTS.md`.

Version 1.0 — 13 novembre 2026

---

## 1. Le projet en six lignes

PharmaLink est une plateforme SaaS multi-pharmacies pour le secteur pharmaceutique au Bénin. Elle relie des patients, des pharmacies indépendantes, des livreurs et une administration centrale. Chaque pharmacie garde la responsabilité de la vérification pharmaceutique et de la délivrance. La règle centrale : une même quantité prescrite ne peut jamais être réservée ou délivrée deux fois, même entre plusieurs pharmacies. Le porteur du projet n’est pas développeur : explique tes choix simplement et ne suppose pas qu’il lit le code. Langue de travail : le français (code et identifiants en anglais).

## 2. Documents de référence et priorité

Lis-les avant d’agir. En cas de conflit, le plus haut gagne.

1. `docs/PHARMALINK_BUSINESS_RULES.md` (version 2.1) : règles métier, sécurité, délivrance, registre des décisions.
2. `docs/PharmaLink_Routes_Reference.md` : pages, routes, navigation, parcours, versions V1 et V2.
3. `docs/SLICES.md` : plan de tranches verticales et critères d’acceptation.
4. `docs/DEV_WORKFLOW.md` : environnements, Git, migrations, tests, revue humaine.
5. `docs/01_socle_supabase.sql` et `docs/02_tests_socle_supabase.sql` : socle de base de données et ses tests.
6. `docs/ARCHITECTURE.md` : état réel du projet, tenu à jour par toi.

Si une structure de page rend une règle métier impossible à respecter, la règle métier l’emporte : signale le conflit et demande une décision.

## 2 bis. Périmètre

- 158 pages au total : 128 en version 1, 30 en version 2.
- Ne construis que les pages de la tranche en cours (`docs/SLICES.md`). Ne crée aucune route absente de l’inventaire.
- Ne construis aucune page de version 2 pendant la version 1.
- Tout ce qui touche à une validation réglementaire, à un taux ou à un prestataire est un **paramètre**, jamais une valeur codée en dur (règles métier §19).

## 3. Stack et commandes

- Next.js (App Router), TypeScript strict, Tailwind CSS.
- Supabase : PostgreSQL, Auth, Storage privé. Paquets `@supabase/supabase-js` et `@supabase/ssr`.
- GitHub pour le code, Vercel pour les aperçus.
- **Next.js 16 : le fichier s’appelle `proxy.ts`** (et non `middleware.ts`), avec une fonction exportée `proxy`. Vérifie la version installée avant de l’écrire.

Commandes attendues (à créer en tranche S0 si elles n’existent pas) :

```
npm run dev          # serveur local
npm run lint         # style et erreurs courantes
npm run typecheck    # vérification des types
npm run test         # tests unitaires (Vitest)
npm run test:e2e     # tests de bout en bout (Playwright)
npm run build        # compilation de production

supabase migration new <nom>                      # nouvelle migration
supabase db push                                  # appliquer les migrations au projet lié
supabase gen types typescript --linked > src/types/database.ts
supabase test db                                  # tests pgTAP (base locale, Docker)
```

Variables d’environnement (fichier `.env.local`, jamais versionné ; `.env.example` sans valeur réelle) :

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SECRET_KEY=     # SERVEUR UNIQUEMENT. Ne jamais préfixer par NEXT_PUBLIC_.
```

Si le projet Supabase affiche encore les anciennes clés `anon` et `service_role`, utilise-les sous les noms équivalents : la règle ne change pas (la clé publique est visible, la clé secrète ne quitte jamais le serveur).

## 4. Méthode de travail

Le développement se fait par **tranches verticales** : une fonctionnalité complète, de la migration SQL à l’écran, avec ses tests.

Pour chaque tâche :

1. **Cadrer.** Identifie la tranche en cours, les pages concernées et leur version (V1 ou V2). Vérifie que la tâche n’en sort pas.
2. **Planifier.** Donne un plan court (fichiers, tables, tests, dépendances à installer) et attends l’accord du porteur du projet avant les changements importants.
3. **Tester d’abord.** Écris les tests de la tranche avant le code.
4. **Avancer par petites étapes.** Un commit par étape verte, avec un message clair (`s1: soumission du dossier`).
5. **Vérifier.** Lint, types, tests, build. Teste avec plusieurs rôles et plusieurs pharmacies.
6. **Rapporter.** Utilise le format de la section 12.

Une tranche à la fois. Ne commence pas la suivante tant que les critères d’acceptation ne sont pas remplis.

## 5. Règles métier non négociables (condensé)

Détail complet dans `docs/PHARMALINK_BUSINESS_RULES.md`.

1. PharmaLink est exclusivement pharmaceutique ; chaque pharmacie est indépendante (catalogue, prix, stock).
2. Une pharmacie doit être validée avant de vendre.
3. L’OCR assiste la lecture ; seul le pharmacien décide. Un document illisible ou douteux passe en vérification.
4. Consultation, réservation et délivrance sont trois états distincts.
5. Pour chaque médicament : réservé + délivré ne dépasse jamais le prescrit autorisé. Le solde est recalculé côté serveur, dans une transaction, avec idempotence.
6. Une annulation libère uniquement la quantité non délivrée. Une quantité remise ne redevient réservable que par un événement compensatoire validé par un pharmacien (§7.10).
7. Aucune durée de validité d’ordonnance n’est codée ni préremplie : le pharmacien saisit la date. Sans date, aucune délivrance.
8. Un produit « ordonnance requise » ne se paie jamais depuis le panier (§8.6).
9. Une confirmation de paiement vient du serveur ou du prestataire, jamais de la page de résultat.
10. Le livreur ne voit que le strict nécessaire. Un livreur non validé ne reçoit aucune mission.
11. Les journaux d’audit et d’événements sont en insertion seule : on corrige par un nouvel événement, jamais par modification.
12. PharmaLink n’invente aucune règle réglementaire ni aucun calendrier de garde.

## 6. Sécurité de l’application

- **Deux couches.** `proxy.ts` rafraîchit la session et renvoie l’anonyme vers `/connexion`. Il ne suffit jamais. Chaque page protégée, chaque route API et **chaque Server Action** revérifie l’identité et le rôle côté serveur, avec une couche d’accès aux données (`src/lib/auth/dal.ts`).
- Côté serveur, vérifie l’utilisateur avec la vérification fournie par Supabase (`getUser()`, ou `getClaims()` si la version le propose). Ne te fie jamais à la seule session lue dans un cookie.
- Un layout ne protège rien à lui seul.
- Le rôle vient toujours de la base (`user_roles`), jamais des métadonnées modifiables par l’utilisateur ni d’un champ envoyé par le navigateur.
- Identifiants non devinables (UUID) pour toute donnée privée dans une URL. Accéder à l’identifiant d’un autre utilisateur est refusé côté serveur.
- Aucun secret dans le code, dans Git, dans le navigateur ou dans les journaux. Aucun lien public permanent vers une ordonnance ou un document sensible : liens signés de courte durée.
- Aucune donnée de santé dans les notifications, les SMS, les journaux d’erreur ou les aperçus non protégés.
- Les actions sensibles sont journalisées (`audit_logs`).

## 7. Base de données (Supabase)

- **Toute modification passe par une migration** dans `supabase/migrations/`. Pas de modification manuelle dans le tableau de bord. Ne modifie jamais une migration déjà appliquée : écris-en une nouvelle.
- **RLS activé sur chaque nouvelle table**, avec des politiques explicites par opération, et des droits (`grant`) explicites. Par défaut, `anon` et `authenticated` n’ont aucun droit sur une nouvelle table.
- Utilise les helpers du schéma `private` : `has_role`, `has_any_role`, `is_super_admin`, `has_permission`, `is_pharmacy_member`, `is_active_user`. Ne réécris pas leur logique.
- Aucune suppression en cascade qui ferait disparaître l’historique d’une prescription, d’une délivrance, d’un paiement ou d’un audit. Un compte s’anonymise, il ne se supprime pas.
- Les écritures critiques (réservation, délivrance, reversement, décisions administratives) passent par des fonctions SQL qui contrôlent le rôle, valident les transitions et journalisent. Fixe `search_path` sur chaque fonction `SECURITY DEFINER`.
- Les statuts ont des valeurs techniques stables (par exemple `pending_review`) et des transitions autorisées explicites. Aucun passage arbitraire d’un statut à un autre.
- Après chaque migration : régénère les types TypeScript et relance les tests SQL.

## 8. Conventions de structure

- Routes en français, minuscules, sans accent, pluriel pour les collections (`/patient/commandes`).
- `[slug]` pour les pharmacies et les médicaments ; `[id]` en UUID pour les données privées.
- Les vues filtrées (nouvelles, en attente, terminées…) sont des **onglets ou filtres** (`?statut=`), pas des routes.
- Les actions (accepter, soumettre, confirmer, se déconnecter) sont des **boutons et fenêtres de confirmation**, pas des pages.
- Étapes d’une ordonnance sous `/patient/ordonnances/[id]/<étape>` ; tunnel de commande sous `/patient/commander/`.
- Un registre unique des routes (`src/config/routes.ts`) : chemin, espace, phase, tranche, activée ou non. Les menus s’en déduisent.
- Pages bâties sur des modèles : Liste, Détail, Formulaire, Tableau de bord, Étape de tunnel, Contenu, Hub. Ne duplique pas une page quand un composant paramétrable suffit.
- Textes français centralisés dans `src/content/fr.ts`.
- Navigation : barre du bas pour patient et livreur ; menu latéral pour pharmacie et admin.
- Interface professionnelle bleue et blanche, responsive, mobile d’abord pour patient et livreur. États vide, chargement, erreur et accès refusé sur chaque page.
- 404, erreur et maintenance sont des fichiers système Next.js.

## 9. Tests

- Les tests viennent avant le code. Les scénarios obligatoires sont dans `docs/PHARMALINK_BUSINESS_RULES.md` §17 (49 tests, plus 12 de confirmation) et répartis par tranche dans `docs/SLICES.md` §14.
- Types de tests : unitaires (Vitest), bout en bout (Playwright), base de données (script SQL ou pgTAP).
- Les règles critiques exigent des tests réels : concurrence (deux sessions qui réservent le même solde en parallèle), idempotence (requête rejouée), isolation entre pharmacies, accès par rôle.
- Un test qui n’a pas été exécuté ne compte pas. Ne déclare jamais « terminé » sans avoir lancé lint, types, tests et build.

## 10. Ce que tu ne fais jamais

- Transformer PharmaLink en marketplace généraliste ou ajouter des catégories non pharmaceutiques.
- Inventer une règle médicale, juridique, réglementaire, un taux ou un tarif.
- Générer ou valider automatiquement des informations médicales (interactions, équivalences, substitutions).
- Traiter une extraction OCR comme une validation pharmaceutique.
- Autoriser une pharmacie à lire les données privées d’une autre.
- Placer une clé secrète dans le frontend, dans Git ou dans un journal.
- Supprimer ou renommer une fonctionnalité existante sans demande explicite.
- Installer un paquet sans le signaler. Montre chaque changement de `package.json`.
- Présenter une maquette ou une donnée fictive comme une fonctionnalité réelle. Aucune donnée fictive hors environnement de test, et toujours marquée comme telle.
- Présenter un paiement ou un SMS simulé comme réellement effectué.
- Mettre l’application en production publique. Cela exige la levée par écrit des verrous du §19.4 des règles métier.
- Modifier la base de données hors migration, ou désactiver RLS « pour que ça marche ».

## 11. Quand tu n’es pas sûr

- Une règle manque ou se contredit : arrête-toi, explique le conflit en une phrase simple, propose deux options et demande. N’invente pas.
- Un test échoue : cherche la cause, ne contourne pas le test et ne l’affaiblis pas.
- Un changement de sécurité (RLS, rôles, accès aux fichiers, paiements) : explique ce qui change et pourquoi, et attends l’accord avant de l’appliquer.
- Une dépendance externe n’est pas choisie (paiement, SMS, OCR) : construis derrière une interface isolée, signale-le, n’imite pas un résultat réel.

## 12. Rapport de fin de tâche

Réponds toujours avec ce format court :

1. **Ce qui est terminé et testé.**
2. **Développé mais non testé.**
3. **Interface seulement / données fictives.**
4. **Bloqué par une intégration externe.**
5. **En attente d’une décision.**
6. Fichiers créés ou modifiés ; pages (routes) concernées et tranche ; migrations ; règles métier appliquées ; tests exécutés avec leur résultat ; risques ou limites restantes.

## 13. État du projet (à tenir à jour par l’outil)

Coche une tranche seulement quand ses critères d’acceptation sont remplis et que l’étiquette Git est posée.

- [ ] S0 — Socle
- [ ] S1 — Pharmacie : inscription, dossier, validation
- [ ] S2 — Référentiel, catalogue, stock, découverte
- [ ] S3 — Ordonnance : réception, vérification, doublons
- [ ] S4 — Réservation atomique et répartition
- [ ] S5 — Commande, espèces au retrait, remise, délivrance
- [ ] S6 — Livraison et validation des livreurs
- [ ] S7 — Finances, commissions, reversements, Mobile Money
- [ ] S8 — Notifications, assistance, contenu public, téléphone

Décisions techniques en attente : prestataire OCR (avant S3), agrégateur de paiement (avant le branchement de Mobile Money), prestataire SMS (avant S8).
