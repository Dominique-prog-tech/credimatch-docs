---
description: "L'API publique de CrediMatch : demander un pré-scoring par banque pour un dossier, depuis votre propre logiciel."
---

# API pour d'autres logiciels

Avec l'API de CrediMatch, votre propre logiciel, par exemple un progiciel pour courtiers en crédit, demande un pré-scoring
par banque pour un dossier. Vous recevez par banque le résultat, avec pour chaque règle la raison sous forme de code et de
phrase en néerlandais et en français.

!!! info "Ce que CrediMatch conserve"
    **Rien** de ce que vous envoyez pour un calcul : le dossier entre, le résultat sort. Le journal ne conserve non plus
    aucune valeur du dossier, seulement qui a demandé, pour quel bureau, quelles banques et quel résultat.

!!! warning "Un pré-scoring est une indication"
    CrediMatch confronte un dossier aux règles publiées d'une banque. La banque décide toujours elle-même.

## Accès

- **Une clé** se demande auprès d'ADM. Vous la transmettez dans l'en-tête `X-Api-Key` de chaque appel. Nous ne conservons
  qu'une empreinte de la clé : une clé perdue ne peut pas être retrouvée ; nous la révoquons et en émettons une nouvelle.
- **Vos clients** : chacun de vos clients a chez vous sa propre référence (`klantRef`). ADM la lie une fois à un client
  dans CrediMatch.
- **La limite** est de 60 appels par minute et par clé.
- **La description complète**, lisible par l'humain et la machine, se trouve dans l'application sur `/scalar` (et en
  OpenAPI sur `/openapi/v1.json`).

## Les appels

| Appel | Ce qu'il fait |
|---|---|
| `PUT /api/v1/klanten/{klantRef}/kantoren/{kantoorRef}` | Inscrit un bureau de votre client, ou le met à jour. Le même appel deux fois donne le même bureau. |
| `POST /api/v1/prescoring` | Confronte un dossier d'un bureau inscrit à une ou plusieurs banques. |
| `GET /api/v1/banken` | Les banques avec leurs règles en vigueur, leur date de vérification et leurs variantes. |
| `GET /api/v1/woordenlijst` | Toutes les données d'un dossier : code, type, niveau, libellé en NL et en FR, et valeurs autorisées. |
| `PUT /api/v1/klanten/{klantRef}/kantoren/{kantoorRef}/dossiers/{dossierRef}` | Enregistre un dossier dans CrediMatch, ou le met à jour. **S'ouvre client par client** (voir ci-dessous). |
| `GET` à la même adresse | Le dossier enregistré, avec les simulations faites dans CrediMatch. **S'ouvre client par client.** |
| `DELETE` à la même adresse | Met le dossier dans la corbeille de CrediMatch. |
| `GET /api/v1/klanten/{klantRef}/kantoren/{kantoorRef}/dossiers` | Vos dossiers sous ce bureau, page par page, avec ce qui a changé depuis un moment donné. |
| `POST …/dossiers/{dossierRef}/simulaties` | Calcule un pré-scoring sur le dossier enregistré et l'enregistre comme simulation, par banque. |
| `GET …/dossiers/{dossierRef}/simulaties` | Les simulations du dossier. |
| `GET …/dossiers/{dossierRef}/documenten` | Les documents du dossier, sans leur contenu. |
| `GET …/dossiers/{dossierRef}/documenten/{id}` | Le contenu d'un document. |
| `POST …/dossiers/{dossierRef}/documenten` | Ajoute un document au dossier. |
| `DELETE …/dossiers/{dossierRef}/documenten/{id}` | Retire un document que vous avez ajouté vous-même. |

Tous les appels sur un dossier **s'ouvrent client par client** (voir [Enregistrer un dossier](#enregistrer-un-dossier)).

### Inscrire un bureau

Un bureau ne calcule qu'après son inscription. Faites-la par exemple lorsque votre client active CrediMatch.

```http
PUT /api/v1/klanten/hw-001/kantoren/kantoor-7
X-Api-Key: votre-clé
Content-Type: application/json

{ "naam": "Bureau Anvers" }
```

Vous recevez `201` pour un nouveau bureau et `200` s'il existait déjà.

### Demander un pré-scoring

```http
POST /api/v1/prescoring
X-Api-Key: votre-clé
Content-Type: application/json

{
  "klantRef": "hw-001",
  "kantoorRef": "kantoor-7",
  "toetsdatum": "2026-11-02",
  "banken": [ { "bank": "Elantis", "variant": "standaard" } ],
  "dossier": {
    "dossier":       { "doel": "aankoop", "looptijd_jaren": 25, "rentevoet": 0.035 },
    "kredietnemers": [ { "geboortedatum": "1992-03-14", "netto_maandinkomen": 2600 } ],
    "panden":        [ { "aankoopprijs": 360000, "epc": 210 } ],
    "schijven":      [ { "schijfbedrag": 300000 } ],
    "lasten":        []
  }
}
```

- Les codes du dossier sont celles de `GET /api/v1/woordenlijst`.
- **Une valeur doit être exacte.** Pour une donnée avec `waarden`, l'API n'accepte que ces valeurs. Avec `formaat: landcode`, c'est un code pays en majuscules, comme `BE`. `Bediende` ou `be` donne un `400`, aussi à l'enregistrement d'un dossier. Si aucune valeur ne convient, omettez la donnée.
- **Un nombre ou une date impossible donne un `400` :** un nombre négatif (sauf pour `epc`), une durée en dehors de 1 à 40 ans, une date de naissance dans le futur, un taux de `3.5` au lieu de `0.035`. La liste des problèmes indique où, par exemple `lasten[0].maandlast`. Cela vaut aussi pour l'enregistrement d'un dossier.
- **Le premier bien de `panden` est le bien que le crédit finance.** Si vous envoyez un autre bien lors d'un achat, indiquez pour ce bien avec `mee_aangekocht` si le client l'achète en même temps (`true`) ou s'il le possède déjà et le donne en garantie (`false`). Sans cette réponse, le résultat est *niet volledig getoetst*.
- **Un taux et une part sont des fractions :** `0.035` vaut 3,5 %.
- Si un prêteur ne figure pas parmi les `waarden`, envoyez `andere`.
- **Une donnée que vous ne connaissez pas, vous l'omettez.** Ce n'est pas une erreur : la banque reçoit alors le résultat
  *niet volledig getoetst* (pas entièrement vérifié), avec la raison.
- Sans `toetsdatum`, CrediMatch vérifie à la date du jour. Sans `banken`, il vérifie auprès de toutes les banques que votre
  client a activées.
- **Chez Record, une `rentevoet` propre avec un taux variable demande aussi la formule** (`tarief.formule` dans la demande). Sans formule, cette banque donne *niet volledig getoetst* (pas entièrement vérifié), avec une raison portant le code `formule` : le contrôle du minimum vital en dépend.
- **Une `rentevoet` dans le dossier l'emporte, pour chaque banque.** Si vous l'omettez, chaque banque calcule avec le taux de son propre tarif
  en vigueur à la date de test.
- Par banque, vous pouvez choisir avec `tarief` une `formule`, les `voorwaardenUit` que vous désactivez, et un palier `commercieel`. Les codes
  figurent dans la réponse, sous `formules`, `voorwaarden` et `commercieel`.
- **Une durée peut être une partie d'année :** `17.5` correspond à 210 mois. Les banques publient en années entières ; un résultat positif devient donc alors une appréciation humaine. Si la durée ne compte pas un nombre entier de mois, comme `17.3`, le dossier n'est pas entièrement vérifié. `looptijdJaren` dans une réponse peut donc aussi être un nombre décimal.
- **Une tranche peut tout ce que le dossier peut :** `schijf_looptijd_jaren`, `schijf_rentetype`, `schijf_aflossing`, `schijf_rentevoet` et `schijf_maximale_rentevoet`. Vide signifie : comme dans le dossier. Par tranche, vous choisissez la formule avec `tarief.formulesPerSchijf`, dans l'ordre des tranches ; `null` à une place équivaut à ce que dit `formule`, ou à ce qui correspond au type de taux.

### La réponse

Par banque :

| Champ | Ce que c'est |
|---|---|
| `oordeel` | `positief`, `positief onder voorwaarden`, `menselijk oordeel`, `niet volledig getoetst` ou `weigering` |
| `regelsVanHetOordeel` | les règles qui déterminent le résultat |
| `regels` | chaque règle, avec son `stand` (p. ex. `voldaan`, `overtreden`, `onbekend`), son `niveau`, les `redenen` sous forme de code, et la phrase dans `spoorNl` et `spoorFr` |
| `kerncijfers` | les chiffres calculés par la banque, comme le taux d'endettement et la quotité |
| `regelversie` et `nagekekenTot` | la version des règles utilisée, et leur date de vérification |
| `tarief` | le taux de cette banque, avec sa composition et la mensualité (voir ci-dessous) |

S'y ajoutent les **versions** (le moteur et les paramètres de votre client), les banques que votre client a **désactivées**,
et l'**entrée** telle que CrediMatch l'a lue, pour que vous puissiez relire un résultat plus tard. Décidez toujours sur les
codes ; les phrases servent à l'affichage.

### Le bloc tarief

Les chiffres de cet exemple sont inventés. Un taux est une fraction : 0,0352 correspond à 3,52 %.

```json
"tarief": {
  "bron": "tarief",
  "versie": "Fictief",
  "rentevoet": 0.0352,
  "maximaleRentevoet": null,
  "rentetype": "vast",
  "eersteMaandlast": { "waarde": 1496.16, "redenen": [] },
  "maximaleMaandlast": null,
  "volgensTarief": { "formule": "vast", "looptijdJaren": 25, "basisrente": 0.0360, "rentevoet": 0.0352, "zonderVoorwaarden": 0.0357, "opbouw": [] },
  "formule": "vast",
  "formules": [],
  "voorwaarden": [],
  "commercieel": null,
  "dossierkosten": null,
  "meldingen": [],
  "probleem": null
}
```

- **`bron` est le code sur lequel décider :** `tarief`, `eigen_rentevoet` (il figurait dans le dossier et l'emporte ; `volgensTarief` figure alors à titre
  d'information) ou `geen` (il manque le taux à la vérification, et `probleem` dit pourquoi).
- `rentevoet`, `maximaleRentevoet` et `rentetype` sont ce que la vérification a reçu. Avec l'`invoer`, un résultat peut ainsi être recalculé.
- Ce qui n'existe pas n'est pas une erreur de la demande : une formule inconnue donne la source `geen` avec la raison dans `probleem`, et une condition ou
  une réduction inconnue figure dans `meldingen`. Une banque ou une variante inexistante reste un `400`.
- `commercieel` reste dans la limite du plafond défini par votre client. Au-delà, CrediMatch calcule le plafond, et `meldingen` le signale.
- **À partir de deux tranches**, le taux par tranche figure dans `schijven`, avec par tranche `schijf`, `bedrag`, `looptijdJaren`, `rentevoet`, `maximaleRentevoet`, `rentetype`, `eersteMaandlast`, `volgensTarief`, `formule` et `formules`. `rentevoet`, `maximaleRentevoet`, `rentetype` et `formule` en haut sont alors vides dès que les tranches diffèrent, `volgensTarief` en haut est toujours vide, et `eersteMaandlast` et `maximaleMaandlast` sont le total. Avec une seule tranche, `schijven` est vide.
- Aucune commission n'y figure jamais. Chaque taux est indicatif : la banque décide.

### Enregistrer un dossier

!!! warning "S'ouvre client par client"
    CrediMatch n'accepte des dossiers pour un client qu'une fois le contrat de sous-traitance enregistré et une durée de
    conservation définie pour ce client. D'ici là, ces deux appels renvoient pour ce client `403 dossier_api_dicht`. Le
    calcul avec `POST /api/v1/prescoring` reste possible : il n'enregistre rien.

Avec un dossier enregistré, le courtier peut faire des simulations dans CrediMatch, et vous les relisez.

```http
PUT /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers/dossier-1234
X-Api-Key: votre-clé
Content-Type: application/json

{
  "omschrijving": "Achat habitation",
  "dossier": { "dossier": {}, "kredietnemers": [], "panden": [], "schijven": [], "lasten": [] }
}
```

- `dossierRef` est votre propre référence. Le même appel deux fois donne le même dossier : `201` la première fois, ensuite
  `200`. Le dossier est au format du vocabulaire, comme pour le pré-scoring.
- Ne mettez **aucune donnée personnelle** dans la description (`omschrijving`). Sans description, le dossier s'appelle
  « Dossier » suivi de votre référence.
- Vous êtes le seul à modifier le dossier : dans CrediMatch, il est en lecture seule. Un dossier ne change pas de bureau. Si vous le mettez
  dans la corbeille (`DELETE`), le bureau peut l'y remettre dans CrediMatch.
- `GET` à la même adresse renvoie le dossier avec ses `simulaties` : pour chaque simulation la banque, le montant, la
  durée, le résultat et l'`uitkomst` complète, au même format qu'un résultat du pré-scoring.

### Enregistrer une simulation

Comme **Enregistrer comme simulation** dans CrediMatch : CrediMatch calcule sur le dossier tel que vous l'avez enregistré, et enregistre une
simulation par banque.

```http
POST /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers/dossier-1234/simulaties
X-Api-Key: votre-clé
Content-Type: application/json

{
  "banken":   [ { "bank": "Elantis" } ],
  "aanvraag": [ { "bedrag": 280000, "looptijdJaren": 20 } ]
}
```

- Tout est facultatif. Sans `banken`, CrediMatch calcule auprès de toutes les banques activées par votre client ; par banque, vous choisissez comme
  pour le pré-scoring une `variant` et un `tarief`. Sans `toetsdatum`, CrediMatch calcule à la date du jour.
- Avec `aanvraag` (la demande), la simulation calcule avec un autre montant ou une autre durée, tranche par tranche dans l'ordre des tranches du
  dossier. Le dossier enregistré ne change pas. Sans `aanvraag`, c'est ce qui figure dans le dossier qui compte.
- Vous recevez `201` avec les simulations enregistrées. `GET …/simulaties` les renvoie plus tard, les plus récentes d'abord, y compris celles
  du courtier dans CrediMatch.
- Si le dossier change pendant que CrediMatch calcule, rien n'est enregistré : `409 dossier_intussen_gewijzigd`. Redemandez alors la simulation.

### Récupérer les dossiers modifiés

```http
GET /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers?gewijzigdSinds=2026-11-27T08:00:00Z&aantal=50
X-Api-Key: votre-clé
```

- Vous recevez vos dossiers sous ce bureau, le plus longtemps inchangé d'abord. Pour chaque dossier figure `gewijzigdOp` : la dernière
  modification du dossier ou la dernière simulation, selon ce qui est le plus récent. Vous voyez ainsi aussi une nouvelle simulation du courtier.
- `aantal` (le nombre) est compris entre 1 et 200 (50 par défaut). Si la réponse contient `volgende`, renvoyez-le tel quel comme `cursor` pour
  la page suivante. Sans `volgende`, c'était la dernière page.
- Un dossier dans la corbeille n'y figure pas.

### Supprimer un dossier

`DELETE` à l'adresse du dossier le met dans la corbeille de CrediMatch : il reste conservé, et le bureau peut l'y remettre. Le même appel une
seconde fois renvoie à nouveau `204`. La suppression définitive se fait uniquement dans CrediMatch (voir [Dossiers](dossiers.md)).

### Documents

Un document s'envoie comme formulaire (`multipart/form-data`), avec le fichier dans le champ `bestand` et votre propre référence dans
`documentRef` :

```http
POST /api/v1/klanten/hw-001/kantoren/kantoor-7/dossiers/dossier-1234/documenten
X-Api-Key: votre-clé
Content-Type: multipart/form-data; boundary=limite

--limite
Content-Disposition: form-data; name="documentRef"

fiche-de-paie-2026-10
--limite
Content-Disposition: form-data; name="categorie"

loonfiche
--limite
Content-Disposition: form-data; name="bestand"; filename="fiche-de-paie.pdf"
Content-Type: application/pdf

(le contenu du fichier)
--limite--
```

- `documentRef` fonctionne comme `dossierRef` : la même référence avec le même contenu donne le même document (`200`), la première fois `201`.
  Avec un **autre contenu**, vous recevez `409 document_andere_inhoud` : CrediMatch ne remplace jamais un document en silence. Retirez-le
  d'abord, ou utilisez une nouvelle référence.
- Un document fait au maximum 20 Mo. Il est enregistré de façon chiffrée, comme un document que le courtier ajoute dans CrediMatch. Ne mettez
  aucune donnée personnelle dans `documentRef`.
- `GET …/documenten` renvoie tous les documents du dossier, sans contenu : pour chacun le `naam` (nom), la `soort` (type), la `grootte`
  (taille), la `categorie`, la date, et `van` (de qui) : `credimatch` si le courtier l'a ajouté dans CrediMatch, sinon votre code.
  `GET …/documenten/{id}` renvoie le contenu ; chaque téléchargement figure dans le journal d'actions de CrediMatch.
- **Celui qui a ajouté un document le retire.** Avec `DELETE …/documenten/{id}`, vous ne retirez que vos propres documents (`204`, même s'il
  était déjà retiré). Le document d'un autre renvoie `403 document_niet_van_afnemer`. Inversement, le courtier ne peut pas supprimer vos
  documents dans CrediMatch.

## Erreurs

Chaque erreur a un `code` fixe et un `melding` (message) ; pour un `400`, aussi la liste de tous les problèmes à la fois.

| Statut | Code | Quand |
|---|---|---|
| 400 | `vraag_ongeldig` | un code inconnu, une valeur non autorisée, un mauvais type, une banque ou variante inconnue |
| 401 | `sleutel_ongeldig` | pas de clé, une clé inconnue ou révoquée |
| 403 | `kantoor_niet_aangemeld` | le bureau n'a pas été inscrit par vous |
| 403 | `dossier_api_dicht` | l'enregistrement de dossiers est encore fermé pour ce client |
| 404 | `klant_niet_gekoppeld` | votre `klantRef` n'est pas encore liée à un client chez CrediMatch |
| 404 | `dossier_onbekend` | aucun dossier avec ce `dossierRef` sous ce bureau |
| 409 | `dossier_ander_kantoor` | le dossier figure sous un autre bureau ; il ne change pas de bureau |
| 409 | `dossier_gearchiveerd` | le dossier est dans la corbeille de CrediMatch ; le bureau peut l'y remettre |
| 409 | `dossier_intussen_gewijzigd` | le dossier a changé pendant que CrediMatch calculait une simulation ; rien n'a été enregistré |
| 409 | `dossier_ongeldig` | le dossier enregistré ne correspond plus au vocabulaire ; renvoyez-le avec `PUT` |
| 404 | `document_onbekend` | aucun document avec cet id pour ce dossier |
| 409 | `document_andere_inhoud` | un document avec ce `documentRef` existe déjà, avec un autre contenu |
| 403 | `document_niet_van_afnemer` | vous essayez de retirer un document que vous n'avez pas ajouté vous-même |
| 413 | `document_te_groot` | le document dépasse 20 Mo |
| 503 | `documenten_niet_beschikbaar` | l'enregistrement de documents n'est pas encore configuré sur cet environnement de CrediMatch |
| 410 | `dossier_gewist` | le bureau a supprimé définitivement ce dossier ; il n'est plus accepté |
| 429 | `te_veel_oproepen` | plus de 60 appels en une minute avec cette clé |
