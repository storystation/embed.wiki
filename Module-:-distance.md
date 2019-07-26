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
# SCRIPT POUR RADAR DE DISTANCE

import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BOARD)

print ("+-----------------------------------------------------------+")
print ("|   Mesure de distance par le capteur ultrasonore HC-SR04   |")
print ("+-----------------------------------------------------------+")

GPIO.setup(16,GPIO.OUT) # TRIG
GPIO.setup(22,GPIO.IN) # ECHO

GPIO.output(16,False)

repet = input("Entrez un nombre de repetitions de mesure : ")

for x in range(int(repet)):
    
    time.sleep(1)
    
    GPIO.output(16,True)
    time.sleep(0.0001)
    GPIO.output(16,False)
    
    while GPIO.input(22)==0:
        debutImpulsion = time.time()
    
    while GPIO.input(22)==1:
        finImpulsion = time.time()
    
    distance = round((finImpulsion - debutImpulsion) * 340 * 100 / 2, 1)
    if distance < 50:
        print("Vous êtes proche")
    print ("La distance est de : ",distance," cm")

GPIO.cleanup()
```