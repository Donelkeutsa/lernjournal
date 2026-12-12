# Semaine 2 — semaine du 7 décembre 2026

> Tâches réalisées **avec une semaine d'avance**, du 30 novembre au 6 décembre, sur recommandation de mon cousin.

## ✅ Ce que j'ai réussi

| Tâche | Résultat | Preuve |
|---|---|---|
| Clean Architecture | Backend ExamIA restructuré en couches domaine / services / infrastructure / interface, sans changer l'API utilisée par l'application mobile | [PR #1](https://github.com/Donelkeutsa/ExamIA/pull/1) |
| Tests | 40 tests pytest (5 demandés), couverture de 81 % avec un seuil minimal de 70 % imposé | [PR #2](https://github.com/Donelkeutsa/ExamIA/pull/2) |
| CI/CD | GitHub Actions : linter ruff, tests et couverture à chaque push et pull request, badge dans le README | [PR #3](https://github.com/Donelkeutsa/ExamIA/pull/3) |
| Allemand | Page manuscrite : nombres, jours de la semaine, heure | [Photo](https://github.com/Donelkeutsa/lernjournal/blob/main/preuves/semaine-02/zahlen-tage-uhrzeit.jpg) |

## ❌ Ce qui n'a pas été fait

**Algorithmes (France-IOI)** : les 3 exercices de niveau 2 et la publication des solutions n'ont pas été réalisés. J'ai donné la priorité au refactoring, aux tests et à la CI d'ExamIA, qui dépendaient les uns des autres. Avec la tâche de la semaine 1, cela fait 6 exercices à rattraper.

## 😓 Ce qui était difficile

- **Restructurer sans régression** : séparer la logique métier de Django, de l'API REST et du fournisseur d'IA tout en gardant exactement le même comportement. J'ai validé chaque module en comparant l'ancien et le nouveau code sur les mêmes scénarios (résultats, chat, authentification, prompts).
- **Inverser les dépendances** : définir des ports (`FournisseurIA`, `EnvoyeurEmail`) dans le domaine pour que la logique métier ne dépende plus de Gemini ni de l'envoi d'e-mails.
- **Rendre le code testable** : isoler les tests de l'IA et de PostgreSQL grâce à un faux fournisseur injecté et à une base SQLite en mémoire, et empêcher la configuration locale (`.env`) d'influencer les résultats.
- **Reproduire l'environnement sur une machine neuve** : la CI a révélé une dépendance absente de `requirements.txt` qui aurait fait échouer un déploiement.
- **Gérer des pull requests empilées** (#1 → #2 → #3) : chaque branche part de la précédente, l'ordre de fusion compte.

## 📚 Ce que j'ai appris

- Le rôle des **ports** en Clean Architecture : remplacer un fournisseur d'IA ou un service d'e-mail sans toucher à la logique métier.
- Écrire des tests **isolés et reproductibles** (fixtures, monkeypatch, paramètres de test dédiés) et mesurer la couverture.
- L'intérêt d'une **CI** : elle détecte ce qui fonctionne « par hasard » sur mon PC.

## 🎯 Prévu la semaine prochaine

Toujours avec une semaine d'avance : **tâches de la semaine 3** (semaine du 14 décembre).

- ExamIA : écrire un **Dockerfile** (l'appli démarre avec `docker run`)
- ExamIA : **docker-compose** avec l'appli et la base PostgreSQL
- **Mettre ExamIA en ligne** (par ex. Render) avec Docker, lien public dans le README
- **Algorithmes** : rattraper le compte France-IOI, le dépôt « algorithmen » et les exercices de niveau 2 en retard

## 🇩🇪 Allemand

- Heures cette semaine : **25 h**
- Nombres, jours de la semaine et heure ; ordre des mots (le verbe en 2e position)
