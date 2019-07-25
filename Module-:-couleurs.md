# Le jeu des couleurs

## Description

L'API détermine une couleur aléatoirement parmi toutes celles disponibles.
Elle demande à l'application d'afficher les informations du module, avec la couleur à trouver.
Une fois que l'utilisateur à validé l'activation, on affiche la couleur mystère, puis l'API envoi le signal de lancement du module, avec la bonne réponse ainsi que le tableau de couleurs.
Le module attend ensuite le choix du joueur, compare le résultat avec celui que demandait l'API, et renvoi True ou False, en fonction.

Le tout limité dans le temps.

## Matériel
- 3 boutons de couleur (Rouge, Vert et Bleu)
- Nombre de broches : 6


## Tableau de couleurs

![synthèse couleurs additives](https://www.superprof.fr/ressources/file/2017/03/synthese-additive-couleurs-700x672.png)

| Couleur 1 | Couleur 2 | Couleur 3 | Résultat  |
|:---------:|:---------:|:---------:|:---------:|
| Rouge     |    -      |    -      | Rouge     |
| Bleu      |    -      |    -      | Bleu      |
| Vert      |    -      |    -      | Vert      |
| Rouge     | Bleu      |    -      | Magenta   |
| Rouge     | Vert      |    -      | Jaune     |
| Bleu      | Vert      |    -      | Cyan      |
| Rouge     | Bleu      | Vert      | Blanc     |
|     -     |     -     |    -      | Noir      |




## Ajouts futur
- Changer les boutons par des molettes à 4-5 crans afin d'augmenter le nombre de possibités

## Pseudo code
```python
# TODO Implement Timer

rightAnswer = input("Right answer from API ? ")
color1 = input("Color1 ? ")
color2 = input("Color2 ? ")
color3 = input("Color3 ? ")

playerAnswer = [color1, color2, color3]
playerAnswer = [i for i in playerAnswer if i!='']


if len(playerAnswer) == 3 and rightAnswer == "white":
    print(True)
elif len(playerAnswer) == 0 and rightAnswer == "black":
    print(True)
elif len(playerAnswer) == 2 :
    if "red" in playerAnswer and "blue" in playerAnswer and rightAnswer == "magenta":
        print(True)
    elif "green" in playerAnswer and "blue" in playerAnswer and rightAnswer == "cyan":
        print(True)
    elif "red" in playerAnswer and "green" in playerAnswer and rightAnswer == "yellow":
        print(True)
    else:
        print(False)
else:
    print(False)
```