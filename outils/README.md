# outils/

Le moteur de l'outil. **Tu n'as rien à faire ici** : Claude lance ce script tout seul quand tu tapes « humeur de l'or ».

| Fichier | À quoi il sert |
|---|---|
| `humeur.py` | télécharge les bougies 1 heure (Yahoo Finance, données publiques) et calcule l'état du marché et la certitude |

Curieux ? Tu peux le lancer à la main, depuis le dossier de l'outil :

```
python outils/humeur.py GC=F
```

(`GC=F` = l'or. Sur Mac : `python3`.) Il affiche le résultat brut. Il n'utilise que Python, rien d'autre à installer, et il ne passe aucun ordre.
