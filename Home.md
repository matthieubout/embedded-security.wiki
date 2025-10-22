# Rapport de Projet : Fault injection sur Arduino Uno

## Introduction et Objectifs

L'objectif de ce projet était de démontrer une attaque matérielle sur un microcontrôleur Arduino UNO. Nous avons cherché à exploiter une faille au sein d'une vérification de mot de passe en perturbant l'alimentation électrique du processeur afin d'éviter le processus d'authentification. Au cours de ce projet, nous avons appris comment fonctionne la sécurité matérielle en pratique. Nous avons dû trouver comment entrer dans le système et où cibler l'attaque.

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

## Identification de la vulnérabilité

La cible est l'Arduino Uno exécutant un firmware qui contient la demande de vérification de mot de passe. Dans le code du firmware, il y a une fonction "early_exit_compare" qui va comparer caractère par caractère le mot de passe. Si on perturbe l'électricité au moment où la fonction compare alors la fonction peut réagir byzarrement en sautant l'instruction qui vérifie les caractères et ainsi nous donner l'accès. Le problème est que le processeur ne comprend pas qu'il y a un problème et il exécute les instructions sans réfléchir, même si les conditions électriques ne sont pas normales.
 
<img width="1491" height="35" alt="image" src="https://github.com/user-attachments/assets/ab415123-c7a5-4b4e-900c-95cac1611dbe" />

## Début du projet : Localisation de la vulnérabilité

Tout au début du projet, nous avons du faire flasher le firmware sur la carte Arduino pour pouvoir avoir accès au mécanisme d'authentification à tester. Nous l'avons flashé avec la commande suivante :"     "
Une fois le code flashé, nous nous avons utilisé l'application Putty (un terminal série) pour observer et tester les réponses de l'Arduino sur le port "COM9" c'est grâce à ça que l'on a découvert le premier message qui indiquait que ce n'était pas la bonne entrée pour attaque l'Arduino

image

Après avoir obtenu ce message, nous avons du changer de communication avec l'Arduino et utiliser un CH340 qui va pouvoir communiquer avec l'Arduino avec les ports TX et RX. En regardant la datasheet de l'Arduino, nous avons trouvé la localisation de ces ports TX, RX et nous avons pu faire la liaison avec le CH340. Puis, sur Putty, nous avons obtenu le message suivant 👍  

image

Nous avons trouvé l'entrée sur laquelle nous allons attaquer l'Arduino.

## Début de l'attaque : Soudures, Branchements, Développement de la chipwhisperer

Pour réaliser l'attaque, nous devions utiliser la chipwhisperer nano (outil conçu pour les attaques matérielles). Nous avons soudé les connecteurs, puis remplacer les coonexions RX TX du CH340 par celles de la Chipwhisperer. Ensuite, nous avons branché "Vref" de la Chipwhisperer vers l'alimentation de la carte. Grâce à ce branchement, la Chipwhisperer a une référence de tension correcte.


Pour analyser le comportement du firmware, nous avons utilisé PuTTY, . La première tentative de connexion a été effectuée sur le port COM9.
Nous avons reçu le message suivant : 
<img width="1675" height="114" alt="image" src="https://github.com/user-attachments/assets/48622158-8363-47eb-8c6c-1cbc34a01571" />
"This is not the main entrance" indiquant que ce n'est pas le point d'entrée principal du système d'authentification.
Face à ce premier blocage, nous avons utilisé un convertisseur CH340 pour tester d'autres pins de l'Arduino.
Après analyse de la documentation et tests systématiques sur différentes combinaisons de pins, les pins 16 et 17 ont été identifiés comme point d'entrée.
On obtient le message suivant indiquant de rentrer un mot de passe : 
<img width="1679" height="100" alt="image" src="https://github.com/user-attachments/assets/01b84f20-fc85-4694-9e9d-28a160381875" />

## Décider d'un vecteur d'attaque préféré

J'ai décidé de partir sur le fault injection comme vecteur d'attaque
