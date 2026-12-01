# Jarvis, l'application

Lanceur installable (application web progressive) du portail famille Rabyi Al Kalb.

- **Aucune donnée dans ce dépôt.** Il est public uniquement pour être publié gratuitement par GitHub Pages. Le portail reste privé : il demande le compte Google de Sammy ou de Nadia, puis le code secret. Le code du portail vit dans le dépôt privé `portail-famille`.
- **En ligne :** l'application affiche le portail Google (Apps Script) en plein écran, avec l'icône Jarvis.
- **Hors ligne :** l'application s'ouvre quand même (fichiers gardés par `sw.js`). Après le code secret, vérifié sur le téléphone par une empreinte lente (PBKDF2), elle montre la dernière copie de la liste de courses, des urgences et des affaires. Les achats et ajouts faits hors ligne sont envoyés au portail au retour du réseau.
- **Raccourcis :** `?p=courses`, `?p=cuisine`, `?p=recherche` (et les autres liens directs du portail). Appui long sur l'icône (Android) : Courses, Cuisine, Chercher.
- **Version de test :** tant que `MODE_TEST` vaut `true` dans `index.html`, l'application ouvre le déploiement de test séparé (`EXEC_TEST`, bouton « deploiement test » du dépôt portail-famille) avec la page de test. Le déploiement en service (version 11 au 27/11/2026) n'autorise pas encore l'affichage dans l'application : il le fera dès la mise en service. À ce moment, passer `MODE_TEST` à `false` et changer `VERSION` dans `sw.js`.

## Échanges avec le portail

Le portail envoie au lanceur (origine `https://sammyr1231-alt.github.io` seulement) : `jarvis-pret`, `jarvis-snap` (suivi, carte, courses), `jarvis-qui`, `jarvis-pin` au déverrouillage. Le lanceur accepte seulement les messages des pages `*.script.googleusercontent.com` et renvoie la file d'attente (`jarvis-file`).

## Plus tard

Le même lanceur passera tel quel sur le serveur Unraid de la maison : il suffira de changer l'adresse `EXEC`.

## Journal

- 27/11/2026 (vers 15 h 35) : mise en service, accord de Sammy. `MODE_TEST` à `false` : l'application ouvre le portail en service (version 13, qui autorise l'affichage dans l'application). Ajouter `?v=test` à l'adresse pour ouvrir la page de test.
- 27/11/2026 (vers 14 h 30) : publié sur https://sammyr1231-alt.github.io/jarvis-app/ . Vérifié dans le Chrome de Sammy : le portail de test s'affiche dans l'application et répond au lanceur.
- 27/11/2026 : création. Icône orbe Jarvis, manifeste avec raccourcis, service de travail hors ligne, mode hors ligne (courses, à l'œil, affaires).


## 29/11/2026

Onglet « Appeler » en mode hors ligne : numéros de la famille et contacts utiles, lus dans la dernière copie du tableau « 00_Personnes et contacts (famille) » envoyée par le portail. Le filtre de la vue de Nadia utilise les prénoms de ce tableau au lieu d'une liste écrite dans le code. Cache du lanceur passé à la version jarvis-2026-11-29-1.


## 01/12/2026

Onglet « Affaires » hors ligne : voyants de la carte Jarvis (pastille rouge, orange, verte et raison), affaires de la maison Hellestraat 27 en tête, puis les autres, rouge d'abord. Nécessite la carte avec les voyants (branche synoptique ou salle-maison du portail). Cache du lanceur passé à la version jarvis-2026-12-01-1. Branche affaires-maison, à fusionner à la mise en service du portail.
