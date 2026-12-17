# turbulenceML — POC CFD / turbulence pariétale / accélération

## Objectif
Tester si une brique de modélisation apprise, informée par la physique, peut réduire le coût global d'une simulation RANS à précision comparable à une référence conventionnelle correctement configurée. Le gain est une hypothèse, non une propriété acquise des PINN.

Le premier cas est le canal turbulent. Une régression des profils DNS ne démontre ni l'accélération CFD ni la généralisation en géométrie. Un modèle entraîné sur RANS peut hériter de ses biais.

## Feuille de route
1. Analyser les DNS MKM (Re_tau = 180, 395, 590).
2. Comparer les lois de paroi classiques.
3. Établir une référence RANS reproductible.
4. Mesurer le compromis précision/coût des maillages et traitements pariétaux.
5. Apprendre une correction supervisée légère avec contraintes physiques.
6. Tester sur des Reynolds non vus.
7. Coupler au solveur si la piste est convaincante, puis mesurer le temps total et la stabilité.
8. Envisager le transfert vers la plaque plane NASA.

Voir [protocole expérimental](docs/POC_PROTOCOL.md) et [parcours de lecture](docs/READING_BRIDGE.md).

## Organisation envisagée
- `notebooks/` : exploration DNS et premiers modèles.
- `src/` : fonctions réutilisables de chargement, physique, apprentissage et métriques.
- `tests/` : tests des unités, bilans et métriques.
- `cases/` : configurations OpenFOAM reproductibles.
- `data/raw/`, `data/processed/`, `runs/` : données et résultats locaux, ignorés par Git.

Ces dossiers sont une cible d'organisation, pas du code déjà implémenté. Documenter les versions logicielles, graines, paramètres, matériel et provenance des données. Ne pas publier de données industrielles sans autorisation.

## Références initiales (liens existants conservés)

**links**

https://turbulence.oden.utexas.edu/MKM_1999.html

https://doc.openfoam.com/2606/tools/processing/models/turbulence/ras/wall-functions/

https://doc.openfoam.com/2306/tools/post-processing/function-objects/field/yPlus/

https://tmbwg.github.io/turbmodels/

sup :

https://tmbwg.github.io/turbmodels/flatplate_val.html

conseils MB

https://www.nasa.gov/nasa-turbulence-modeling-resource/

https://www.grc.nasa.gov/WWW/wind/valid/archive.html


