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
Schéma : 


### 1.2 Script Radar distance
Le script du radar de distance permet de calculer la distance visé par le radar, en répétant la mesure x fois.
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
### 1.3 Script Buzzer
Le script du buzzer permet de jouer une mélodie en modifiant les fréquances des notes.
```python
import RPi.GPIO as GPIO
import time
 
 
BuzzerPin = 29
 
CL = [0, 131, 147, 165, 175, 196, 211, 248] # Low C Note Frequency 
CM = [0, 262, 294, 330, 350, 393, 441, 495] # Middle C Note Frequency
CH = [0, 525, 589, 661, 700, 786, 882, 990] # High C Note Frequency 
 
song_1 = [ CH[1], CL[2], CH[3], CL[4], CL[5], CL[6], CL[7], CH[1], # Sound Notes 1
CH[1], CH[6], CM[5], CM[1], CM[3], CM[2], CM[2], CM[3],
CM[5], CM[2], CM[3], CM[3], CL[6], CL[6], CL[6], CM[1],
CM[2], CM[3], CM[2], CL[7], CL[6], CM[1], CL[5] ]
 
beat_1 = [ 8, 1, 3, 1, 1, 3, 1, 1, # Beats of song 1, 1 means 1/8 beats
1, 1, 1, 1, 1, 1, 3, 1,
1, 3, 1, 1, 1, 1, 1, 1,
1, 2, 1, 1, 1, 1, 1, 1,
1, 1, 3 ]
 
song_2 = [ CH[1], CH[1], CH[1], CH[1], CH[1], CM[3], CM[3], CM[1], # Sound Notes 2
CM[1], CM[3], CM[5], CM[5], CM[4], CM[3], CM[2], CM[2],
CM[3], CM[4], CM[4], CM[3], CM[2], CM[3], CM[1], CM[1],
CM[3], CM[2], CL[5], CL[7], CM[2], CM[1] ]
 
beat_2 = [ 8, 1, 2, 2, 1, 1, 2, 2, # Beats of song 2, 1 means 1/8 beats
1, 1, 2, 2, 1, 1, 3, 1,
1, 2, 2, 1, 1, 2, 2, 1,
1, 2, 2, 1, 1, 3 ]
 
def setup():
    GPIO.setmode(GPIO.BOARD) # Numbers GPIOs by physical location
    GPIO.setup(BuzzerPin, GPIO.OUT) # Set pins' mode is output
    global Buzz # Assign a global variable to replace GPIO.PWM
    Buzz = GPIO.PWM(BuzzerPin, 440) # 440 is initial frequency.
    Buzz.start(20) # Start BuzzerPin pin with 50% duty ration
 
def loop():
    while True:
        print ('\n Playing song 1...')
        for i in range(1, len(song_1)): # Play song 1
            Buzz.ChangeFrequency(song_1[i]) # Change the frequency along the song note
            time.sleep(beat_1[i] * 0.5) # delay a note for beat * 0.5s
            time.sleep(1) # Wait a second for next song.
            print ('\n\n Playing song 2...')
        for i in range(1, len(song_2)): # Play song 1
            Buzz.ChangeFrequency(song_2[i]) # Change the frequency along the song note
            time.sleep(beat_2[i] * 0.5) # delay a note for beat * 0.5s
 
def destroy():
    Buzz.stop() # Stop the BuzzerPin
    GPIO.output(BuzzerPin, 1) # Set BuzzerPin pin to High
    GPIO.cleanup() # Release resource
 
if __name__ == '__main__': # Program start from here
    setup()
try:
    loop()
except KeyboardInterrupt: # When 'Ctrl+C' is pressed, the child program destroy() will be executed.
    destroy()
```