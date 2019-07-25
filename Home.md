# Bienvenue dans le monde du cablage

## 1. Scripts
### 1.1 Script Boutton + LED
Le script boutton + LED permet d'allumer des led avec un bouton ayant la même couleur.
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
        GPIO.output(38,GPIO.LOW) # Eteint la led rouge
        GPIO.output(40,GPIO.LOW) # Eteint la led vert
    elif state_red == 1:
        GPIO.output(36,GPIO.LOW) # Eteint la led bleu
        GPIO.output(38,GPIO.HIGH) # Allume la led rouge
        GPIO.output(40,GPIO.LOW) # Eteint la led vert
    elif state_green == 1:
        GPIO.output(36,GPIO.LOW) # Eteint la led bleu
        GPIO.output(38,GPIO.LOW) # Eteint la led rouge
        GPIO.output(40,GPIO.HIGH) # Allume la led vert
    else:
        GPIO.output(36,GPIO.LOW) # Eteint la led bleu
        GPIO.output(38,GPIO.LOW) # Eteint la led rouge
        GPIO.output(40,GPIO.LOW) # Eteint la led vert
    # Temps de repos pour eviter la surchauffe du processeur
    time.sleep(0.1)
```
Schéma : 


### 1.2 Script Radar distance
### 1.3 Script Buzzer