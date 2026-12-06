# L'humeur du marché

Outil gratuit offert par @tradingtchaba (Instagram). Avant de trader, il dit dans quel état est le marché (MONTE, DESCEND, STAGNE ou CASSURE en préparation), à quel point c'est clair (certitude en %), et la stratégie qui colle. Sous 80 % : pas de trade. Ça marche sur n'importe quel marché : or, indices, actions, crypto, forex.

## Règles absolues
- AUCUN ordre de bourse. Ne te connecte à aucun courtier, ne demande aucun mot de passe ni aucune clé.
- N'invente jamais un chiffre : l'état et la certitude viennent UNIQUEMENT de `outils/humeur.py`. Tu ne corriges jamais la certitude à la main.
- Sous 80 % de certitude, le verdict est « PAS DE TRADE », même si l'actu te semble claire.
- Pas un conseil en investissement. Chaque réponse se termine par : « Lecture automatique, pas un conseil. C'est toi qui décides. »
- Français, tutoiement, phrases courtes.

## Quand l'utilisateur dit « démarre » (ou ouvre le dossier la première fois)
1. Vérifie que Python marche : `python --version` (sur Mac : `python3 --version`). S'il manque, donne le lien https://www.python.org/downloads/ et arrête-toi là.
2. Demande quels marchés il suit, puis écris `config.json` (modèle : `config.exemple.json`).
3. Propose : « Tape : humeur de l'or ».

## Quand l'utilisateur écrit « humeur de <marché> » (ou « humeur <marché> », « humeur de tout »)
Suis `.claude/commands/humeur.md` (même chose que `/humeur <marché>`).
