# Synchronisation offline-first — Appointment

## État actuel vérifié

Le projet Supabase dédié est `Appointment` (`vkmgakmujipnpjlawjqm`), PostgreSQL 17, en région `eu-central-1`. Il ne faut pas utiliser le projet `CyberScrape`.

Le schéma public possède 16 tables avec RLS activée. Les entités mutables principales disposent maintenant d'une version serveur et d'un tombstone `deleted_at`, ainsi que d'index de lecture incrémentale par workspace/date/ID. Les types TypeScript sont générés depuis le schéma distant.

**Le moteur bidirectionnel push/pull est implémenté, mais sa couverture métier reste partielle.** `AppContext` raccorde les mutations de réservations et les changements de statut housekeeping à l'Outbox ; le backfill initial pousse également l'établissement, les groupes de ressources, les ressources et les réservations dans l'ordre causal. Les autres domaines ne sont pas tous raccordés. La présence d'un client Supabase ou d'un état réseau ne prouve jamais qu'une opération est synchronisée : seul un ACK serveur vérifié le confirme. La synchronisation Supabase n'est pas la réplication P2P ; aucun transport ou moteur de réplication directe entre appareils n'est actuellement présent dans ce dépôt.

## Architecture cible

- IndexedDB reste la source de vérité locale.
- Chaque mutation locale est enregistrée dans une transaction IndexedDB avec son événement Outbox.
- L'Outbox utilise un UUID d'opération stable, un ID d'entité stable, un type d'opération, un payload versionné, un compteur de tentatives et un état.
- Le push est idempotent ; un ACK serveur seul permet de retirer une opération de l'Outbox.
- Le pull est paginé et scoped par workspace et établissement.
- Les tombstones sont conservés jusqu'à confirmation de réplication et respect des règles de rétention.
- Les conflits sont explicites et résolus selon le domaine ; pas de Last Write Wins sur réservations ou finances.

## Ordre de livraison restant

1. Fermer l'écart de modèle distant `Hotel → Establishment → Floor → Resource` sans inventer de racines ni fusionner les bâtiments CardLock.
2. Étendre l'Outbox aux mutations complètes des domaines non encore raccordés : tâches, stock, tarifs, factures, paiements et gestion des groupes/ressources hors backfill.
3. Ajouter une stratégie de conflits métier explicite pour les réservations concurrentes et les opérations financières ; aucune règle Last Write Wins sur ces domaines.
4. Valider les contraintes, RLS et migrations sur un environnement de développement contrôlé, puis régénérer les types depuis le schéma autoritatif.
5. Compléter les tests de convergence, retry, offline/online, suppression, concurrence et isolation multi-workspace.
6. Concevoir puis implémenter séparément le P2P direct entre appareils, avec admission, révocation, récupération et reprise après crash. Le P2P ne doit pas être activé avant validation des invariants critiques.

## Implémentation Outbox livrée — moteur push/pull partiel

La base IndexedDB est en version 7 (`outbox`, `tombstones`, `workspaceEntities`, `issuedCards`, `resourceGroups`, `eventLogs` et migrations de réservation). La mise à niveau crée les stores Outbox vides : aucune donnée de démonstration n'est mise en file.

- `putWithOutbox` et `deleteWithOutbox` englobent l'instantané local workspace-scoped, l'événement Outbox et le tombstone dans une seule transaction IndexedDB.
- Le moteur bidirectionnel (`src/services/supabase/supabaseSync.ts`) exécute automatiquement (démarrage, reconnexion `online`, focus/visibilité, intervalle périodique, debounce post-mutation) ou sur clic **« Forcer sync »** :
  1. Le push séquentiel des événements Outbox en attente (`resource` avant `booking`) vers `pmsRepository` (`saveBooking`, `deleteBooking`, `saveResource`, `deleteResource`), en n'appelant `markOutboxSynced` qu'après ACK serveur vérifié et en appliquant un backoff exponentiel (`markOutboxFailed`) sur erreur.
  2. Le pull du snapshot workspace Supabase suivi d'un merge protégé contre la résurrection de tombstones et l'écrasement d'upserts Outbox encore en attente (y compris ceux en backoff).
  3. Un statut strictement fondé sur les preuves (`cloudSyncStatus` dans `TopBar` et `CloudConfigPanel`) : jamais `Synchronisé` tant qu'un événement Outbox reste `pending` ou en erreur.

**Limites restantes :** les créations/éditions complètes de tâches, articles de stock, tarifs dynamiques, factures et paiements ne sont pas encore toutes raccordées à `putWithOutbox`. Le backfill initial des établissements, groupes, ressources et réservations ne signifie pas que tous leurs CRUD sont synchronisés. La hiérarchie relationnelle distante `Hotel → Establishment → Floor → Resource` reste un écart non résolu dans `docs/DATA_CONTRACT.md` §7. Le P2P direct n'est pas implémenté ; il ne faut pas confondre le moteur Supabase avec une réplication LAN.
## Contraintes de sécurité et de cohérence

- Toutes les requêtes distantes doivent inclure le workspace ciblé ; RLS demeure la frontière de sécurité.
- Le workspace courant doit être membre du compte authentifié ; ne jamais utiliser un workspace par défaut arbitraire.
- Les droits sont attribués via `workspace_members.role`, pas via `user_metadata`.
- Les clés secrètes Supabase restent côté serveur.
- Les suppressions des entités synchronisables deviennent des tombstones.
- Les paiements et mouvements de stock sont append-only au niveau métier.
- La création/réservation de plusieurs ressources doit être atomique côté serveur.

## Validation attendue

- Pull initial ne détruit aucune modification locale en attente.
- Chaque CRUD génère exactement un événement Outbox.
- Répéter un push ne crée aucun doublon.
- Offline puis online finit par converger.
- Une suppression ne ressuscite pas après pull.
- Un conflit est signalé et traité selon la règle métier.
- Deux workspaces ne peuvent ni lire ni référencer les lignes l'un de l'autre.
- Tests SQL/RLS et tests applicatifs exécutés sur environnement de développement avant production.
