# INDEX — KOOMY CTO Memory

> Source de vérité CTO. Dernière synchronisation : 2026-01-28

---

## Structure des dossiers

| Dossier | Rôle | Fichiers clés |
|---------|------|---------------|
| `docs/contracts/` | Vision produit, contrats, capabilities | `capabilities_inventory__SPEC.md`, `plan_limits__SPEC.md`, `enterprise_accounts__SPEC.md` |
| `docs/database/` | Schémas SQL, migrations, patches | `patch_step0_create_base_tables.sql`, `prod_v2_schema_patch__MIGRATION.sql` |
| `docs/infra/` | Architecture, Railway, environnements | `architecture__SPEC.md`, `deployment__PLAN.md` |
| `docs/auth_identity/` | Authentification Firebase-only | `CONTRAT_IDENTITE_ONBOARDING_2026-01.md`, `RAPPORT_FINAL_FIREBASE_ONLY.md` |
| `docs/api/` | Spécifications API | *(à compléter)* |
| `docs/ui/` | UI, onboarding, design system | `design_system_v1__SPEC.md` |
| `docs/reports/` | Rapports CTO et diagnostics | Rapports 2026-01-26, 2026-01-27 |
| `docs/audits/` | Audits techniques | Security, payments, auth audits |
| `docs/decisions/` | Décisions structurantes | *(à compléter)* |
| `docs/misc/` | Divers | *(réservé)* |

---

## Fichiers prioritaires à lire

### 1. Base de données (`docs/database/`)

| Fichier | Description |
|---------|-------------|
| `patch_step0_create_base_tables.sql` | Création des 20+ tables de base |
| `patch_step1_enums.sql` | 43 enums requis |
| `patch_step2_communities_columns.sql` | Colonnes communities |
| `patch_step3_users_accounts.sql` | Tables users/accounts |
| `patch_step4_other_tables.sql` | Tables additionnelles |
| `patch_step5_indexes.sql` | Index de performance |
| `prod_v2_schema_patch__MIGRATION.sql` | Patch complet consolidé |
| `prod_v2_schema_expected_from_code__REPORT.md` | Tables/colonnes attendues |

### 2. Authentification (`docs/auth_identity/`)

| Fichier | Description |
|---------|-------------|
| `CONTRAT_IDENTITE_ONBOARDING_2026-01.md` | Contrat identité officiel |
| `RAPPORT_FINAL_FIREBASE_ONLY.md` | Preuve migration Firebase-only |
| `auth_flows.md` | Flux d'authentification |
| `legacy_rejection.md` | Rejet auth legacy |
| `rbac.md` | Rôles et permissions |

### 3. Contrats produit (`docs/contracts/`)

| Fichier | Description |
|---------|-------------|
| `capabilities_inventory__SPEC.md` | Inventaire des capacités par plan |
| `plan_limits__SPEC.md` | Limites par plan |
| `enterprise_accounts__SPEC.md` | Comptes entreprise |
| `contract_p_fin_1_subscription_state_machine.md` | Machine à états abonnements |

### 4. Infrastructure (`docs/infra/`)

| Fichier | Description |
|---------|-------------|
| `architecture__SPEC.md` | Architecture globale |
| `technical_documentation_v2__SPEC.md` | Documentation technique V2 |
| `deployment__PLAN.md` | Plan de déploiement |
| `railway_env_vars__PROCEDURE.md` | Variables d'environnement Railway |

---

## Statistiques

- **Total fichiers copiés** : 82
- **Date de génération** : 2026-01-28
- **Dossiers sources scannés** : `docs/`, `docs/_daily/`, `docs/proofs/`

---

*Ce dossier ne doit JAMAIS être supprimé.*
