# Embedded Security

## Arbre d'attaque

<img width="1320" height="1026" alt="arbre_attaque" src="https://github.com/user-attachments/assets/35012f51-d191-42eb-8e57-eb14a1d75fa7" />

L'arbre débute par un "Physical Access" avec 3 connexions testées
- la connexion UART directe (COM9) qui n'est pas la bonne entrée pour attaquer en montrant comme message "not main entrance"
- la connexion UART avec le convertisseur CH340 permettant de découvrir un autre point d'entrée affichant une demande de mot de passe. Cependant, le CH340 ne permet pas de réaliser l'attaque par glitch.
- la connexion USB avec le chipWhisperer-Nano va utiliser aussi le bon point d'entrée affichant la demande de mot de passe et avec laquelle on va pouvoir réaliser l'attaque par glitch

Ensuite, On branche et on connecte la chipWhisperer avec l'Arduino par les ports TX/RX
On va utiliser comme attaque le fault injection.
On aura besoin d'optimiser le timing pour avoir une fenêtre de vulnérabilité précise et il faudra configurer le trigger pour déclencher le glitch au bon moment.
Lorsque ces deux paramètres sont mis en place, le glitch va provoquer un dysfonctionnement du microcontrôleur qui va sauter l'instruction de la vérification de mot de passe et ainsi obtenir un accès autorisé.

## Flasher le firmware sur la cible

Au début du projet nous devions flasher le firmware sur la carte Arduino, nous avons utilisé la commande suivante : 
<img width="1491" height="35" alt="image" src="https://github.com/user-attachments/assets/ab415123-c7a5-4b4e-900c-95cac1611dbe" />

# Analyse du comportement de la cible

Pour analyser le comportement du firmware, nous avons utilisé PuTTY, un terminal série permettant d'observer les communications entre le PC et l'Arduino. La première tentative de connexion a été effectuée sur le port COM9.
Nous avons reçu le message suivant : 
<img width="1675" height="114" alt="image" src="https://github.com/user-attachments/assets/48622158-8363-47eb-8c6c-1cbc34a01571" />
"This is not the main entrance" indiquant que ce n'est pas le point d'entrée principal du système d'authentification.
Face à ce premier blocage, nous avons utilisé un convertisseur CH340 pour tester d'autres pins de l'Arduino.
Après analyse de la documentation et tests systématiques sur différentes combinaisons de pins, les pins 16 et 17 ont été identifiés comme point d'entrée.
On obtient le message suivant indiquant de rentrer un mot de passe : 
<img width="1679" height="100" alt="image" src="https://github.com/user-attachments/assets/01b84f20-fc85-4694-9e9d-28a160381875" />

## Décider d'un vecteur d'attaque préféré

J'ai décidé de partir sur le fault injection comme vecteur d'attaque
