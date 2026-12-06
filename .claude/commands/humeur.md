---
description: L'humeur du marché - état (monte, descend, stagne, cassure), certitude en %, stratégie, et pas de trade sous 80 %. Exemple : /humeur or
argument-hint: or | nasdaq | cac | bitcoin | tesla | eurusd | tout | n'importe quel marché
---

Humeur du marché pour : **$ARGUMENTS** (si vide, prends les marchés de `config.json`, sinon l'or). « tout » = tous les marchés de `config.json`.

## 1. Le symbole (Yahoo Finance)
| Le marché dit | Symbole |
|---|---|
| or, gold, xau | `GC=F` |
| argent, silver | `SI=F` |
| pétrole | `CL=F` |
| nasdaq, us100 | `NQ=F` |
| s&p, sp500, us500 | `ES=F` |
| dow, us30 | `YM=F` |
| dax | `^GDAXI` |
| cac, cac 40 | `^FCHI` |
| eurusd, euro dollar | `EURUSD=X` |
| gbpusd | `GBPUSD=X` |
| usdjpy | `JPY=X` |
| bitcoin, btc | `BTC-USD` |
| ethereum, eth | `ETH-USD` |
Une action : son symbole Yahoo (Apple `AAPL`, Tesla `TSLA`, Nvidia `NVDA`, LVMH `MC.PA`, TotalEnergies `TTE.PA`). Si tu ne le connais pas, demande-le.

## 2. Le calcul
Lance `python outils/humeur.py <symbole>` (sur Mac `python3`). Plusieurs marchés : un appel par marché.
Si la réponse contient `erreur`, dis-le simplement et propose un autre symbole.

## 3. La réponse
Pour un seul marché, affiche exactement ce format, puis 3 lignes d'explication simple (ce que montrent les mesures, en mots de tous les jours) :

```
Humeur · <Nom> (<symbole>) · 1 h
État : <ÉTAT> · certitude <N> %
Stratégie qui colle : <stratégie>
Verdict : <FEU VERT (N % ≥ 80 %) | PAS DE TRADE (N % < 80 %)>
```

- FEU VERT veut dire seulement : le marché est clair, la stratégie qui colle peut s'appliquer. Ce n'est pas un signal d'achat.
- PAS DE TRADE : dis ce qu'il faudrait voir pour que ça change (ex. « que la zone casse », « que la tendance reprenne de la force »).
- Si le deuxième état est proche, dis-le : « le marché hésite entre STAGNE et MONTE ».

Pour plusieurs marchés : un tableau Marché / État / Certitude / Verdict, triés du plus clair au moins clair, puis une phrase : « Le plus clair aujourd'hui : … ».

Termine par : « Lecture automatique, pas un conseil. C'est toi qui décides. »

## 4. L'historique
Ajoute une ligne à `historique.csv` (crée-le avec l'en-tête `date_utc,symbole,etat,certitude,verdict` s'il n'existe pas).
