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
# SCRIPT POUR ALLUMER DEUX LED AVEC DEUX BOUTON
# Imports
import time
import RPi.GPIO as GPIO

GPIO.setwarnings(False)
GPIO.setmode(GPIO.BOARD)
# Definition des boutons
GPIO.setup(11,GPIO.IN, pull_up_down=GPIO.PUD_DOWN) # Boutton bleu
GPIO.setup(13,GPIO.IN, pull_up_down=GPIO.PUD_DOWN) # Boutton rouge
GPIO.setup(15,GPIO.IN, pull_up_down=GPIO.PUD_DOWN) # Boutton vert
#Definition des LED
GPIO.setup(36,GPIO.OUT) # LED bleu
GPIO.setup(38,GPIO.OUT) # LED rouge
GPIO.setup(40,GPIO.OUT) # LED vert

# Boucle infinie
while True:
    # Récupère la valeur de l'état du boutton
    state_blue = GPIO.input(11)
    state_red = GPIO.input(13)
    state_green = GPIO.input(15)
    # Vérifie l'état du boutton
    if state_blue == 1:
        GPIO.output(36,GPIO.HIGH) # Allume la led bleu
        if state_red == 1:
            GPIO.output(38,GPIO.HIGH) # Allume la led rouge
            if state_green == 1:
                GPIO.output(40,GPIO.HIGH) # Allume la led vert
            else:
                GPIO.output(40,GPIO.LOW) # Eteint la led vert
        elif state_green == 1:
            GPIO.output(40,GPIO.HIGH) # Allume la led vert
            if state_red == 1:
                GPIO.output(38,GPIO.HIGH) # Allume la led rouge
            else:
                GPIO.output(38,GPIO.LOW) # Eteint la led rouge
        else:
            GPIO.output(38,GPIO.LOW) # Eteint la led rouge
            GPIO.output(40,GPIO.LOW) # Eteint la led vert
    elif state_red == 1:
        GPIO.output(38,GPIO.HIGH) # Allume la led bleu
        if state_blue == 1:
            GPIO.output(36,GPIO.HIGH) # Allume la led rouge
            if state_green == 1:
                GPIO.output(40,GPIO.HIGH) # Allume la led vert
            else:
                GPIO.output(40,GPIO.LOW) # Eteint la led vert
        elif state_green == 1:
            GPIO.output(40,GPIO.HIGH) # Allume la led vert
            if state_blue == 1:
                GPIO.output(36,GPIO.HIGH) # Allume la led rouge
            else:
                GPIO.output(36,GPIO.LOW) # Eteint la led rouge
        else:
            GPIO.output(36,GPIO.LOW) # Eteint la led rouge
            GPIO.output(40,GPIO.LOW) # Eteint la led vert
    elif state_green == 1:
        GPIO.output(40,GPIO.HIGH) # Allume la led verte
        if state_blue == 1:
            GPIO.output(36,GPIO.HIGH) # Allume la led rouge
            if state_red == 1:
                GPIO.output(38,GPIO.HIGH) # Allume la led vert
            else:
                GPIO.output(38,GPIO.LOW) # Eteint la led vert
        elif state_red == 1:
            GPIO.output(38,GPIO.HIGH) # Allume la led vert
            if state_blue == 1:
                GPIO.output(36,GPIO.HIGH) # Allume la led rouge
            else:
                GPIO.output(36,GPIO.LOW) # Eteint la led rouge
        else:
            GPIO.output(36,GPIO.LOW) # Eteint la led rouge
            GPIO.output(38,GPIO.LOW) # Eteint la led vert
    else:
        GPIO.output(36,GPIO.LOW) # Eteint la led bleu
        GPIO.output(38,GPIO.LOW) # Eteint la led rouge
        GPIO.output(40,GPIO.LOW) # Eteint la led vert
    # Temps de repos pour eviter la surchauffe du processeur
    time.sleep(0.1)
```