# Comment les structures fonctionnent

> Pour que les structures fonctionnent correctement assurez-vous que le plugin dispose du dossier "structures" dans le dossier de configuration. C'est ici que les fichier .dat contenant vos structures seront enregistrés.
> Chaque structure est limité à 1728 blocs (en comptant les blocs d'air).
La création d'une structure est la premiere étape pour la création de vos machines. Une structure se compose d'un ou plusieurs bloc enregistré comme un tout.
Il existe 6 commandes pour manipuler les structures en tant qu'administrateur (ces commandes n'ont pas encore de permissions propres mais seul les opérateurs peuvent les utiliser.

>**Chaque commande débute par /custommachines (ou /cm) les éléments en MAJUSCULES sont des arguments obligatoires, ceux entre (parenthèses) sont facultatif**
## /cm tool
Permet de se donner un outils qui servira à la selection des 2 extremités de la structure
Faîtes un clique droit pour le point 1 et gauche pour le point 2

## /cm select
Permet de valider la selection inutilisé pour le moment car faire les autres commandes utilisent la même fonction

## /cm copy
Permet de copier une structure dans le cache du joueur (une structure par joueur)

## /cm save
Permet de sauvegarder dans un fichier la structure, c'est le seul moyen de rendre une structure persistante sur le long terme !
Celle ci se verra attribuer un UUID qui servira d'identifiant unique.
> Vous pouvez retrouver les structures sauvegardées dans le dossier "structures" du plugin

## /cm paste ROTATION
Permet de coller une structure dans le sens de rotation choisi (DEFAULT, ROTATE90, ROTATE_MINUS_90, ROTATE180, REVERSE_X_DEFAULT, REVERSE_Z_DEFAULT, REVERSE_X_90, REVERSE_Z_90) par rapport au bloc selectionné par la position 1 (clique droit de l'outil de selection)

## /cm view
Permet de voir la liste des bloc dans la selection (utilisée à des fin de debug uniquement)

## /cm load STRUCT_UUID
Permet de charger une structure sauvegardée précédemment à partir de son UUID

