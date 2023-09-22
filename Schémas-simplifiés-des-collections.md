Voici les schémas de collections, par défaut sans indication complémentaire les données sont de type `string`. `(...)` indique que la donnée est de type `object` et contient donc des sous-éléments:

```
acce (_id, numero_uai K, etat_etablissement, etat_etablissement_libe,
      mel_uai, nature_uai, nature_uai_libe)
cfd (_id, FORMATION_DIPLOME, LIBELLE_COURT, NIVEAU_FORMATION_DIPLOME)
datagouv (_id, numeroDeclarationActivite K,
          adressePhysiqueOrganismeFormation (...),
          certifications (...), denomination, informationsDeclarees (...),
          numerosDeclarationActivitePrecedent,
          organismeEtrangerRepresente (...),
          siren, siretEtablissementDeclarant)
communes (_id:codeinsee K, geometry (...), properties (...), ...)
organismes (_id, siret K,
            _meta {
              anomalies [
                {key, type, details, job, sources [], date_collecte},
                ...
              ],
            date_import, date_dernier_import, date_collecte,
            certifications [],
            contacts [
              {email, confirmé, sources, date_collecte},
              ...
            ],
            diplomes [],
            lieux_de_formation [],
            referentiels ["catalogue-etablissements", ...],
            relations [
              {type, siret, label, referentiel, sources [], date_collecte},
              ...
            ],
            reseaux [],
            uai_potentiels [
              {uai, sources [], date_collecte},
              ...
            ],
            etat_administratif,
            forme_juridique {code, label},
            raison_sociale,
            siege_social,
            uai,
            adresse {},
            nature,
            numero_declaration_activite,
            qualiopi)
```
