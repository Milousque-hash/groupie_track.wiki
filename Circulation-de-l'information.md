# Circulation de l'information — Groupie Tracker

Cette page décrit comment l'information circule dans l'équipe pendant ce TP : qui produit quoi,
qui relit, et où chaque type de contenu est stocké.

## Équipe et rôles

| Membre | Rôle | Responsabilités |
|---|---|---|
| Scoobisquit (chef de projet) | Développeur principal | Écrit le code, ouvre les issues et PR, rédige le README et les ADR |
| milousque1 | Reviewer documentation | Relit les PR liées au README / ADR / Wiki |
| milousque2 | Reviewer code | Relit les PR liées aux corrections de bug / fonctionnalités |

> Équipe simulée pour les besoins du TP : un seul contributeur réel (Scoobisquit), les reviews
> croisées sont documentées comme si elles provenaient de `milousque1` / `milousque2`.

## Qui produit quoi

- **Code** : Scoobisquit, sur des branches dédiées (jamais directement sur `main`).
- **Issues** (bugs, manques de doc, améliorations) : ouvertes par Scoobisquit, assignées à un
  membre de l'équipe (réel ou simulé).
- **Documentation** (README, ADR, CONTRIBUTING) : rédigée par Scoobisquit, relue via PR.
- **Décisions techniques** : tracées sous forme d'ADR dans `docs/adr/`, et non dans des messages
  volatiles (chat, oral).

## Qui review

- Toute Pull Request doit recevoir au moins une review (Approve ou Request changes) avant merge,
  par un membre différent de l'auteur.
- La review porte sur la lisibilité, la clarté du message/diff, et les risques éventuels — pas
  seulement "ça compile".

## Où est stocké quoi

| Type d'information | Emplacement |
|---|---|
| Code source | Dépôt Git (fork `Milousque-hash/groupie_track`), branche `main` protégée |
| Suivi des bugs / tâches | Onglet **Issues** du fork |
| Documentation d'usage | `README.md` à la racine |
| Décisions d'architecture | `docs/adr/` (un fichier par décision) |
| Workflow d'équipe | `CONTRIBUTING.md` (ajouté à l'atelier 3) |
| Contexte de collaboration | Cette page Wiki |

## Convention de nommage des branches

- `fix/...` — correction de bug
- `docs/...` — documentation (README, ADR, Wiki)
- `feat/...` — nouvelle fonctionnalité / amélioration