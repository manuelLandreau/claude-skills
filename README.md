# claude-skills

Des skills [Claude Code](https://claude.com/claude-code) que j'utilise au quotidien. Elles sont
écrites en français.

## Les skills

### [`full-implem`](skills/full-implem/SKILL.md)

Mène un sujet jusqu'à la pull request draft en un seul prompt, sans validation en route. Le
sujet peut être une clé de ticket, une PR à reprendre ou améliorer, une branche ou une simple
description, y compris quand le ticket n'existe pas encore.

Elle vise les deux dérives habituelles de cette chaîne : des reviews dont le nombre de findings
suit le niveau d'effort demandé plutôt que le code, et un scope qui déborde du ticket.

- **Analyse d'abord** : ticket complet et MR qui le citent, reproduction du bug sur la base,
  flux réel et tous les appelants, histoire des lignes touchées. Un ticket absent ou trop mince
  est rédigé avec ses critères d'acceptance.
- **Plan contre-expertisé puis gelé** : un agent tiers essaie de réfuter le plan, qui est
  ensuite écrit sur disque et fait foi jusqu'à la fin. Personne ne l'approuve. Ce qui n'y figure
  pas est hors scope.
- **Tranches contrôlées** : test rouge d'abord, contrôle des fichiers touchés contre le plan,
  `bug-hunter` sur le diff de la tranche.
- **Relectures** : `/simplify` et une passe sur les commentaires, puis en parallèle
  `/code-review high`, une revue sécurité, `bug-hunter`, `history-analyzer` et les agents de
  review du projet. Les passes sur le diff des fix redescendent en `medium`, trois au plus.
- **Tout est rejugé par un tiers** : chaque finding, puis la production entière avant livraison
  (rule [`verification-tierce`](rules/verification-tierce.md)).
- **Livraison** : garde-fous CI sur l'arbre final (`ci-parity`), preuve runtime en conditions
  réelles (`runtime-proof`), fixup fondus, PR draft, pipeline de la forge suivi jusqu'au vert.
  Rien n'est écrit dans Jira sans demande de l'utilisateur.

Une branche propre qui ressort zéro finding est un run réussi.

Usage : `/full-implem PROJ-123 garde le scope, front seulement`

### [`anneau-unique`](skills/anneau-unique/SKILL.md)

Sert à piloter plusieurs sessions Claude « camarades » depuis une session « anneau unique », dans
le multiplexeur Herdr : l'anneau dans un pane à gauche, les camarades empilés à droite dans le même
onglet. Un anneau pour les gouverner tous : il dispatche et supervise, il ne code pas.

- **Le cycle d'un camarade** : ouvrir, briefer, surveiller, récolter, puis purger ou fermer.
- **Pane ou sous-agent** : un pane quand le travail devra s'arrêter pour demander (plan,
  arbitrage, PR), un sous-agent pour une mesure ou une lecture qui rend un verdict.
- **Les briefs** passent par un fichier, et les règles communes sont citées par leur chemin
  ([`regles-invariantes.md`](skills/anneau-unique/regles-invariantes.md)) au lieu d'être
  recopiées. Les exigences propres à un projet vont dans un `projets.local.md` à côté, jamais
  publié.
- **La surveillance** se fait par abonnement (`SendMessage` avec `notify_when_idle`), pas par
  sondage. Chaque camarade charge le mod `~/.claude/mods/camarade`, qui affiche son statut sous
  son prompt.
- **Les pièges déjà rencontrés** : un titre de pane qui ment, un camarade « done » qui n'a pas
  commité, un statut périmé, un auto-rapport pris pour une preuve, un prompt resté tapé sans partir, un
  camarade bloqué sur une question.

Les camarades portent des noms de personnages du Seigneur des anneaux, jamais de peuples : la
Communauté d'abord (`frodon`, `sam`, `gandalf`…), puis d'autres personnages. Ces noms ne changent pas
quand le sujet change, contrairement à un nom tiré de la tâche.

La skill suppose `HERDR_ENV=1` et s'appuie sur la skill `herdr` pour la syntaxe du CLI.

### [`anneau-desktop`](skills/anneau-desktop/SKILL.md)

Le même rôle qu'`anneau-unique`, dans Claude Code Desktop au lieu de Herdr : les camarades sont des
sessions liées lancées par `start_session`, rangées sous l'anneau dans la barre latérale.

- **Le brief part dans l'appel** qui lance la session : plus de fichier ni de prompt d'une ligne.
  Les règles invariantes et `projets.local.md` restent ceux d'`anneau-unique`, cités par leur
  chemin.
- **Un camarade ne bloque jamais sur un écran** (question, mode plan) : l'anneau ne peut pas
  cliquer à sa place. Il finit son tour sur sa question, l'anneau lui répond par message.
- **L'app réveille l'anneau** quand ses camarades ont fini leur tour. `notify_when_idle` reste
  possible pour un camarade précis.
- **Archiver nettoie le worktree** : on vérifie dans git que le travail est commité, puis on
  archive sur le oui de l'utilisateur.
- **Ce qui manque par rapport à Herdr** : le mod camarade (ligne d'état, refus du `git push`) ne se
  charge pas, et `/compact` se tape à la main dans la session du camarade.

### [`commits-and-prs`](skills/commits-and-prs/SKILL.md)

Le défaut pour committer, rebaser et ouvrir une PR quand le repo ne fixe pas ses propres règles
(une skill locale ou un `.github/pull_request_template.md` passe devant).

- **Commits atomiques** gardés propres par rebase local, quelle que soit la stratégie de merge
  du remote : amend ou fixup + autosquash non interactif, jamais de merge de la base.
- **Messages** en anglais, conventional commits, corps court qui dit le pourquoi.
- **Corps de PR** en trois sections : « Ce que change cette PR pour l'utilisateur », sans jargon,
  « Comment tester », le parcours le plus court, et « TL;DR », technique, que l'agent tient à
  jour. Une édition reprend mot pour mot les deux premières telles que publiées.
- **Captures** rangées dans un dossier par PR, relues avant d'être annoncées.
- **Retours de review** : un commit correctif par-dessus, sans force-push.

### [`ci-parity`](skills/ci-parity/SKILL.md)

Rejoue en local les garde-fous CI qui décident du merge, lues dans les workflows du repo : filtres de
chemins scopés au diff, et les pièges où le local reste vert pendant que la CI passe au rouge
(lockfile périmé, deps de dev, garde-fous hors suite de tests, worktree sans stack).

### [`runtime-proof`](skills/runtime-proof/SKILL.md)

Prouve un changement en pilotant la vraie app locale, headless : ce qu'il faut savoir du projet
avant (URL, comptes, flags, reset), la séquence avant / action / rechargement / recoupement en
base, et les pièges (cache client sur `goto`, snapshot qui lit le DOM et pas la mise en page,
droits figés dans le token).

### [`diaporama`](skills/diaporama/SKILL.md)

Une vidéo de démo lisible à partir d'un script Playwright : une capture par étape, un anneau à
l'endroit du clic, une légende sous l'image, des fondus courts et un carton titre par partie. Pas
de curseur animé ni de problème de framerate. `slides.mjs` fournit `shot`, `click`, `title` et
`render`. Il faut `playwright-core` et `ffmpeg` avec `libx264`.

### [`dailysum`](skills/dailysum/SKILL.md)

Le daily prêt à coller dans Slack, une ligne par ticket : `✅ PROJ-123 - description courte :
Merged`. Le statut (WIP, CR, Merged) vient des PRs du repo courant, les reviews faites et les
commits sans ticket donnent quelques lignes en plus. Période par défaut : depuis le dernier jour
ouvré. Écrite pour macOS (`date -v`, `pbcopy`).

### [`tester-pr-studio`](skills/tester-pr-studio/SKILL.md)

Teste une PR de tt-studio (le plugin theTribe Studio) de bout en bout avant le merge, sur un vrai
Studio jetable et avec le plugin **de la branche**. Les tests unitaires ne voient pas ces PR : elles
changent des prompts, des hooks et des scripts.

- **Le banc de test** : un worktree au head distant de la PR, son plugin déployé en local, un
  Studio neuf dans `/private/tmp/studio-test-<k>` et un projet Jira de test.
- **La campagne** : des scénarios Étant donné / Quand / Alors. Ils viennent du ticket d'abord, un
  critère d'acceptance au moins par scénario, puis du test plan, du diff et des commits de
  correction. Chacun porte sa source, sa preuve et son contrôle de polarité inverse.
- **La sous-session** joue la campagne, dans une session neuve dont le cwd est le Studio. Elle est
  lancée selon le poste : un pane Herdr, une sous-session Claude Desktop
  (`mcp__ccd_session__start_session`), ou `claude -p` en terminal. Un sous-agent reste le dernier
  recours : il garde le cwd de la session, donc les scénarios qui le lisent ne sont pas testables.
- **Le rendu** : verdicts par SHA, et une section « Tests fonctionnels » dans le corps de la PR.

Aucune autre skill n'est requise : Herdr sert s'il est là. Le projet Jira de test se lit dans
`~/.config/tester-pr-studio/config.json` (`jira_site`, `jira_projet`, `notes`). S'il manque, la
skill demande le projet et écrit ce fichier. L'accord d'écriture se demande à part, à chaque
campagne. Les campagnes restent sur le poste, dans `campagnes/`, que le repo ignore ; celles des
PR fermées sont purgées au montage suivant.

## Les rules

[`rules/`](rules) contient des règles courtes chargées par toutes les sessions, là où une skill
ne serait lue qu'à la demande : n'arrêter que ses propres process, pas de `git stash` nu entre
worktrees, pas d'écriture Jira sans accord direct, la façon de rapporter une preuve, et la
vérification par un agent tiers de toute review et de tout code produit.

## Les mods

[`mods/`](mods) contient deux mods Claude Code pour l'anneau unique : `camarade` affiche la ligne
d'état d'un camarade sous son prompt et refuse son `git push` ; `anneau` affiche l'état des
camarades dans la session de l'anneau (bandeau, panneau `/camarades`, outil `camarades_etat`).
Ils s'installent dans `~/.claude/mods/`.

## Installation

```bash
git clone https://github.com/manuelLandreau/claude-skills
rsync -a claude-skills/skills/ ~/.claude/skills/
mkdir -p ~/.claude/rules && cp claude-skills/rules/* ~/.claude/rules/
mkdir -p ~/.claude/mods && rsync -a claude-skills/mods/ ~/.claude/mods/
```

Les skills, les rules et les mods sont alors disponibles dans toutes les sessions Claude Code.

Pour mettre la sauvegarde à jour depuis le poste, les versions locales étant déjà génériques :

```bash
for s in full-implem anneau-unique anneau-desktop commits-and-prs ci-parity runtime-proof diaporama dailysum tester-pr-studio; do
  rsync -a --delete --exclude='*.local.md' --exclude='.DS_Store' --exclude='campagnes' ~/.claude/skills/$s/ skills/$s/
done
rsync -a --delete ~/.claude/rules/ rules/
```

## Hypothèses d'environnement

Ces skills ont été écrites pour mon poste. `full-implem` s'appuie sur `gh` ou `glab`, et au
besoin sur `acli` et `wtm`. Si un outil manque, elle le signale et s'adapte : elle n'installe
rien.

Les preuves runtime passent par un MCP Playwright headless et isolé, déclaré au niveau
utilisateur à la place du plugin `playwright`, qui le lance sans argument (fenêtre visible,
profil partagé qui bloque les sessions parallèles) :

```bash
claude mcp add -s user playwright -- npx -y @playwright/mcp@latest \
  --headless --isolated --output-dir ~/.cache/playwright-mcp/out
claude plugin disable playwright@claude-plugins-official
```
