# Bilan final — TaskLab Groupe 1

**Projet :** application web de gestion de tâches réalisée avec Django 5.2 dans le cadre du TP fil rouge de Génie Logiciel (TWIN2, ESATIC).

**Dépôt :** [TaskLab-Django-Groupe1](https://github.com/grayhawk225-pixel/TaskLab-Django-Groupe1)

## 1. Travail accompli

TaskLab permet de créer, consulter, modifier et supprimer des tâches. Chaque tâche possède un titre, une description, un statut, une priorité et une date de création. Le groupe a ajouté le filtrage de la liste par statut : `A_FAIRE`, `EN_COURS` ou `TERMINEE`.

| TP | Réalisations |
|---|---|
| **TP1 — Modèle et CRUD** | Le modèle `Tache`, les migrations, les vues CRUD et l’interface sont intégrés dans `main` (PR #6, #8, #10 et #12). |
| **TP2 — Tests** | La PR #11 ajoute les tests du modèle et des opérations de formulaire, de création et de suppression. |
| **TP3 — Configuration et documentation** | La PR #13 documente l’architecture et l’installation, puis exclut `.env`, `.venv` et `db.sqlite3` de Git. |
| **TP4 — Formulaire, filtre et non-régression** | Les PR #14 et #15 ajoutent le filtre et la validation du titre; la PR #16 intègre les tests de filtre et de non-régression. L’issue #9 est fermée après le correctif du titre. |
| **TP5 — Bilan** | La PR #18 ajoute ce bilan, le lien Trello et la documentation du filtre et des versions. La présente mise à jour corrige le bilan selon les éléments demandés dans le sujet. |

Les contributions des six membres sont les suivantes :

| Membre | Contributions principales |
|---|---|
| **Moïse** | Modèle et migration (#6); tags et releases. |
| **Éloge** | Formulaire et validation du titre (#15); review de la PR filtre #14. |
| **Christ-Evrard** | Vues CRUD (#12) et filtre par statut (#14). |
| **Mohamed Dia** | Interface (#8, #10) et liens de filtre; issue anomalie #9. |
| **Jean-Loïs** | README (#7), tests TP2 (#11), review de la PR modèle #6 et tests TP4 (#16). |
| **David Yapi** | README de configuration (#13), documentation du filtre et des versions, bilan final et lien Trello (#18). |

La version **`v1.0.0`** marque la première base stable du projet; **`v1.1.0`** inclut le filtre par statut, la validation du titre dans `TacheForm` et les tests associés. La CI a été verte sur les changements TP4; la suite compte huit tests après la PR #16. Les PR #6, #7 et #14 ont des approbations visibles dans l’historique du dépôt principal. La PR #11 ne montre pas de review dans ce dépôt.

**Tableau Trello du groupe :** [TaskLab Django — Groupe 1](https://trello.com/b/xAtuJOv8)

## 2. Écart entre l’effectif annoncé et l’équipe réelle

Le sujet annonce une équipe de **cinq personnes**, alors que le groupe ayant contribué au dépôt compte **six membres** : Moïse, Éloge, Christ-Evrard, Mohamed Dia, Jean-Loïs et David Yapi. Le bilan présente les contributions des six membres afin que le travail réalisé par chacun soit visible. Cet écart d’effectif est à signaler dans le rendu et ne modifie pas les réalisations techniques du dépôt.

## 3. Incidents rencontrés et résolus

- **Migration initiale :** la mise en place du schéma de la base a nécessité une reprise des migrations pour aligner la base avec le modèle `Tache`. Les fichiers `0001_initial.py` et `0002_alter_tache_options.py` sont présents; la PR #6 consigne la vérification de `python manage.py migrate` et l’application de `0002_alter_tache_options`.
- **Renommage et organisation des branches de documentation :** le bilan avait été préparé sur une branche distincte alors que la branche de travail à conserver était `david-yapi-documentation`. Les changements ont été regroupés dans cette branche existante sans doublons; la branche secondaire `david-yapi-bilan-final` a été supprimée. La correction du présent bilan continue sur `david-yapi-documentation`.

Un point de version reste à prendre en compte : le tag `v1.0.0` pointe sur `69d5fae`, antérieur à la fusion de la documentation de configuration de la PR #13 (`f056656`). Le bilan le signale; le tag historique n’a pas été déplacé.

## 4. Améliorations futures envisagées

- Aligner, lors d’une prochaine publication, le contenu annoncé par les notes de version avec les commits réellement inclus dans le tag.
- Étendre les tests aux cas limites du filtre et de la validation, puis suivre leur couverture dans la CI.
- Continuer à mettre à jour les cartes Trello et les issues au fil des revues et des fusions pour garder le suivi du travail synchronisé avec le dépôt.
- Compléter progressivement la documentation utilisateur et technique à mesure que l’application évolue.
