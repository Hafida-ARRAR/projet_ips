
# Projet IPS:	

le main renvoie un tableau :pour chaque type d'établissements (collèges, lycées), affiche le nombre d'établissements, l'IPS moyen
l'IPS minimum, l'IPS median, l'IPS maximum

## Les données:

la source des données : 

*copier les sources dans le dossier "data"*

> DEPP, data.education.gouv.fr

la licence :

> Licence Ouverte 2.0


fichier à copier dans le dossier 'data' :
-----------------------------------------

> ips-colleges-rhone.csv : IPS des 173 collèges du Rhône, rentrée 2024-2025

> ips-lycees-rhone.csv : IPS des 115 lycées du Rhône, rentrée 2024-2025

## Installer: 


Dans le terminal de VS Code, installer l'environnement virtuel et pandas 

```powershell
uv venv
uv pip install -r requirements.txt
```

## lancer le script dans le terminal de VS Code	

```powershell
uv run python main.py
```
## Résultat :

| Niveau    | Établissements | IPS moyen | IPS médian | IPS min | IPS max |
|------------|---------------:|-----------:|------------:|---------:|---------:|
| Collèges   | 173 | 110.8 | 110.5 | 69.1 | 154.1 |
| Lycées     | 115 | 112.1 | 114.7 | 69.6 | 153.3 |

Le résultat montre que l'IPS est sensiblement identique quelque soit le niveau des établissements.
