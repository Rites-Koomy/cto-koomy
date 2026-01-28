# CTO Memory Doctrine

## Objectif

Ce dossier `/docs_cto_memory/` constitue la **mémoire longue persistante du CTO**.
Il sert de source de vérité pour toute analyse technique, décision architecturale ou validation de conformité.

## Règles d'utilisation

### 1. Priorité des sources

Toute analyse CTO doit s'appuyer **en priorité** sur les fichiers de ce dossier :

1. **Documents contractuels** (`01_product_context/`) - Vision produit, capabilities, limites plans
2. **Architecture** (`02_architecture_infra/`) - Décisions infra, environnements
3. **Base de données** (`03_database/`) - Schémas, migrations, patches SQL
4. **Authentification** (`04_auth_identity/`) - Contrat Firebase-only, preuves migration

### 2. Gestion des contradictions

En cas de contradiction entre le code et ces documents :
- **ALERTE EXPLICITE** obligatoire
- Ne pas improviser sans document source
- Documenter la divergence détectée
- Proposer une résolution avec justification

### 3. Mise à jour

- Ce dossier est en **lecture seule** pour les opérations automatiques
- Toute mise à jour doit être une **copie** depuis les sources originales
- Pas de modification directe des fichiers copiés
- Historisation via la structure `_daily/` du dossier `docs/`

### 4. Fichiers critiques

| Dossier | Fichiers prioritaires |
|---------|----------------------|
| 03_database | `prod_v2_schema_patch__MIGRATION.sql`, `prod_v2_schema_expected_from_code__REPORT.md` |
| 04_auth_identity | `CONTRAT_IDENTITE_ONBOARDING_2026-01.md`, `RAPPORT_FINAL_FIREBASE_ONLY.md` |
| 01_product_context | `capabilities_inventory__SPEC.md`, `plan_limits__SPEC.md` |

## Invariants système

1. **Authentification** : Firebase-only pour communautés standard, Legacy pour White-Label
2. **Base de données** : `shared/schema.ts` est la source de vérité Drizzle
3. **Multi-tenant** : Isolation par `community_id` obligatoire sur toutes les tables métier
4. **Environnements** : sandbox (Replit) / prod (Railway) / prod_v2 (Railway nouveau)

## Interdictions

- ❌ Improviser une migration sans document source
- ❌ Modifier le schéma DB sans patch SQL documenté
- ❌ Changer l'architecture auth sans mise à jour du contrat identité
- ❌ Supprimer des fichiers de ce dossier

---

*Dernière mise à jour : 2026-01-28*
