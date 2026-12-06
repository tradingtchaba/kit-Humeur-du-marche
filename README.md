# L'humeur du marché

**Avant de trader, demande à Claude l'humeur du marché.** Il te dit si le marché MONTE, DESCEND, STAGNE ou prépare une CASSURE, à quel point c'est clair (certitude en %), et la stratégie qui colle. **Sous 80 % : pas de trade.**
Ça marche sur n'importe quel marché : or, Nasdaq, bitcoin, Tesla, euro / dollar...
Outil gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

## 1. Avant de commencer (une seule fois)

**Claude Code**, l'outil d'Anthropic qui fait tourner tout ça. Il demande un abonnement Claude payant (Pro ou plus).

- **Windows** : ouvre PowerShell (menu Démarrer, tape « PowerShell ») et colle cette ligne :
  ```
  irm https://claude.ai/install.ps1 | iex
  ```
- **Mac** : ouvre Terminal et colle cette ligne :
  ```
  curl -fsSL https://claude.ai/install.sh | bash
  ```

**Python 3** : installe-le depuis [python.org/downloads](https://www.python.org/downloads/). Sur Windows, coche **« Add python.exe to PATH »** au début de l'installation.

## 2. Démarrer

1. **Télécharge l'outil** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier où tu veux.
2. **Lance-le** :
   - **Windows** : double-clique sur **DEMARRER** (le fichier `DEMARRER.bat`), dans le dossier.
   - **Mac** : ouvre Terminal, tape `cd ` (avec l'espace), glisse le dossier dans la fenêtre, Entrée. Puis tape `claude "démarre"` et Entrée.
3. **La première fois**, Claude demande si tu fais confiance à ce dossier : réponds oui.

C'est tout. Claude vérifie ton installation et te donne tout de suite l'humeur de l'or.

## 3. Ce que tu peux taper

| Tu tapes | Tu obtiens |
|---|---|
| `humeur de l'or` | l'état de l'or, la certitude et le verdict |
| `humeur du nasdaq`, `humeur de tesla`, `humeur du bitcoin`... | pareil, sur le marché que tu veux |
| `humeur de tout` | tous tes marchés d'un coup |
| `mes marchés : or, nasdaq, tesla` | Claude enregistre ta liste |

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

## Un souci ?

- **« claude n'est pas reconnu »** : Claude Code n'est pas installé, ou la fenêtre était déjà ouverte pendant l'installation. Refais la partie 1, ferme tout, relance.
- **« Python est introuvable »** : installe Python (partie 1) en cochant « Add python.exe to PATH », puis relance.
- **Windows affiche un avertissement sur `DEMARRER.bat`** : c'est un simple fichier texte, tu peux l'ouvrir avec le Bloc-notes pour le lire. Tu peux aussi t'en passer : dans le dossier, clique dans la barre d'adresse, tape `cmd`, Entrée, puis tape `claude`.
- **Claude demande une autorisation** : il veut lancer `outils/humeur.py` ou enregistrer un fichier dans ce dossier. Réponds oui.
- **Pas de données pour un marché** : il est peut-être fermé, ou le nom n'est pas reconnu. Essaie un autre nom, ou son symbole.
- **Autre chose** : écris ton problème à Claude, tel quel. Il connaît ce dossier.

## À savoir

- Aucun abonnement de données : les prix viennent de Yahoo Finance, publics et gratuits, parfois en retard de quelques minutes.
- L'outil **ne passe aucun ordre** et ne se connecte à aucun courtier.
- **Ce n'est pas un conseil en investissement.** Le trading peut faire perdre de l'argent. C'est toi qui décides, toujours.

## Ce qu'il y a dedans

| Fichier ou dossier | À quoi il sert | Tu y touches ? |
|---|---|---|
| `DEMARRER.bat` | lance l'outil sur Windows, en double-cliquant | oui, pour démarrer |
| `README.md` | cette page | à lire |
| `CLAUDE.md` | les règles que Claude suit dans ce dossier | non |
| `.claude/` | la commande `/humeur` et les autorisations ([détail](.claude/README.md)) | non |
| `outils/` | le calcul ([détail](outils/README.md)) | non |
| `config.exemple.json` | modèle de réglages. Claude crée ton `config.json` quand tu lui donnes tes marchés | non |
| `LICENSE` | licence MIT : tu peux modifier et partager | non |

Licence MIT.
