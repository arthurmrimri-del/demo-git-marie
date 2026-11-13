# Le journal du TP4 pour le Merge

## étape 1 : faire le dossier pour commencer le TP4 : 

On fait un dossier dans le TP4 "merge-lab", et dedans on met un git init pour le github.

## étape 2 : faire un premier switch dans une branch :

```
git switch -c feature-a, ajoutez une ligne, commitez.
```
Cette commande permet de créer une branch a coté du main. On met la balise -c pour pouvoir créer cette nouvelle branch au cas ou elle n'existait pas.

## étape 3 : revenir sur le main et faire le merge

Apres avoir fait un commit dans la branch feature-a, on va aller dnas le main puis faire un :
```
git switch main
```
```
git merge feature-a
```


avant de fairfe la commande on devait regarder si il y avait des choses en attente:

```
arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP4/merge-lab (main)
$ git lg
* b4a6a0c (feature-a) Commitez le fichier txt dans la branch feature-a
* ee6f117 (HEAD -> main) Commit de la question 1 du Socle

arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP4/merge-lab (main)
$


arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP4/merge-lab (main)
$ git log
commit ee6f1179ba6e429b1211314a75ef07efaadeb74b (HEAD -> main)
Author: arthrima <amarie.ing2028@esaip.org>
Date:   Fri Nov 13 11:04:54 2026 +0100

    Commit de la question 1 du Socle

arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP4/merge-lab (main)
$

```
On voit bine que l'on est sur le main mais qu'il y a un petit commit dans le feature-a qui a été fait.


Après avoir fait le merge :

```
arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP4/merge-lab (main)
$ git merge feature-a
Updating ee6f117..b4a6a0c
Fast-forward
 fichier.txt | 5 +++++
 1 file changed, 5 insertions(+)

arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP4/merge-lab (main)
$ git lg
* b4a6a0c (HEAD -> main, feature-a) Commitez le fichier txt dans la branch feature-a
* ee6f117 Commit de la question 1 du Socle

arthu@4rthur UCRT64 ~/OneDrive - Groupe ESAIP/ING_4/DevOps/TP4/merge-lab (main)
$
```
## On va avoir une Fast Forwarding parce que le Main n'avait pas de modification donc on passe direct a une autre version.

![alt text](image.png)

