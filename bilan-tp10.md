# TP10 - Bilan
Parcours mobile : React Native (Expo SDK 58)   Appareil : navigateur (http://localhost:8081)

## Contrat (etape 3)
Codes HTTP : 200 (OK), 401 (cle d'API absente ou invalide), 422 (erreur de validation Pydantic / champ inconnu), 429 (limite de debit depassee).

| Champ envoye | Type  | Bornes         |   | Champ renvoye  | Type  |
|--------------|-------|----------------|---|----------------|-------|
| montant      | float | > 0, <= 1000000|   | fraude         | bool  |
| anciennete   | int   | 0 <= x <= 600  |   | probabilite    | float |
| freq_24h     | int   | 0 <= x <= 500  |   | version_modele | str   |
| nuit         | int   | 0 <= x <= 1    |   | id_requete     | str   |

## Flask et Django (etapes 4 a 9)
| Test        | Flask v1                                   | Flask v2                         | Django                                                       |
|-------------|--------------------------------------------|----------------------------------|--------------------------------------------------------------|
| Mme Benali  | Fraude probable : probabilite 0.8899       | Fraude probable : probabilite 0.8899 | Fraude probable : probabilite 0,8899 - modele 1.0.0, ref 2d7baff8 |
| montant = -5| Transaction normale : probabilite 0.0011   | Valeur hors bornes : montant     | Assurez-vous que cette valeur est superieure ou egale a 0.01.|
| API arretee | (sans objet)                               | (sans objet)                     | Service de prediction indisponible, reessayez plus tard.     |

## Plan de tests (etape 17)
| # | Test                | Message attendu                         | Obtenu                                                                 | Capture |
|---|---------------------|-----------------------------------------|------------------------------------------------------------------------|---------|
| 1 | Mme Benali          | verdict, 0.8899, version, reference     | Fraude probable, Probabilite : 0.8899, modele 1.0.0 - ref. f68657e9   | OK (capture5) |
| 2 | montant = -5        | Donnees saisies invalides.              | Donnees saisies invalides.                                             | OK (capture4d) |
| 3 | mauvaise cle        | Application non autorisee.              | Application non autorisee.                                             | OK (capture6_test3) |
| 4 | conteneur arrete    | Pas de connexion / Service indisponible | Pas de connexion au service. / Service de prediction indisponible...   | OK (capture6_test4 & 2c) |
| 5 | API muette          | Le service ne repond pas, reessayez.    | Le service ne repond pas, reessayez. (~8 s, bouton grise)              | OK (capture6_test5) |
| 6 | sans CORS (web)     | Pas de connexion au service.            | Pas de connexion au service. (console: blocked by CORS policy, 400 OPTIONS) | OK (capture6_test6) |
| 7 | Django, montant -5  | refuse, aucune ligne dans le journal    | Assurez-vous que cette valeur est superieure ou egale a 0.01. (0 ligne API) | OK (capture2b) |
| 8 | mode avion (tel.)   | Pas de connexion au service.            | (non execute : parcours navigateur sur poste)                          | - |

## Trace (etape 16)
Reference application : f68657e9   Reference Django : 790e3ad6
Lignes du journal (docker logs fraude-tp10) :
- 2026-12-07 15:08:25,288 INFO prediction id=f68657e9 version=1.0.0 proba=0.8899 duree_ms=12.4
- 2026-12-07 15:08:56,998 INFO prediction id=790e3ad6 version=1.0.0 proba=0.8899 duree_ms=29.2
