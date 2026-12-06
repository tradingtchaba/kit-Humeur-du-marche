# L'humeur du marché

**Avant de trader, demande à Claude l'humeur du marché.** Il te dit si le marché MONTE, DESCEND, STAGNE ou prépare une CASSURE, à quel point c'est clair (certitude en %), et la stratégie qui colle. **Sous 80 % : pas de trade.**
L'or, le Nasdaq, le bitcoin, Tesla, l'euro / dollar... n'importe quel marché.
Outil gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

## Démarrer en 3 clics

1. **Télécharge l'outil** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier.
2. **Ouvre le dossier avec [Claude Code](https://claude.com/claude-code)** : dans un terminal, va dans le dossier et tape `claude`.
3. **Tape : `démarre`**, puis **`humeur de l'or`**.

Ensuite : `humeur du nasdaq`, `humeur du bitcoin`, `humeur de tesla`... ou `humeur de tout` pour tous tes marchés d'un coup.

## Ce que tu reçois

```
Humeur · Or (GC=F) · 1 h
État : STAGNE · certitude 62 %
Stratégie qui colle : acheter bas, vendre haut dans la zone
Verdict : PAS DE TRADE (62 % < 80 %)
```

| État | Ce que ça veut dire | La stratégie qui colle |
|---|---|---|
| 📈 MONTE | tendance haussière qui a de la force | suivre la tendance : acheter les replis |
| 📉 DESCEND | tendance baissière qui a de la force | suivre la tendance : vendre les rebonds |
| ↔️ STAGNE | le prix tourne en rond dans une zone | acheter bas, vendre haut dans la zone |
| 💥 CASSURE | le marché se comprime, ça va bouger | attendre la sortie de la zone, puis suivre |

## Comment il calcule

Sur les bougies 1 heure des 3 derniers mois (données publiques Yahoo Finance), il mesure la pente de la tendance, sa force (ADX), la largeur des bandes de Bollinger et la compression des bougies. Chaque état reçoit une note. La certitude, c'est la note du meilleur état, moins une pénalité si deux états sont presque à égalité (le marché hésite).

C'est une lecture statistique simple, pas une prédiction. Le calcul est dans `outils/humeur.py`, tu peux tout lire.

## À savoir

- Il te faut seulement **Python 3** (déjà sur Mac ; sur Windows : [python.org](https://www.python.org/downloads/)). Rien d'autre à installer, aucun abonnement.
- L'outil **ne passe aucun ordre** et ne se connecte à aucun courtier.
- **Ce n'est pas un conseil en investissement.** Le trading peut faire perdre de l'argent. C'est toi qui décides, toujours.

## Ce qu'il y a dedans

```
CLAUDE.md                  les règles que Claude suit
.claude/commands/humeur.md le déroulé et le format de la réponse
outils/humeur.py           le calcul (Python seul, rien à installer)
config.exemple.json        tes marchés
```

Licence MIT.
