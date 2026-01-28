# KOOMY — CTO Memory (Mémoire Longue)

## Rôle du dossier

Ce dossier constitue la **source de vérité persistante** du rôle CTO.
Il centralise tous les documents structurants du projet KOOMY :

- Contrats produit et business
- Schémas et migrations base de données
- Architecture infrastructure
- Authentification et identité
- Audits et rapports techniques

## Utilisation

### Analyse CTO

Toute analyse technique doit s'appuyer **en priorité** sur les fichiers de ce dossier.
En cas de contradiction entre le code et ces documents, une alerte explicite doit être émise.

### Priorité des sources

1. `docs/contracts/` — Vision produit, capabilities, contrats
2. `docs/database/` — Schémas SQL, migrations, patches
3. `docs/auth_identity/` — Firebase-only, rôles, identité
4. `docs/infra/` — Architecture, Railway, environnements

### Fichiers critiques

| Domaine | Fichier prioritaire |
|---------|---------------------|
| Database | `patch_step0_create_base_tables.sql`, `prod_v2_schema_patch__MIGRATION.sql` |
| Auth | `CONTRAT_IDENTITE_ONBOARDING_2026-01.md`, `RAPPORT_FINAL_FIREBASE_ONLY.md` |
| Produit | `capabilities_inventory__SPEC.md`, `plan_limits__SPEC.md` |

## Règles

- ❌ Ne jamais supprimer ce dossier
- ❌ Ne jamais modifier les fichiers copiés directement
- ✅ Mettre à jour via copie depuis les sources originales
- ✅ Documenter toute divergence détectée

## Invariants système

1. **Authentification** : Firebase-only (communautés standard), Legacy (White-Label)
2. **Database** : `shared/schema.ts` est la source de vérité Drizzle ORM
3. **Multi-tenant** : Isolation par `community_id` obligatoire
4. **Environnements** : sandbox (Replit) / prod (Railway) / prod_v2 (Railway nouveau)

---

*Généré le 2026-01-28*
# cto-koomy
