Jobs tournant quotidiennement:

```
0  3 * * * bash /opt/referentiel/cli.sh importAcce
0  5 * * * bash /opt/referentiel/cli.sh import:tableau-de-bord
30 5 * * * bash /opt/referentiel/cli.sh collect:catalogue
0  6 * * * bash /opt/referentiel/cli.sh build
```

En "éclatant" les opérations:

1. [`importAcce/importAcce()`] Mise-à-jour de la collection `acce` à partir du site ACCE.
2. [`import:tableau-de-bord/collectSources([createSource('tableau-de-bord')])`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels` et `reseaux`
3. [`collect:catalogue/collectSources([createSource('catalogue', geoAdresseApi())])`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `nature`, `relations`, `contacts`, `diplomes`, `certifications`, `lieux_de_formation`, `anomalie`. Utilisation de la collection `cfd` pour les diplômes. Utilisation de la collection `communes` et de la BAN (à travers `geoAdresseApi()`).
4. [`build/importCFD()`] Mise-à-jour de la collection `cfd` à partir de la BCN
5. [`build/importDatagouv()`] Mise-à-jour de la collection `datagouv` à partir de l'entrepôt de données LHEO
6. [`build/importCommunes()`] Mise-à-jour de la collection `communes` à partir de la liste des communes de data.gouv.fr
7. [`build/importOrganismes([createSource('catalogue-etablissements'), createSource('sifa-ramsese'), createSource('datagouv')])`] Importation dans la collection `organismes` des SIRET des organismes, avec la méthode `referentiel()` des sources. Lors de l'insertion, création de la structure de données d'un organisme.
8. [`build/collectSources([createSource('deca')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels`
9. [`build/collectSources([createSource('catalogue-etablissements')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels`
10. [`build/collectSources([createSource('sifa-ramsese')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels`
11. [`build/collectSources([createSource('refea')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels`
12. [`build/collectSources([createSource('onisep')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels`
13. [`build/collectSources([createSource('onisep-structure')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels`
14. [`build/collectSources([createSource('ideo2')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `uai_potentiels`
15. [`build/collectSources([createSource('datagouv')])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `numero_declaration_activite`, `qualiopi`
16. [`build/collectSources([createSource('sirene', geoAdresseApi())])]`] Altération de la collection `organismes` (sélecteur `siret`) avec la méthode `stream()` de la source, champs: `raison_sociale`, `etat_administratif`, `enseigne`, `siege_social`, `adresse`, `forme_juridique`, `relations`. Utilisation de la collection `communes` et de la BAN (à travers `geoAdresseApi()`).
17. [`build/consolidate()`] Suppression des organismes obsolètes et application des modifications.
18. [`build/collectSources([createSource('acce')])]`] Altération de la collection `organismes` (sélecteur `uai`) avec la méthode `stream()` de la source, champs: `contacts`
19. [`build/collectSources([createSource('voeux-affelnet')])]`] Altération de la collection `organismes` (sélecteur `uai`) avec la méthode `stream()` de la source, champs: `contacts`

```
ssh rofa.lheo.org # referentiel.apprentissage.onisep.fr
sudo -s
# Log du build quotidien: /var/log/cron.log
bash /opt/referentiel/cli.sh importAcce
bash /opt/referentiel/cli.sh import:tableau-de-bord
bash /opt/referentiel/cli.sh collect:catalogue
# bash /opt/referentiel/cli.sh build
# | |
# V V
bash /opt/referentiel/cli.sh importCFD
bash /opt/referentiel/cli.sh importDatagouv
bash /opt/referentiel/cli.sh importCommunes
bash /opt/referentiel/cli.sh importOrganismes catalogue-etablissements
bash /opt/referentiel/cli.sh importOrganismes sifa-ramsese
bash /opt/referentiel/cli.sh importOrganismes datagouv
bash /opt/referentiel/cli.sh collectSources deca
bash /opt/referentiel/cli.sh collectSources catalogue-etablissements
bash /opt/referentiel/cli.sh collectSources sifa-ramsese
bash /opt/referentiel/cli.sh collectSources refea
bash /opt/referentiel/cli.sh collectSources ideo2
bash /opt/referentiel/cli.sh collectSources onisep
bash /opt/referentiel/cli.sh collectSources onisep-structure
bash /opt/referentiel/cli.sh collectSources datagouv
bash /opt/referentiel/cli.sh collectSources sirene  # <-- passe qui plante
bash /opt/referentiel/cli.sh consolidate
bash /opt/referentiel/cli.sh acce
bash /opt/referentiel/cli.sh voeux-affelnet
```