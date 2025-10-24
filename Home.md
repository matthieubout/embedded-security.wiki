# Rapport de Projet : Fault injection sur Arduino Uno

## Introduction et Objectifs

L'objectif de ce projet était de démontrer une attaque matérielle sur un microcontrôleur Arduino UNO. J'ai cherché à exploiter une faille au sein d'une vérification de mot de passe en perturbant l'alimentation électrique du processeur afin d'éviter le processus d'authentification. Au cours de ce projet, j'ai appris comment fonctionne la sécurité matérielle en pratique. j'ai dû trouver comment entrer dans le système et où cibler l'attaque.

## Arbre d'attaque

<img width="1320" height="1026" alt="arbre_attaque" src="https://github.com/user-attachments/assets/35012f51-d191-42eb-8e57-eb14a1d75fa7" />

L'arbre débute par un "Physical Access" avec 3 connexions testées : 
- la connexion UART directe (COM9) qui n'est pas la bonne entrée pour attaquer en montrant comme message "not main entrance".
- la connexion UART avec le convertisseur CH340 permettant de découvrir un autre point d'entrée affichant une demande de mot de passe. Cependant, le CH340 ne permet pas de réaliser l'attaque par glitch.
- la connexion USB avec le chipWhisperer-Nano va utiliser aussi le bon point d'entrée affichant la demande de mot de passe et avec laquelle on va pouvoir réaliser l'attaque par glitch.

Ensuite, j'ai branché et j'ai connecté la chipWhisperer avec l'Arduino par les ports TX/RX.
je vais utiliser comme attaque le fault injection.
j'aurai besoin d'optimiser le timing pour avoir une fenêtre de vulnérabilité précise et il faudra configurer le trigger pour déclencher le glitch au bon moment.
Lorsque ces deux paramètres sont mis en place, le glitch va provoquer un dysfonctionnement du microcontrôleur qui va sauter l'instruction de la vérification de mot de passe et ainsi obtenir un accès autorisé.

## Identification de la vulnérabilité

La cible est l'Arduino Uno exécutant un firmware qui contient la demande de vérification de mot de passe. Dans le code du firmware, il y a une fonction "early_exit_compare" qui va comparer caractère par caractère le mot de passe. Si on perturbe l'électricité au moment où la fonction compare alors la fonction peut réagir anormalement en sautant l'instruction qui vérifie les caractères et ainsi nous donner l'accès. Le problème est que le processeur ne comprend pas qu'il y a un problème et il exécute les instructions sans réfléchir, même si les conditions électriques ne sont pas normales.
 

## Début du projet : Localisation de la vulnérabilité

Tout au début du projet, j'ai dû faire flasher le firmware sur la carte Arduino pour pouvoir avoir accès au mécanisme d'authentification à tester. Je l'ai flashé avec la commande suivante :"avrdude -v -patmega328p -carduino -P COM9 -b115200 -Uflash:w:secure_sketch_v20251001.0.elf"
Une fois le code flashé, j'ai utilisé l'application Putty (un terminal série) pour observer et tester les réponses de l'Arduino sur le port "COM9". 
C'est grâce à çette démarche que j'ai découvert le premier message qui indiquait que ce n'était pas la bonne entrée pour attaquer l'Arduino.

<img width="1675" height="114" alt="image" src="https://github.com/user-attachments/assets/48622158-8363-47eb-8c6c-1cbc34a01571" />

Après avoir obtenu ce message, j'ai dû changer de communication avec l'Arduino et utiliser un CH340 qui va pouvoir communiquer avec l'Arduino avec les ports TX et RX. En regardant la datasheet de l'Arduino, j'ai trouvé la localisation de ces ports TX, RX et j'ai pu faire la liaison avec le CH340. Puis, sur Putty, j'ai testé différents "baudrates" jusqu'à obtenir quelque chose de visible qui m'indiquait ce message :

<img width="1679" height="100" alt="image" src="https://github.com/user-attachments/assets/01b84f20-fc85-4694-9e9d-28a160381875" />

J'ai trouvé l'entrée sur laquelle j'allais attaquer l'Arduino.

## Début de l'attaque : Soudures, Branchements, Développement de la chipwhisperer

Pour réaliser l'attaque, je devais utiliser la chipwhisperer nano (outil conçu pour les attaques matérielles). J'ai soudé les connecteurs, puis remplacer les connexions RX TX du CH340 par celles de la Chipwhisperer. Ensuite, j'ai branché "Vref" de la Chipwhisperer vers l'alimentation de la carte. Grâce à ce branchement, la Chipwhisperer a une référence de tension correcte. 
Voici la représentation du circuit : 

<img width="1476" height="990" alt="image" src="https://github.com/user-attachments/assets/ebb8ef6b-1370-44a4-a096-04cc84d31fbc" />

On pouvait utiliser deux approches avec la ChipWhisperer : soit du fault injection, plus précisément du voltage glitching (perturber l'électricité pour faire bugger le système), soit de la power analysis (mesurer la consommation pour déduire ce qu'il fait). J'ai choisi l'option fault injection parce que pendant les séances de labo, c'était celui que j'avais le mieux compris. Lors des séances de power analysis, je ne comprenais pas vraiment ce qui se passait à chaque étape. Avec le fault injection, c'était plus direct : on perturbe, on regarde si il ya une modification et on règle. Pour moi, c'était une vision plus logique.
Pour mettre en place le voltage glitching, j'ai utilisé un transistor MOSFET branché comme l'image suivante : 

<img width="683" height="702" alt="image" src="https://github.com/user-attachments/assets/32083041-040c-4850-ac66-7af37e29c955" />

L'idée était que lorsque la chipwhisperer envoie la perturbation sur l'Arduino, le transistor s'active et court circuite l'alimentation vers la masse provoquant une baisse de tension pendant quelques instants sur l'Arduino.

## Tests et résultats

J'ai rencontré plusieurs problèmes : 

Le premier problème réside dans le fait de savoir si j'arrivais à envoyer une perturbation.
Pour vérifier que le glitch était vraiment en train de sortir de la pin GLITCH, j'ai branché un oscilloscope. Si le signal sortait, on devait voir une perturbation sur l'écran. Or, j'ai obtenu une sinusoïde normale et stable. Donc, la ChipWhisperer n'envoyait aucun signal.

Ensuite est survenu un autre problème : j'ai aussi testé si le trigger matériel fonctionnait en branchant la broche 13 de l'Arduino (qui s'allume pendant la vérification du mot de passe) à l'entrée du trigger de la ChipWhisperer (pin 16). La LED "ARM" de la ChipWhisperer s'allumait, ce qui signifiait qu'elle était prête et en attente du signal pour déclencher le glitch. Cependant, la LED "TRIGGER" ne s'allumait jamais, ce qui indiquait que la ChipWhisperer n'avait jamais reçu le signal attendu en provenance de la broche 13 de l'Arduino. En d'autres termes, même si l'Arduino allumait la pin 13 pendant la vérification du mot de passe, la ChipWhisperer ne voyait tout simplement pas ce signal.

Malheureusement suite à ces problèmes, je n'ai pas réussi à obtenir le message secret.

## Analyse de la sévérité de l'attaque

Pour évaluer la sévérité de la vulnérabilité découverte sur l'Arduino UNO, nous avons utilisé la méthodologie CVSS. La vulnérabilité est limitée par le besoin d'accès physique et la complexité extrême du timing requis. Le score obtenu est de 6.4/10.

<img width="1520" height="405" alt="image" src="https://github.com/user-attachments/assets/acc65241-6641-4a45-b059-f90c7d4c04f4" />

Explication des différents points :
- Attack Vector : Physical car l'attaquant doit être sur place avec la chipwhisperer branchée sur l'Arduino
- Attack Complexity : High car le timing est très précis
- Privileges Required : None (N) car pas besoin d'être admin, n'importe qui peut utiliser le matériel
- User Interaction : None (N) car l'utilisateur n'a pas besoin de faire quelque chose, l'attaque est réalisée sans son intervention
- Scope : Unchanged (U) car quand tu arrives à passer la demande de mot de passe, tu restes toujours au sein de l'Arduino
- Confidentiality : High (H) car quand tu arrives à passer la demande de mot de passe, tu peux lire toutes les données
- Integrity : High (H) car tu peux aussi modifier les données, changer le code aussi
- Availability : High (H) car quand tu as le contrôle de l'Arduino, tu peux le reset complètement

## Contre mesures

Aujourd'hui le problème est que l'Arduino vérifie une fois si le mot de passe est juste. Or, si il se trompe alors l'accès est garantie. Donc, je propose de mettre 2 vérifications de mot de passe. Avec cette démarche, même si on réussit à perturber la première vérification, la deuxième détecte le problème, il faudrait perturber 2 fois au même moment, ce qui semble beaucoup plus complexe.

La 2 -ème contre mesure pourrait être d'encapsuler l'Arduino ce qui empêcherait l'accès direct aux pins et aux broches (impossibilité de brancher un transistor "MOSFET" pour court circuiter l'alimentation ce qui rendrait le fault injection beaucoup plus difficile

## Deuxième vecteur d'attaque

Au lieu de perturber l'alimentation avec du voltage glitching, on aurait pu aussi essayer le clock glitching. L'idée c'est de perturber l'horloge du 
processeur au lieu de la tension. Si on fait une perturbation sur l'horloge au bon moment pendant que le processeur compare le mot de passe, on peut faire en sorte que l'instruction de comparaison ne fonctionne pas. Du coup le processeur peut sauter la vérification et accepter le mot de passe même si ce n'est pas le bon. On aurait pu essayer le clock glitching plutôt que le voltage glitching parce que la ChipWhisperer Nano a une pin "CLKOUT" qui semble peut être fonctionner contrairement à la pin GLITCH qui m'a bien embêté.

## Contre mesures

La façon la plus simple est seulement de protéger physiquement le cristal d'horloge de l'Arduino. Le cristal est la source qui génère l'horloge, donc si on le met en place où l'attaquant ne peut pas y toucher, c'est gagné. On peut juste encapsuler le cristal dans de la résine ou le mettre dans un boîtier fermé. Comme ça, même si quelqu'un a accès à l'Arduino, il ne peut pas le perturber.


## Conclusion

Ce projet était sur le fault injection. J'ai trouvé la vulnérabilité, j'ai trouvé le bon point d'entrée, j'ai créé une attaque appropriée. Malheureusement, le résultat n'est pas celui attendu. Mais j'ai quand même appris comment fonctionnent vraiment les attaques matérielles et pourquoi c'est important de bien protéger le code au niveau matériel aussi, pas juste au niveau logiciel.

