Rappel de la procédure d'importation et de collection de la base, avec les heures où sont lancées les scripts:

- 3h `bash /opt/referentiel/cli.sh importAcce` (importation des données dans la collection `acce`)
- 5h `bash /opt/referentiel/cli.sh import:tableau-de-bord` (altération de `reseaux` et `uai_potentiels` de `organismes`)
- 5h30 `bash /opt/referentiel/cli.sh collect:catalogue` (altération de `nature`, `relations`, `contacts`, `diplomes`, `certifications`, `lieu_de_formation`, `anomalies`)
- 6h `bash /opt/referentiel/cli.sh build`
	1. Importation des données dans les collections: `cfd`, `datagouv`, `communes`
	2. Importation des données dans la base `organismes`:
		- `catalogue-etablissements` toute la base
		- `sifa-ramsese` toute la base
		- `datagouv` uniquement les organismes où `actionsDeFormationParApprentissage` est vrai
	3. Altération des `uai_potentiels` des `organismes` avec `deca`, `catalogue-etablissements`, `sifa-ramsese`, `refea`, `onisep`, `onisep-structure`.
	4. Altération des `uai_potentiels` et des `relations` des `organismes` avec `ideo2`.
	5. Altération des `numero_declaration_activité` et flags `qualiopi` des `organismes` avec `datagouv`.
	6. Altération des `organismes` avec la base `sirene` et le géoportail (`ban`):
		- `adresse` (dont `academie`) et géocodage de l'adresse avec la `ban`
		- `raison_sociale` depuis la dénomination SIRENE
		- `enseigne` depuis l'enseigne SIRENE
		- `siege_social` positionné selon le flag SIRENE
		- `forme_juridique` établie depuis la base SIRENE
		- `relations`: ajout d'une relation de type `entreprise` si l'établissement est actif 
	7. Consolidation
		- Suppression des données obsolètes dans chaque organisme, c'est-à-dire des données qui ont plus de 7 jours (`date_collecte`) dans les éléments suivants: `uai_potentiels`, `relations`, `contacts`, `diplomes`, `certifications`, `lieux_de_formation`, `reseaux`
		- Suppression des organismes obsolètes: ceux qui ont plus de 7 jours (`_meta.date_dernier_import`) ou dont `etat_administratif` est "fermé" ou qui n'ont pas de `uai`.
		- Application des altérations dans `modifications (siret, changements {})`
	8. Altérations des `contacts` des `organismes` avec les données `acce`
	9. Altérations des `email` des `contacts` des `organismes` avec les données `voeux-affelnet`
