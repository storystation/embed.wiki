# Le jeu des couleurs

## Description

L'API determine une distance à trouver.
Elle demande à l'application d'afficher les informations du module, ainsi que la distance.
Une fois que l'utilisateur à validé l'activation, on affiche la distance à devnier puis l'API envoi le signal de lancement du module, avec cette distance.
Le module attend ensuite le choix du joueur, clacule la distance puis la compare celle que demandait l'API, et renvoi True ou False, en fonction.

Le tout limité dans le temps.

## Matériel
- Capteur de distance
- Nombre de broches : 4


## Étalonnage de la distance
Entre 3cm et 20cm

## Ajouts futur
- À définir

## Pseudo code
```python
import time

dist = "Distance from captor" :float
rightMinDist = "Distance from API" :float
rightMaxDist = rightMinDist + 3.0
beginning = time.time()

while True:
    if dist >= rightMinDist and dist <= rightMaxDist:
        if time.time() > beginning + 3:
            print(True)
    else: 
        beginning = time.time()
```