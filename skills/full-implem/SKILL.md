---
name: full-implem
description: >
  Use when carrying a subject all the way from its statement to a draft pull request in one
  prompt: a ticket key (PROJ-1058), a PR/MR number or URL to pick up or improve, a branch, or
  just a described change, including when the ticket does not exist yet or is too thin to code
  from. Also when reviews keep producing findings or the scope keeps drifting past the ticket.
argument-hint: <clé de ticket | PR | branche | contexte libre, tout optionnel et auto-détecté>
---

Communique en français du premier au dernier message, y compris le rapport final et les
messages à une session coordinatrice. Dense, sans énumérer les micro-étapes. Commandes, chemins
et identifiants techniques inchangés.

## Le principe

Un prompt, une PR draft relisable, sans que l'utilisateur ait à valider quoi que ce soit en
route. Les deux pathologies de cette chaîne sont des findings qui n'en finissent pas et un scope
qui déborde, et elles ont la même cause : rien n'est gelé.

Ici l'analyse produit un plan, un agent tiers essaie de le démolir, puis le plan est gelé sur
disque et **fait autorité jusqu'à la fin du run**. Personne ne l'approuve : la contre-expertise
tierce remplace la validation humaine. Toute question de périmètre se tranche en relisant ce
fichier, jamais la conversation. Ce qui n'y est pas est hors scope, même si c'est une bonne idée,
même si la review a raison.

### Les seuls arrêts du run

1. Fin de reconnaissance : un prérequis que seul l'utilisateur détient (SSO, CAPTCHA, accès
   distant, migration sur une base partagée, outil à installer). Une seule question groupée,
   maintenant, pas en phase 7. Ce que tu peux poser toi-même ne se demande pas : un mot de passe
   introuvable se réinitialise sur une base propre au worktree (`wtm`), et se dit au rapport ;
   sur une base partagée, il rejoint la question. Les questions des skills déléguées
   (`runtime-proof`, `wtm`) se posent ici ; celles que seule l'analyse révèle, une fois, à la
   fin de la phase 2, avant le gel. PR/MR d'un autre auteur que l'utilisateur : pousser sur sa
   branche se demande ici.
2. Fin d'analyse : le sujet ne se reproduit pas, est déjà corrigé, ou le ticket est obsolète.
   Tu t'arrêtes avec la preuve.
3. Pas de cible détectable, ou deux comportements visibles par l'utilisateur final entre
   lesquels ni le ticket, ni le code, ni le contexte libre ne tranchent. Une question. Si le
   contexte libre dit d'être autonome, prends l'option la plus conservatrice et écris-la sous
   `Décisions prises` dans le plan.
4. Blocage : le plan s'avère faux (phase 3), une boucle de fix ne converge pas, la forge refuse
   le push, ou un conflit de rebase ne se résout pas avec un diff final identique.

Hors de ces quatre cas, tu ne demandes rien : tu décides, tu l'écris dans le plan, tu avances.
La question Jira de fin n'est pas un arrêt : le travail est déjà livré.

**Qui peut autoriser quoi.** Invoquer `/full-implem`, que ce soit l'utilisateur ou une session
coordinatrice, vaut accord pour les commits, le push, la PR draft et la résolution des fils de
review corrigés. Une écriture Jira, elle, exige un texte que l'utilisateur a tapé lui-même. Tu
es lancé par une coordinatrice quand ton premier message vient d'une autre session (brief,
message d'agent) ; dans le doute, traite-le comme un brief. Tes questions remontent alors par
elle, qui les pose à l'utilisateur au lieu d'y répondre, et la question Jira de fin lui revient.

### Les relectures, et quel niveau où

`/simplify` **applique** de la qualité (reuse, simplification, efficiency, altitude), pas de
chasse aux bugs. On relit son diff, pas sa sortie.

`/code-review` **rapporte** de la correctness :

| Passe | Niveau | Pourquoi |
|---|---|---|
| Première passe finale (phase 5) | `high` | la seule où une couverture large paie ; la contre-vérification tierce et le plan absorbent le bruit |
| Diff des fix, à toutes les phases | `medium` | en `high`, la boucle « rien de nouveau » ne converge pas |

`xhigh` et `max` sur-signalent sans vérifier : la taille de la liste suit la molette, pas le
code. `/code-review --fix` non plus : il applique sans passer par le tiers ni par le filtre du
plan. Le niveau est collant : **écris-le à chaque appel**.

**Toute boucle de fix, où qu'elle soit**, suit la même mécanique : findings rejugés par un agent
tiers, correction de ce qui est `CONFIRMED` et dans le plan, `/code-review medium` sur le seul
diff des fix, findings de nouveau rejugés, trois passes au plus. Un finding `PLAUSIBLE`, ou
`CONFIRMED` mais hors plan, va sous `Reporté` avec son verdict.

**Forme des corrections.** Tant que personne n'a relu la PR : `git commit --fixup=<sha de la
tranche>`, fondus en phase 9. PR déjà relue par un humain (une review ou un commentaire d'une
autre personne que l'utilisateur, bots et notes système exclus : `gh pr view --json
reviews,comments`, `glab mr view --comments`) : commits correctifs par-dessus, partout, sans
rebase ni force-push
(`commits-and-prs`, « Retours de review »).

## L'argument unique

Tout ce qui suit `/full-implem` est un seul texte libre. Détecte dedans, dans cet ordre :

| Motif trouvé | Interprétation |
|---|---|
| `[A-Z][A-Z0-9]+-[0-9]+`, y compris dans une URL Jira | clé de ticket, **mode ticket** |
| URL `…/pull/<n>` ou `…/merge_requests/<n>` | **mode reprise** sur cette PR/MR |
| entier nu de 1 à 6 chiffres, en tête du texte | numéro de PR/MR sur la forge du repo, **mode reprise** |
| un nom de branche qui existe en local ou sur `origin/` | **mode reprise** sur cette branche |
| tout le reste | **contexte**, contraignant, à respecter à la lettre |

Une cible par run. Plusieurs clés : la première est la cible, les autres du contexte. Rien de
détectable : déduis la cible de la branche courante et du diff vs la base ; sur la branche par
défaut avec un diff vide et un contexte libre vide, demande, sinon avance.

En cas de contradiction, **le contexte libre écrase le ticket** et les choix par défaut de ce
skill, jamais sa section « Jamais ». Ne fais jamais confirmer une détection évidente :
annonce-la en une ligne et enchaîne.

```
/full-implem PROJ-1058
/full-implem PROJ-1058 garde le scope, pas de refacto du modal, KISS
/full-implem 1431 finis juste la review et la PR
/full-implem le bouton export ne rend rien sur Safari, crée le ticket
/full-implem ABC-650 en worktree, front seulement
```

**Mode reprise** : le code existe déjà, la PR peut-être aussi. L'analyse part du ticket, du corps
de la PR, du diff, des fils de review non résolus et du dernier pipeline de la forge. **Le diff
existant de la branche est dans le scope** : ses fichiers entrent dans la liste du plan, la
passe qualité et la review le couvrent, ses défauts se corrigent. Chaque fil de review non
résolu devient une entrée du plan s'il tient dans le ticket, sinon il va sous `Reporté` et le
rapport le nomme. Le plan liste en plus ce qui reste à écrire ; s'il n'y a rien, la phase 3 est
sautée.

## Phase 0. Reconnaissance

Une passe, en parallèle. N'installe jamais rien : si un outil manque, dis-le et adapte-toi.

- **Forge** : `gh` si le remote est GitHub, `glab` si GitLab. Aucune des deux : pas de PR, tu
  l'annonces maintenant.
- **Identité git** : `git config user.email` doit être celle des commits récents de
  l'utilisateur sur ce repo (`git log --author=<nom> --format=%ae -5`), sinon la forge refusera
  le push. Divergence : la correction (`git config user.email <celle des commits récents>` au
  niveau du repo) entre dans la question groupée de l'arrêt 1.
- **Tracker** : `acli jira` s'il est installé et authentifié, sinon le MCP Atlassian, sinon la
  clé n'est qu'une étiquette.
- **Conventions du projet**, toutes lues, pas survolées : `CLAUDE.md` et `AGENTS.md` (racine et
  dossiers touchés), `.claude/rules/`, `.claude/skills/`, `.claude/agents/`. Repère les skills
  de garde-fous CI, de commits/PR, de pilotage navigateur, et **les agents de review du
  projet**, qui tourneront en phase 5. Lis les `description:`, les noms varient. Une skill du
  repo qui couvre une phase passe devant la skill globale de cette phase.
- **Commandes de test et de lint** : CLAUDE.md, puis README, puis les manifestes.
- **Base** : celle de la PR si elle existe, sinon `develop` s'il existe, sinon la branche par
  défaut (`commits-and-prs`). `git fetch`, puis une nouvelle branche, ou celle d'un worktree
  qui n'a encore aucun commit, part de `origin/<base>`.
- **Préflight runtime**, dès qu'un comportement observable est probablement touché : celui de
  la skill `runtime-proof` (ou de la skill navigateur du repo), maintenant et pas en phase 7.
  Stack debout, comptes de chaque persona, mot de passe trouvable dans le repo, ses seeds ou
  le fichier local que l'utilisateur a désigné. Ce qui manque rejoint la question unique de
  l'arrêt 1.

### Worktree

Session déjà dans un worktree (Desktop, `claude --worktree`) : travaille dedans. Sinon, crée-en
un seulement si l'arbre courant est sale sur une autre branche, si le contexte libre le demande,
ou si une autre session occupe la stack. Dans les deux cas, si le runtime est nécessaire et que
le repo est au registre `wtm`, **invoque la skill `wtm`** pour la stack isolée. Hors registre :
ne l'y ajoute pas, dis-le, et sers le code du worktree en lançant ses propres serveurs de dev.
Jamais de preuve sur une stack qui sert le checkout principal : elle montre l'ancien code.

## Phase 1. Analyse

C'est la phase qui fait la qualité du reste. Lis tout avant de décider quoi que ce soit.

- **Le ticket en entier** : description, critères, commentaires, tickets liés, PR/MR qui le
  citent déjà, fermées et mergées comprises (`gh pr list --state all --search <clé>`,
  `glab mr list --all --search <clé>`). Une MR existante ou dépendante change le plan.
- **Toujours pertinent ?** Bug : reproduis-le sur la base, par un test qui échoue ou par le
  runtime. Feature : vérifie qu'elle n'existe pas déjà. Non reproductible ou déjà fait : arrêt 2.
- **Le flux réel, de bout en bout** : du point d'entrée (route, écran, commande) jusqu'à la
  persistance. `grepai search` / `grepai trace callers` si son index est peuplé, sinon grep.
  **Tous les appelants** de chaque fonction que tu vas toucher : un correctif dans la fonction
  partagée vaut mieux qu'un garde par appelant. Pour une lecture large, des sous-agents
  `Explore` en parallèle.
- **L'histoire** des lignes touchées : `git log -L` ou `git blame` sur les zones clés. Un garde
  ajouté exprès ne se retire pas par mégarde.
- **Les tests existants** de la zone : où ils sont, comment ils s'écrivent, ce qu'ils couvrent.

**Ticket absent ou trop mince pour coder** : rédige-le, c'est la spec du run. Contexte en deux
lignes, critères d'acceptance numérotés et vérifiables (Étant donné / Quand / Alors), hors
périmètre. Il entre tel quel dans le plan. Le pousser dans Jira est une écriture : seulement si
l'utilisateur l'a tapé lui-même dans l'invocation (« crée le ticket », « mets le ticket à
jour »), et par la route ADF de la rule Jira du Studio (acli, gabarits
`resources/jira-adf-templates.json` du plugin). Sinon tu le proposes à la fin.

## Phase 2. Plan, contre-expertise, gel

Le plan contient, dans cet ordre et sans exception :

1. **Objectif**, une phrase.
2. **Critères d'acceptance**, numérotés (ceux du ticket, ou ceux que tu as rédigés).
3. **Dans le scope**, 3 à 6 puces.
4. **Hors scope**, 3 à 6 puces nommées. C'est la section qui fera taire la review en phase 5.
5. **Tranches**, une ligne chacune, avec **la liste des fichiers ou dossiers qu'elle touchera**
   et **le test qui prouve chaque critère qu'elle couvre**. Plus de 50 fichiers au total : des
   PR empilées, une par groupe de tranches, chacune basée sur la branche de la précédente.
6. **Preuve runtime** : quel écran, quel parcours, quel compte, quelle donnée.
7. **Décisions prises** : ce que tu as tranché seul, une ligne chacune.

**Contre-expertise.** Un sous-agent neuf (`Agent`, jamais `fork`) reçoit le ticket, le contexte
libre, le plan et l'accès au code, avec la mission de **réfuter** le plan : appelant oublié,
mauvaise couche, critère sans test, tranche mal découpée, hors-scope trop maigre, convention du
projet ignorée. Rejuge chaque objection en relisant le code, corrige le plan pour celles qui
tiennent. Une seule passe.

Écris-le alors dans `.full-implem/<cible>.md`, avec une section `Reporté` vide en fin de
fichier, et ajoute `.full-implem/` au fichier que donne `git rev-parse --git-path info/exclude`
(dans un worktree, `.git` est un fichier) : le contrôle de scope ne le voit pas et il ne part
dans aucun commit. Annonce-le en cinq lignes au plus (objectif, tranches, hors scope, chemin du
fichier) et enchaîne sans attendre. Relis ce fichier au début de chaque phase suivante : ne te
fie pas à ton souvenir du plan.

## Phase 3. Implémentation par tranches

Une tranche = une entrée du plan. Pour chacune :

1. **Test rouge d'abord** pour chaque critère qu'elle couvre, quand le projet a de quoi tester
   cette couche. Bug : le test de régression échoue sur la base avant le correctif, c'est le
   contrôle de polarité. Un test écrit après le code et jamais vu rouge ne prouve rien.
2. Coder, tests de la tranche au vert, suite de la zone au vert.
3. **Contrôle de scope** : `git status --porcelain` (il voit aussi les fichiers créés, que
   `git diff` ignore) comparé à la liste du plan. Un fichier hors liste est soit mécaniquement
   imposé (import, type généré, migration), gardé en le disant en une ligne, soit **révoqué**
   (`git restore` s'il est suivi, supprimé si tu viens de le créer) et noté sous `Reporté`.
   Aucun « tant qu'on y est », aucun renommage d'opportunité, aucune abstraction absente du
   plan. Un formateur qui déborde sur d'autres fichiers est révoqué de la même façon.
4. **Agent `bug-hunter` sur le diff non commité de la tranche**, findings rejugés par un agent
   tiers. Ce qui est `CONFIRMED` et dans le plan se corrige dans la tranche, avant son commit :
   c'est la seule exception à la boucle de fix, il n'y a ni fixup ni passe `medium` à ce
   niveau. Plus de six findings confirmés : la tranche était trop grosse, redécoupe-la ; un
   redécoupage qui garde la même liste de fichiers n'est pas un ajout de tranche.
5. Commit atomique.

**La liste des tranches ne grossit pas.** Une tranche de plus est du scope creep : note-la sous
`Reporté`. Deux ajouts ou plus : arrêt 4, le plan était faux.

## Phase 4. Passe qualité

`/simplify`, **une seule fois**, sur la branche entière, cadré sur les fichiers du plan. Elle ne
se saute pas, même si une tranche « a déjà fait le ménage ».

**Passe commentaires, dans la même phase.** Extrais les lignes de commentaire ajoutées
(`git diff <base>...HEAD -U0`, lignes `+` qui commencent par `#`, `//`, `/*`, `"""`, `*`) et
juge-les une par une. Garde un commentaire seulement si tu peux nommer la chose précise qu'un
relecteur comprendrait de travers sans lui. Supprime ce qui raconte le diff, narre un garde ou un
fallback, répète l'assertion d'un test, restitue une signature, ou redit une raison déjà écrite.
Plus de trente lignes de commentaire ajoutées sur un correctif : tu as commenté ton raisonnement.

Les modifications repassent par le contrôle de scope de la phase 3, puis partent en
corrections (voir « Forme des corrections »), une par tranche touchée.

## Phase 5. Review finale

Relis le plan gelé. Puis, **dans un seul message, en arrière-plan**, les agents :

- `bug-hunter` et `history-analyzer` sur `git diff <base>...HEAD` ;
- un sous-agent neuf chargé d'une revue sécurité du même diff (injection, autorisations,
  secrets, entrées non validées), avec la base donnée explicitement ;
- chaque agent de review du projet repéré en phase 0, et `clean-architecture-guardian` /
  `ddd-guardian` si le projet suit ces architectures (couches domaine / application /
  infrastructure, ports et adapters).

Pendant qu'ils tournent, dans le fil principal : `/code-review high --max-findings default` avec
la branche locale courante pour cible (jamais le numéro de PR, qui ignore les commits non
poussés), et « Dans le scope » et « Hors scope » dans le prompt. Puis dédoublonne le tout.

**Contre-vérification** : un sous-agent neuf reçoit les findings, le plan gelé, la commande
pour obtenir le diff et l'accès au code, avec la mission de réfuter chacun
(rule `verification-tierce`). Verdict par finding : `CONFIRMED`, `PLAUSIBLE` ou réfuté, avec la
preuve. Ce n'est jamais toi qui rejuges à sa place, même quand les findings reviennent sans
verdict : relance le tiers.

**Pas de quota de findings, ni plancher ni plafond.** Zéro est le résultat attendu d'une branche
propre ; douze pertinents se corrigent tous. Puis la boucle de fix, avec deux précisions ici :
la `high` compte dans les trois passes, et une passe qui remonte du neuf hors du périmètre des
fix est un arrêt 4 (le plan était faux). À la troisième passe sans convergence, tu rends les
findings restants avec sévérité et option corriger / reporter.

## Phase 6. Garde-fous mécaniques

Sur l'arbre final, après la review et ses fix : la skill de garde-fous CI du repo, sinon
`ci-parity`. Rouge, tu répares, par la boucle de fix.

## Phase 7. Preuve runtime

Obligatoire dès que le diff de la branche change un comportement observable, sur l'arbre
final : un écran
au navigateur, une API, un e-mail, une tâche ou une donnée en base par `curl`, SQL ou logs comme
le décrit `runtime-proof`. Une suite verte n'est pas une preuve runtime, et sans elle la tâche
n'est pas finie.

La skill navigateur du repo, sinon `runtime-proof`, headless sauf connexion SSO humaine. Joue le
parcours du plan, **avant** (sur la base, ou l'état qui reproduit le bug) puis **après**, dans
l'app réelle avec ses vraies API et ses vraies données. Jamais de stub, de mock réseau ni de
donnée inventée pour faire passer un écran : une preuve sur des stubs est une preuve absente. Un
« avant » ne se remplace pas par un test unitaire. Un parcours que seul l'utilisateur peut
débloquer (SSO, CAPTCHA, accès distant refusé à l'arrêt 1) se rapporte **bloqué**, avec la
commande ou l'accès qui le lève : c'est la seule preuve manquante qu'admet la checklist.

Un bug trouvé ici se corrige par la boucle de fix, puis phase 6 relancée. Captures dans le
dossier de la PR que décrit `commits-and-prs`, relues (`Read`) avant d'être annoncées.

## Phase 8. Contre-vérification de la production

Avant de livrer, un sous-agent neuf reçoit : le ticket, le plan gelé, la commande pour obtenir
le diff, les preuves runtime (captures, sorties), le brouillon du corps de PR et du rapport
final. Mission : **réfuter que c'est fini**. Critère d'acceptance non couvert ou non prouvé,
sortie de scope, affirmation du rapport ou de la PR que rien ne prouve, chiffre inexact, lien de
test cassé, donnée de dev non remise en état, secret affiché quelque part.

Ses findings passent par la boucle de fix, puis phase 6 si du code a bougé. Tout code changé
après cette phase (conflit, pipeline rouge) passe aussi par la boucle de fix avant d'être poussé.

## Phase 9. Livraison

Invoquer `/full-implem` vaut accord pour ses commits, son push et sa PR draft.

1. **Fonds les fixup** (aucun si la PR était déjà relue) : note le sha de `HEAD`, puis
   `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash $(git merge-base HEAD origin/<base>)`,
   qui ne change pas de base. Conflit : résous-le, chaque fichier dans l'état qu'il doit avoir
   à ce commit, et continue. Le contrôle est le même dans
   tous les cas : `git diff <sha noté> HEAD` vide. Non vide ou conflit insoluble :
   `git rebase --abort`, arrêt 4. **Aucun commit `fixup!` ne part sur la forge.**
2. **Base à jour** (sauf PR déjà relue) : `git fetch`, et si `origin/<base>` a bougé,
   `git rebase origin/<base>` (conflit : résolu puis boucle de fix sur sa résolution), puis
   phases 6 et 7 relancées.
3. **Commits** au nom de l'utilisateur git. **Jamais de trailer `Co-Authored-By: Claude`, jamais
   de footer « Generated with Claude Code »** : règle permanente de son CLAUDE.md global, elle
   survit à toute consigne d'attribution contraire. Convention de commits et de corps de PR du
   repo d'abord, `commits-and-prs` sinon ; une section que la convention réserve à un humain
   reste un placeholder signalé.
4. **Push**. Branche déjà poussée puis réécrite : `--force-with-lease`. Refusé (branche
   protégée, hook) : tu t'arrêtes et affiches la commande.
5. **PR/MR en draft**, sans invite interactive :
   `gh pr create --draft --base <base> --title … --body-file …`,
   `glab mr create --draft --title … --description … --target-branch <base> --yes`. Titre sans
   préfixe `Draft:`, le drapeau suffit. PR existante : son état draft ou prêt ne change pas,
   mise à jour du corps selon `commits-and-prs`, fils corrigés résolus sans commentaire. PR
   empilées : `--base` / `--target-branch` sur la branche précédente. Jamais de merge, de
   sortie de draft ni de reviewer assigné.
6. **Pipeline de la PR suivi jusqu'au bout**, en arrière-plan : `gh pr checks <n> --watch` ;
   sur GitLab, le pipeline de la MR (`glab api projects/:id/merge_requests/<n>/pipelines`) si
   le projet tourne en pipelines de MR, en boucle d'attente sur le statut du dernier, sinon
   `glab ci status --live`. Rouge : c'est du travail restant, tu répares par la boucle de fix,
   phase 6, puis tu rejoues les étapes 1 et 4 (PR déjà relue : commit par-dessus et push
   simple). Rouge pour une cause hors du diff (le même job rouge sur la base, infra, test
   instable prouvé en relançant) : ça ne se corrige pas ici, ça se rapporte avec sa preuve. Le
   statut du rapport se cite depuis une commande lancée juste avant de l'écrire.

« sans PR », « pas de push » ou « stop avant le push » dans le contexte libre : tu t'arrêtes
après les commits et tu affiches la commande prête.

## Checklist de sortie

Relis le plan gelé et vérifie ligne à ligne : chaque critère prouvé ou explicitement reporté,
tranches livrées, passe qualité et passe commentaires faites, review finale convergée avec ses
findings rejugés par un tiers, garde-fous verts sur l'arbre final, preuve runtime réelle (ou
bloquée au sens de la phase 7), contre-vérification de la phase 8 passée, aucun `fixup!`
poussé, PR draft ouverte, pipeline vert (ou rouge hors diff, prouvé). Une case non cochée n'est pas un point du rapport, c'est du travail : reprends la phase.

Un `/goal` posé avant le run avec la même condition est plus fort, il empêche réellement l'arrêt :

```
/goal PR draft ouverte sur PROJ-1058, pipeline vert, preuve runtime réelle ou blocage nommé, scope du plan tenu
/full-implem PROJ-1058
```

## Le rapport final

Le dernier message du run, en français, y compris quand une session coordinatrice t'a lancé :
elle le relaie, elle ne le réécrit pas. Trois parties dans cet ordre, puis la question Jira.

**1. Récap technique**, une ligne par élément : cible, branche (et worktree), tranches livrées,
ce que la passe qualité a changé, garde-fous et pipeline, preuve runtime et emplacement des
captures, review sous la forme `N trouvés / R réfutés / M corrigés / K reportés` (zéro trouvé est
normal), sorties de scope révoquées, chemin du plan gelé, URL de la PR. Chaque nombre est mesuré,
pas estimé. Les findings corrigés ne s'énumèrent pas, ils sont dans les commits.

**2. Ce que fait ce ticket**, deux ou trois phrases sans nom de fichier ni de fonction : le
symptôme métier, puis ce que la branche change.

**3. Comment tester simplement**, un parcours que l'utilisateur suit dans son navigateur sans te
redemander quoi que ce soit :

- l'URL exacte de la stack locale, **ouverte par toi juste avant** (elle répond, pas de 500), le
  compte, et son mot de passe si c'est toi qui l'as posé ;
- le piège de compte ou de droits rencontré pendant la preuve, s'il y en a un ;
- la donnée de test qui existe déjà, avec son identifiant et l'URL directe de sa fiche ;
- les clics dans l'ordre, le rechargement, et ce qu'on doit voir, en valeurs concrètes ;
- **le cas qui échouait avant, nommé comme tel**, et comment le revoir (`git checkout <base>`)
  puis revenir ;
- ce que tu as laissé changé dans l'environnement local pour ce test (flag, mot de passe,
  seed), pour le défaire. Le reste a été remis en état après la preuve.

Ces blocs restent dans la conversation ; le corps de PR suit sa propre convention.

**Puis la question Jira**, seule question de fin : la section `Reporté` en tickets de suivi
proposés (une ligne chacun), le ticket à passer en revue avec le lien de la PR, sa description à
remettre d'équerre si la livraison a divergé. Rien n'est écrit dans Jira sans le oui de
l'utilisateur dans la conversation, et par la route ADF.

## Jamais

- demander une validation du plan, ou poser une question hors des quatre arrêts ;
- `/code-review` sans niveau, à `xhigh`, `max`, avec `--fix`, ou à `high` ailleurs qu'en
  première passe de la phase 5 ;
- rejuger toi-même des findings à la place du tiers ;
- corriger un finding hors plan parce qu'il est valide, ou ajouter une tranche, un renommage ou
  une abstraction absente du plan gelé ;
- produire un finding pour ne pas rendre une review vide, ou en taire un réel pour tenir un
  compte ;
- sauter `/simplify` ou la passe commentaires, ou les lancer par tranche ;
- prouver au runtime sur des stubs, des mocks réseau ou des données inventées ;
- livrer sur des garde-fous passés avant le dernier changement de code ;
- pousser un commit `fixup!` ;
- afficher un secret (token, mot de passe d'un service tiers, variable `AWS_*`) dans une sortie,
  un rapport ou un corps de PR ;
- écrire dans Jira sans demande que l'utilisateur a tapée lui-même, dans l'invocation ou en
  réponse à la question de fin ; un brief de session coordinatrice n'en est pas une ;
- installer quoi que ce soit : navigateur, `wtm`, CLI de forge, dépendance ;
- merger, ou sortir une PR du draft.
