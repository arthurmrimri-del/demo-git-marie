# Journal TP 05

## Étape 3
Prédiction : on aura une liste des fetch et des push ? solution :
Solution : 

arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP5/demo-git-marie (main)
$ git remote -v
origin  https://github.com/arthurmrimri-del/demo-git-marie.git (fetch)
origin  https://github.com/arthurmrimri-del/demo-git-marie.git (push)

$ git branch -vv
  feature-a b4a6a0c Commitez le fichier txt dans la branch feature-a
  feature-b 8a00409 feature b
  feature-c 30fee9f commit du feature-c pour le ficheir txt sur la meme ligne
* main      2241b17 [origin/main: ahead 1] Renomme le journal du TP 04

Je vais retrouver la liste des dépots distants qui sont connus et avec -vv on aura quelque chose de + spécifique avec les branches reliée.


## Étape 4

```
$ git remote add ssh-origin git@github.com:arthurmrimri-del/demo-git-marie.git
$ git remote -v
origin  https://github.com/arthurmrimri-del/demo-git-marie.git (fetch)
origin  https://github.com/arthurmrimri-del/demo-git-marie.git (push)
ssh-origin      git@github.com:arthurmrimri-del/demo-git-marie.git (fetch)
ssh-origin      git@github.com:arthurmrimri-del/demo-git-marie.git (push)
```

4 lignes, 2 remotes.

Diagnostic : ssh -T git@github.com répondait "Permission denied (publickey)" parce qu'aucune clé SSH n'était ajoutée à mon compte GitHub. Corrigé en créant une clé (ssh-keygen -t ed25519) et en l'ajoutant dans Settings > SSH and GPG keys.

```
$ ssh -T git@github.com
Hi arthurmrimri-del! You've successfully authenticated, but GitHub does not provide shell access.
$ git fetch ssh-origin
From github.com:arthurmrimri-del/demo-git-marie
 * [new branch]      main       -> ssh-origin/main
```


## Étape 7
Prédiction (heure) : a 5:50 pm , j'ai fais le changement du readme.md

```
$ git pull
From https://github.com/arthurmrimri-del/demo-git-marie
   8cc4e73..b204cd7  main       -> origin/main
Updating 8cc4e73..b204cd7
Fast-forward
 README.md | 3 +++
 1 file changed, 3 insertions(+)
```

## Étape 8
Prédiction : non notée avant de lancer la commande.

```
$ git fetch
From https://github.com/arthurmrimri-del/demo-git-marie
   b204cd7..4721499  main       -> origin/main
$ git log --oneline --all --graph
* 4721499 (origin/main, origin/HEAD) Update README.md
* b204cd7 (HEAD -> main) Update README.md
* 8cc4e73 Ajoute le README
* 2241b17 Renomme le journal du TP 04
* a0e7361 (ssh-origin/main, ssh-origin/HEAD) Allège la mise en forme du journal
* 4f7f49f Complète le journal du TP 04
*   08aaa7c merge final entre le feature-c et le main en ayant enlevé les conflits
|\  
| * 30fee9f (feature-c) commit du feature-c pour le ficheir txt sur la meme ligne
| * 62939c5 modification fichier en feature-c
* | aa72e9b commmit du main avec modif sur la meme ligne que feature-c
* | 5297365 le commit du main par rapport au feature-c
|/  
*   ef898c7 Merge branch 'feature-b'
|\  
| * 8a00409 (feature-b) feature b
| * 301c771 Fichier txt de la feature-b
* | 80a09a0 un commit sur main, sur un autre fichier
* | 85a13fd test'=
|/  
* b4a6a0c (feature-a) Commitez le fichier txt dans la branch feature-a
* ee6f117 Commit de la question 1 du Socle
```

Le nouveau commit 4721499 est sur origin/main, mais pas encore sur main.

```
$ git pull
Updating b204cd7..4721499
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)
```

## Approfondissement

## Étapes 9 et 10

A = demo-git-marie, B = demo-git-B (second clone).
Commit X = ff29df5 "mauvais msg", poussé par A, récupéré par B avec git pull.

## Étape 11

Après git commit --amend (X devient X' = 9dd43bb) :

```
$ git push
To https://github.com/arthurmrimri-del/demo-git-marie.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/arthurmrimri-del/demo-git-marie.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

## Étape 12

B crée IDEES.md, commit B1 = 0916269, poussé sur GitHub.

## Étape 13

Prédiction : non notée avant de lancer la commande.

```
$ git push --force-with-lease
To https://github.com/arthurmrimri-del/demo-git-marie.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'https://github.com/arthurmrimri-del/demo-git-marie.git'
```

## Étape 14

```
$ git fetch
From https://github.com/arthurmrimri-del/demo-git-marie
   ff29df5..0916269  main       -> origin/main
$ git log --oneline --graph --all
* 0916269 (origin/main, origin/HEAD) Ajoute IDEES.md
* ff29df5 mauvais msg
| * 9dd43bb (HEAD -> main) Met à jour le README
|/  
* 4721499 Update README.md
* b204cd7 Update README.md
* 8cc4e73 Ajoute le README
* 2241b17 Renomme le journal du TP 04
```

Sort de B1 : après ce fetch, origin/main connaît B1, donc un nouveau git push --force-with-lease serait accepté et effacerait B1 de GitHub.

## Étape 15

```
$ git rebase origin/main
warning: skipped previously applied commit 9dd43bb
hint: use --reapply-cherry-picks to include skipped commits
hint: Disable this message with "git config set advice.skippedCherryPicks false"
Successfully rebased and updated refs/heads/main.
$ git push
Everything up-to-date
```

X' a été sauté car il contient le même changement que X, déjà sur GitHub : la correction du message est perdue.
Il fallait corriger le message avec --amend à l'étape 10, avant le premier git push.

## Étapes 16 à 18

Issue : https://github.com/arthurmrimri-del/demo-git-marie/issues/1 (label documentation, milestone TP 05)
Commit : https://github.com/arthurmrimri-del/demo-git-marie/commit/e27b123768007244687fd47c186bccebee705d74 (message "Ajoute le journal du TP 05, Closes #1", #1 s'affiche en lien et l'issue s'est fermée seule)

L'issue #1 fermée par le commit e27b123, avec son label et son milestone :

![Issue #1 fermée par le commit e27b123](issue-1-fermee.png)
