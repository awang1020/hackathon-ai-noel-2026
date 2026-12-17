# Hackathon AI Noël 2026

En trois matinées, on comprend ce que l'IA sait faire, on construit une application qui rend service et on la montre à un jury. Vous choisissez le problème le jour 1 : le projet n'est pas décidé d'avance.

## Les trois matinées

| Jour | Au programme | À la fin |
| --- | --- | --- |
| **1 · Comprendre et choisir** | 45 min sur les modèles de langage, leurs erreurs et les données perso, puis 20 min de duel de prompts. Interrogez-vous en famille, faites proposer des pistes à l'IA, votez et écrivez la spécification. | Un besoin, une fonctionnalité indispensable, un exemple de réussite et un ticket par personne. |
| **2 · Construire** | 1 h pour faire une première modification sur GitHub, puis trois sprints de 25 min en binômes et deux points de 10 min. Intégrez les petites modifications au fur et à mesure. | Un parcours de bout en bout. L'heure « fonction surprise » n'est jouée que si le parcours fonctionne déjà et qu'il reste une heure. |
| **3 · Tester et montrer** | Une autre personne que l'auteur teste chaque fonctionnalité. Corrigez les blocages, répétez une démo de 3 min et présentez-la au jury. Faites un tour de table : quoi garder, quoi changer ? | Un lien public utilisable avec des données fictives. Pour les prix : idée la plus utile, meilleure démo, meilleur réflexe de vérification. |

## Trois cartes de secours pour le vote

- **Soirée coop** : à partir d'un petit catalogue fictif, suggérer une activité selon le nombre de joueurs et le temps disponible, ou expliquer pourquoi rien ne convient.
- **Frigo malin** : proposer un repas avec un inventaire fictif et distinguer ce qu'on a déjà de ce qu'il manque.
- **Plan de bataille** : répartir les tâches d'une soirée entre des participants fictifs sans dépasser leurs créneaux.

Après les interviews, présentez chaque idée en 30 secondes : « Pour qui ? Quel problème ? Qu'est-ce qu'on montrera au jury ? » Chaque personne vote pour une idée qu'elle utiliserait vraiment. En cas d'égalité, choisissez celle dont vous pouvez démontrer l'usage avec le moins de dépendances.

## Travailler ensemble sans abonnement

1. **Avant de coder.** Chacun crée ou réutilise son compte GitHub gratuit et ouvre le dépôt. Le responsable ajoute les volontaires comme collaborateurs depuis les paramètres du dépôt. Sans droit d'écriture, on peut proposer une modification depuis un fork (une copie du dépôt).
2. **Un ticket, une petite modification.** Ouvrez un ticket dans **Issues**, puis une branche dédiée. Créez une **pull request** quand la modification est prête ; ajoutez `Closes #N` avec le numéro du ticket. Les premiers exercices peuvent se faire dans l'éditeur de fichiers du site GitHub.
3. **L'IA propose, l'équipe décide.** Pour brainstormer, écrire du code ou préparer des tests, chacun peut utiliser [ChatGPT gratuit](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq) ou [Copilot Free](https://docs.github.com/fr/copilot/get-started/plans), selon les limites de son compte. En binôme, une personne pilote et l'autre relit ; inversez les rôles au sprint suivant. Si un outil est indisponible, continuez en binôme ou sans IA.
4. **Passez le relais dans GitHub.** Notez dans le ticket la décision, les fichiers touchés et ce qu'il reste à vérifier. Quelqu'un d'autre essaie le parcours décrit et relit la modification avant fusion. Pas besoin de partager un compte ni de transmettre une session IA.

### Ticket à copier

```text
Besoin : En tant que ..., je veux ... pour ...
Entrée fictive :
Résultat attendu :
Hors périmètre :
À vérifier : un cas normal et un cas limite
```

### Prompt pour passer de la spécification au code

```text
Voici notre ticket : [coller le ticket sans données personnelles].
Signale toute ambiguïté qui t'empêche d'avancer.
Propose un plan court, puis la plus petite modification qui satisfait le ticket.
Ne change pas les autres parties et n'ajoute pas de service payant sans accord.
Donne les étapes pour vérifier le résultat. Dis ce que tu n'as pas vérifié.
```

## Démo publique, dépenses privées

Le code, les tickets et la démo sont publics : uniquement des données fictives, aucune clé API, aucun jeton ni donnée personnelle. L'accès Copilot aide à écrire le code ; il ne finance pas l'IA utilisée par l'application.

Après le vote, définissez **une seule action confiée à l'IA** : elle reçoit les contraintes, propose un résultat et laisse la personne le valider. Prévoyez un mode de secours (chat gratuit séparé ou exemples clairement signalés). Un hébergement Azure est possible après accord sur le coût et la limitation d'usage, avec un plafond de 200 € pour l'organisateur et aucun achat pour les participants. N'exposez pas d'appel payant sans limite depuis le site public.
