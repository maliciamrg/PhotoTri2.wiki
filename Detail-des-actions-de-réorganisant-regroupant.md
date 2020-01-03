Toute les actions on comme path : absolutePath + `repertoireNew ` + % 

## actions 

1. Déplacer physiquement les photo dans les groupes
2. Déplacer logiquement (catalogue LR) les photo dans les groupes
3. Supprimer physiquement les répertoires vide 
4. Supprimer logiquement les répertoires vide 

## Constitution des groupes 
le groupe est un sous répertoire du path. 

* date minimum de la plage du groupe
* nombre de photo
* Camera model
* date maximum de la plage du groupe

## exceptions
### les groupes de 1 photo
seront regrouper dans un seul groupe

* "@BAZAR"
* Camera model

### les photos sans dates

seront regrouper dans un seul groupe

* "@NODATE"
* Camera model

### les photos des enfants (kidizoom et kidisecret)

seront regrouper dans un seul groupe

* "@KIDZ"
* Camera model
