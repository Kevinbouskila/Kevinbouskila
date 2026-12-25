# Réservation automatique — Hyrox, dimanche 10h (Centre 16, Maisons-Alfort)

Plateforme : **Resamania** (`member.resamania.com/centreseize`), club `/centreseize/clubs/2020`.

Réserve la séance de **Hyrox du dimanche 10:00** (60 min, CrossBox) dès l'ouverture
des réservations, pendant Shabbat.

Le club n'ouvre la réservation que **24h avant la séance**, exprès, pour éviter que
les créneaux soient bloqués des semaines à l'avance. Pour le dimanche 10:00,
l'ouverture tombe donc le **samedi à 10:00**.

Le script calcule cet instant, attend **sans navigateur ouvert** jusqu'à trois
minutes avant, se connecte, attend le reliquat, puis tente en rafale (40 essais
espacés de 5 s) : avec seulement 12 places, les premières secondes comptent.

## État

- [x] Accès réseau à `member.resamania.com` : ouvert
- [x] Identifiants en secrets d'environnement (`C16_EMAIL`, `C16_PASSWORD`)
- [x] Connexion testée de bout en bout (parcours OAuth en deux étapes)
- [x] Sélecteurs réels figés dans `config.json`
- [x] Test à blanc concluant sur le dimanche 8 novembre 2026
- [x] Tâche planifiée du samedi 08h45 créée (attente jusqu'à l'ouverture exacte)

## Le cours visé

Aucun cours ne s'appelle « Aerox » au Centre 16. Le planning propose :

| Cours | Jour | Heure | Durée | Lieu | Places |
|---|---|---|---|---|---|
| **Hyrox** (retenu) | dimanche | 10:00 | 60 min | CrossBox | 12 |
| AéroBox | dimanche | 12:00 | 60 min | Studio Fitness | 30 |

`Hyrox` a été retenu : c'est le seul cours du dimanche à 10:00 dont le nom
ressemble à « Aerox ». Avec 12 places seulement, le créneau part vite, d'où
l'importance de réserver à la seconde où la réservation ouvre.

Autres cours du dimanche, si besoin de changer : Pilates 10:00 et 11:00,
WOD 11:00, TRX 12:00, AéroBox 12:00.

## Utilisation

```bash
# Test à blanc : trouve le cours et repère le bouton, sans cliquer
node aerox-booking/book.mjs --dry-run

# Réservation réelle du prochain dimanche
node aerox-booking/book.mjs

# Cibler une date précise (test ou rattrapage)
node aerox-booking/book.mjs --date=2026-11-08
```

Code de sortie `0` si réservé (ou déjà réservé), `1` sinon. En cas d'erreur, une
capture est écrite dans `aerox-booking/erreur.png`.

## Réglages (`config.json`)

- `courseName` / `startTime` — le cours visé (`Hyrox`, `10:00`)
- `weekday` — `0` = dimanche
- `bookingOpensHoursBefore` — `24`, la règle du club
- `maxWaitMinutes` — `150` : au-delà, le script tente tout de suite au lieu d'attendre
- `retry` — 40 tentatives espacées de 5 s, pour emporter la place dès l'ouverture
- `selectors` — sélecteurs réels relevés sur le site, à revoir si Resamania change son interface

## Le refus serveur du 7 novembre 2026

Premier passage réel : le script a trouvé le cours à 10:00:12 et cliqué 40 fois
sans effet apparent. En réalité, chaque clic envoyait bien la requête
d'inscription, et le serveur la refusait :

```
POST https://api.resamania.com/centreseize/attendees  ->  400
{"hydra:description": "api.error.attendee.no-valid-tag"}
```

Chez Resamania, le droit de réserver est porté par l'abonnement, via des « tags »
qui déterminent les activités accessibles. `no-valid-tag` signifie donc que le
compte n'a pas d'abonnement valide donnant droit au cours — rien que le script
puisse corriger. Le refus s'est reproduit sur AéroBox, donc il ne vise pas un
cours en particulier : c'est le compte. À rapprocher du bandeau permanent
« votre carte bancaire arrive bientôt à expiration ».

Le site n'affiche **aucun message** dans ce cas : l'échec était totalement muet
côté interface. Le script écoute désormais la réponse de l'API d'inscription,
s'arrête à la première tentative et remonte le motif exact.

**Un test à blanc ne peut pas détecter ça**, puisqu'il s'arrête avant le clic.
Tant que le compte ne peut pas réserver, la seule vérification valable est une
réservation réelle sur un cours réservable.

## Deux pièges rencontrés, et leur correctif

1. **`networkidle` ne retombe jamais.** La page appelle des domaines tiers
   (Payline, Google Tag Manager) que le proxy de la session refuse ; l'attente
   restait bloquée indéfiniment. Le script n'autorise donc que `*.resamania.com`
   et abandonne tout le reste immédiatement.
2. **Connexion en deux étapes.** Le bouton « Se connecter » redirige vers
   `api.resamania.com/oauth/login/centreseize`, qui demande d'abord l'email
   (`login_step_login[username]`), puis le mot de passe sur un second écran.

## Changement d'heure

L'ouverture est calculée en instant réel (séance moins 24h), pas en heure murale,
donc elle suit les bascules d'heure :

| Week-end | Séance | Ouverture |
|---|---|---|
| ordinaire | dimanche 10:00 | samedi **10:00** |
| passage à l'heure d'été (mars) | dimanche 10:00 | samedi **09:00** |
| passage à l'heure d'hiver (octobre) | dimanche 10:00 | samedi **11:00** |

La tâche planifiée se déclenche à **08:45**, soit avant la plus précoce des trois
ouvertures possibles, et le script attend l'instant exact : 15 min d'attente au
passage à l'heure d'été, 75 min en semaine ordinaire, 135 min au passage à
l'heure d'hiver — toutes sous la limite de 150 min. L'attente ne mobilise rien :
le navigateur n'est lancé que trois minutes avant l'ouverture.

**Aucune intervention manuelle n'est donc nécessaire, y compris les week-ends de
changement d'heure.**

## Limite connue

Le dimanche **1er novembre 2026 est férié et n'a aucun cours** au planning. La
première exécution, le samedi 31 octobre, ne trouvera donc rien et se terminera
en échec : c'est normal. La première vraie réservation aura lieu le samedi
7 novembre pour le dimanche 8.

## Fichiers à ne jamais committer

`session.json`, `recon-out/`, `erreur.png` — voir `.gitignore`.

## L'heure d'ouverture des réservations est inconnue — et on ne la devine pas

La règle des 24h avant est fausse. Preuves accumulées :

- **28 novembre, 10:00** (24h avant la séance) : `POST /attendees` → HTTP 400,
  `api.error.attendee.anticipation` (« trop tôt »). Les 12 places étaient encore
  toutes libres, donc la fenêtre n'avait pas ouvert avant samedi 10:00.
  Plus tard ce samedi-là, le créneau était complet : la fenêtre ouvre donc
  quelque part après 10:00 le samedi, et les places partent vite.
- **4 décembre, 15:57** (42h avant) : même refus, deux fois de suite.

Le club n'a jamais confirmé l'heure réelle. Plutôt que de parier sur une valeur
(un correctif du 28 novembre supposait 23h — jamais vérifié, et jamais poussé),
le script **sonde** :

- `bookingOpensHoursBefore: null` → aucune attente, tentative immédiate.
- Un refus `anticipation` ne coupe pas la boucle : il ne veut dire que
  « pas encore ouvert ». Les refus de droit d'accès (`no-valid-tag`) et un
  créneau complet, eux, restent définitifs.
- 70 tentatives espacées de 55 s ≈ 64 min de sondage par exécution, et la tâche
  planifiée se déclenche **toutes les heures le samedi de 08:45 à 22:45** :
  la couverture est continue, à la minute près, sans qu'aucun processus n'ait à
  survivre quinze heures dans un conteneur éphémère.

Ce qui rendrait la réservation fiable à coup sûr : demander au Centre 16 à
partir de quelle heure la réservation ouvre. Avec 12 places et une heure
d'ouverture inconnue, le sondage maximise les chances mais ne les garantit pas.

## Ce qui ne tourne PAS sur le Mac de Kevin

Rien. Tout s'exécute dans un conteneur cloud Anthropic, déclenché par une tâche
planifiée côté serveur. L'état du Mac (éteint, en veille, débranché) n'a jamais
eu le moindre effet sur ces réservations.

## Un cours absent du planning n'est pas une panne

Le 25 décembre 2026, la cible du dimanche 27 revenait « introuvable ». Vérification
faite sur le planning complet : **le club ne programme rien les 26 et 27 décembre**
(le planning saute du mercredi 30 décembre au samedi 2 janvier). Le cours n'existait
tout simplement pas.

Les séances étant publiées des semaines à l'avance, un cours absent au début d'une
journée n'y apparaîtra pas en cours de route. Le script s'arrête donc après
5 vérifications infructueuses avec le statut `absent du planning`, au lieu
d'enchaîner 70 tentatives pendant des heures.

Créneau Hyrox dimanche 10:00 confirmé présent les 3 et 10 janvier 2027.
