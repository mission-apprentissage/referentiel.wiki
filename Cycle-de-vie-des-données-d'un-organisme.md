Un organisme est créé si et seulement si il existe dans l'une des trois sources:

- `catalogue-etablissements` (https://catalogue.apprentissage.education.gouv.fr/api/entity/etablissement)
- `sifa-ramsese` (`Liste_Etablissements_YYYY-MM-DD_SIFA_RAMSESE.csv`)
- `datagouv` (`https://www.monactiviteformation.emploi.gouv.fr/mon-activite-formation/public/listePubliqueOF?format=csv`)

Si il existe dans l'une ou plusieurs de ces sources, il est ajouté avec la structure suivante par la première source (si le SIRET est valide):

```json
{
  "siret": "19440063600016",
  "_meta": {
    "anomalies": [],
    "date_dernier_import": "2023-12-14T05:02:47.931Z",
    "date_import": "2023-12-14T05:02:47.931Z"
  },
  "certifications": [],
  "contacts": [],
  "diplomes": [],
  "lieux_de_formation": [],
  "nature": "inconnue",
  "referentiels": [
    "NOM_DE_LA_PREMIERE_SOURCE"
  ],
  "relations": [],
  "reseaux": [],
  "uai_potentiels": []
}
```

Si il y a plusieurs sources avec cet organisme, chaque source est ajoutée dans `referentiels`, et la date `_meta.date_dernier_import` est mise à jour.

## Processus de suppression

Tous les jours, un appel à la fonction `consolidate()` (lancée par `cron` sur le système), avec évincer des organismes considérés obsolètes avec la fonction suivante (dans [consolidate.js](https://github.com/mission-apprentissage/referentiel/server/src/jobs/consolidate.js)):

```javascript
async function removeObsoleteOrganismes() {
  const importDate = await getLatestImportDate();
  const { deletedCount } = await dbCollection("organismes").deleteMany({
    "_meta.date_dernier_import": { $lt: getObsolescenceDate(importDate) },
    "$or": [{ etat_administratif: "fermé" }, { etat_administratif: "actif", uai: { $exists: false } }],
  });

  return deletedCount;
}
```