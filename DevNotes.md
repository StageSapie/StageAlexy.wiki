# Notes sur le développement

## usage git
git clone
git pull
git commit
git push

## config php
display_error = On # dans le php.ini

## Include head

au départ, on inclut head.php en affectant une variable dans la page appelante (là où on écrit l'include).

C'est pas top car si on oublie, au mieux ya une erreur, au pire on sait pas ce qui se passe.

2 solutions possibles:

1. dans head.php, tester que la variable a été correctement affectée, et si non, faire qque chose (par exemple une valeur par défaut)

2. créer une fonction php, getHead($title)  que l'on appellera à la place de l'include.

