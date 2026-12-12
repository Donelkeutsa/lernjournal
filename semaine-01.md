# Semaine 1 — semaine du 30 novembre 2026

## ✅ Ce que j'ai réussi

| Tâche | Résultat | Preuve |
|---|---|---|
| Publication des projets | 4 dépôts publics avec README, captures et instructions d'installation | [ExamIA](https://github.com/Donelkeutsa/ExamIA) · [examia_app](https://github.com/Donelkeutsa/examia_app) · [afrikanskulture](https://github.com/Donelkeutsa/afrikanskulture) · [gestion-enseignants](https://github.com/Donelkeutsa/gestion-enseignants) |
| Sécurité | Clés révoquées, secrets retirés du code et de tout l'historique Git, hook gitleaks qui bloque les commits contenant un secret | [Commit du hook](https://github.com/Donelkeutsa/ExamIA/commit/d0d764545ffab9c087327e7c3b7c7fc0bcd21425) |
| Allemand | Page manuscrite de présentation (phrases simples pour se présenter) | [Photo](https://github.com/Donelkeutsa/lernjournal/blob/main/preuves/semaine-01/vorstellung.jpg) |
| Organisation agile | Tableau Kanban GitHub Projects : 40 issues, 8 sprints | Tableau « Plan 8 semaines » |

## ❌ Ce qui n'a pas été fait

**Algorithmes (France-IOI)** : compte France-IOI, dépôt « algorithmen » et 3 exercices de niveau 2 non réalisés. J'ai donné la priorité à la sécurité et à la publication des projets. Tâche à rattraper.

## 😓 Ce qui était difficile

- **Réécrire l'historique Git** : un secret supprimé du code reste visible dans les anciens commits. Il a fallu nettoyer tout l'historique avec `git filter-repo`, puis republier la branche par un push forcé sans perdre de travail.
- **Empêcher la récidive** : mettre en place un hook pre-commit gitleaks qui bloque tout commit contenant un secret ; la compilation de l'outil échouait faute de connexion stable, j'ai utilisé le binaire précompilé avec un hook local.
- **Configuration par variables d'environnement** : sortir clés et mots de passe de `settings.py` vers un `.env` ignoré par Git, en gérant l'ordre de chargement de la configuration Django.

## 📚 Ce que j'ai appris

- Pourquoi un secret publié doit d'abord être **révoqué** : le nettoyage de l'historique ne suffit pas.
- Organiser un projet en **sprints** sur un tableau Kanban.

## 🎯 Prévu la semaine prochaine

Avec une semaine d'avance : **tâches de la semaine 2** (semaine du 7 décembre).

- ExamIA : **restructurer le code**, séparer la logique métier de l'interface, dossiers propres
- ExamIA : ajouter **pytest** et écrire au moins 5 tests unitaires
- ExamIA : **intégration continue** avec GitHub Actions, tests à chaque push et badge dans le README
- **Algorithmes** : rattraper le compte France-IOI et le dépôt « algorithmen », résoudre 3 exercices de niveau 2 et publier les solutions

## 🇩🇪 Allemand

- Heures cette semaine : **25 h**
