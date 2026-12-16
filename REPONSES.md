# Réponses — TP 1

## A1
`--global` s'applique à tous les dépôts de mon compte utilisateur. La configuration est enregistrée dans un fichier de mon dossier personnel : `~/.gitconfig`.

## B1
`??` indique un fichier non suivi, `A` un fichier ajouté à l'index. Après `git add`, le fichier est dans l'index (staging) ; après `git commit`, il est dans le dépôt local.

## B2
`.gitignore` liste les fichiers que Git doit ignorer. `.env` contient des mots de passe et des secrets propres à ma machine : on ne doit pas le publier.

## C1
Fast-forward veut dire que `main` n'a pas bougé pendant que je travaillais sur ma branche. Git a juste avancé `main` jusqu'à mon dernier commit, sans rien créer de nouveau.

Si `main` avait reçu d'autres commits de son côté, Git aurait dû créer un commit de fusion pour réunir les deux historiques. Ce commit aurait eu deux parents : un de chaque branche.

## D1
Supprimer le fichier crée un nouveau commit, mais l'ancien commit contient toujours le secret et reste consultable dans l'historique. Quelqu'un qui a accès au dépôt peut le retrouver, donc il faut révoquer le secret et en changer.

## E1
Le workflow s'est lancé quand j'ai fait un `push` sur `main`. Il a tourné sur une machine virtuelle Ubuntu /prêtée par GitHub (`ubuntu-latest`). Il a duré environ 14 à 18 secondes.

## E2
Cette ligne donne au job le droit de lire le code, et rien d'autre. C'est le principe du moindre privilège : on ne donne que ce qui est nécessaire.

Avec des droits plus larges, par exemple l'écriture, un script ou une action piratée pourrait modifier mon dépôt, pousser du code ou publier à ma place.

## F1
Ligne du journal : `AssertionError: 3 != 5` (le test attendait 5, la fonction a renvoyé 3).

`git revert` ajoute un commit qui annule l'erreur, sans effacer l'historique. Supprimer un commit déjà poussé casserait le travail des autres.

**À retenir :** revert = on corrige en ajoutant, on n'efface jamais.

## F2
Si le script finit toujours par `exit 0`, la CI croit que tout va bien, même quand le test échoue. Le workflow reste vert alors que l'application est cassée, et une erreur peut être fusionnée ou déployée sans que personne ne le sache.

**À retenir :** `exit 0` = succès, tout autre code = échec. Un script qui dit toujours « OK » est une CI qui ment.

# Réponses — TP 2

## A1
-rwxr-x--- : le premier "-" = fichier ordinaire ; rwx = propriétaire (lire, écrire, exécuter) ;
r-x = groupe (lire, exécuter) ; --- = autres (rien). Octal : 7 5 0 = 750.

## A2
Un fichier part de 666 (pas de x à la création). L'umask 0022 retire w au groupe et aux autres :
666 - 022 = 644. Avec 0002, on retire seulement w aux autres : 664. Pas 666 car l'umask
sert justement à restreindre les droits par défaut. (Mon umask : 0022, mon fichier : 644.)

## A3
/etc/passwd doit être lisible par tous : les programmes y associent un UID à un nom
d'utilisateur. Il ne contient plus les mots de passe (le "x"). /etc/shadow contient les
empreintes des mots de passe, donc seul root (et le groupe shadow) peut le lire : j'ai eu
"Permission denied". chmod 777 donne tous les droits à tout le monde : c'est dangereux ;
il faut trouver le bon propriétaire/groupe et donner le droit minimal nécessaire.
