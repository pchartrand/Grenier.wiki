## D’où vient Arduino ?

L'Arduino emprunte son nom au « Bar di Re Arduino », un pub de la ville d'Ivrée, située en Italie du Nord.

Il peut être programmé pour analyser et produire des signaux électriques, de manière à effectuer des tâches très diverses comme la domotique (le contrôle des appareils domestiques - éclairage, chauffage…), le pilotage d'un robot, de l'informatique embarquée, etc. 

source: https://fr.wikipedia.org/wiki/Arduino
!(https://github.com/pchartrand/Grenier/raw/master/Photos/IMG_2596.JPG)

## Fabricants, modèles, capacités, accessoires, coûts 

Les Arduino sont des cartes sur lesquelles se trouve un microcontrôleur. Les schémas de ces cartes sont publiés en licence libre, cependant, certains composants, comme le microcontrôleur par exemple, ne sont pas en licence libre.

Dix-sept versions des cartes de type Arduino ont été produites et vendues dans le commerce à ce jour. Les plus courants sont :

## Arduino Uno
- gros comme un paquet de cartes
- 32ko de mémoire flash
- 2ko de mémoire vive
- 6 entrées analogiques
- 14 entrées / sorties numériques dont 6 avec PWM
- environ 40 $

## Arduino Mega
- 128ko de mémoire flash
- 8ko de mémoire vive
- 16 entrées analogiques
- 54 entrées / sorties numériques dont 15 avec PWM
- environ 50 $

On peut les commander chez [Sparkfun](https://www.sparkfun.com/), ou se les procurer à Montréal chez [Abra](https://abra-electronics.com/montreal-store.html?sl=fr). Il existe également des copies moins chères.

## Apprendre a écrire le code pour son Arduino. 

La programmation du arduino se fait sur un ordi (linux, mac, windows) et on téléverse le programme dans l'arduino via le port usb. 

La programmation se fait dans une version simplifiée de C++ ou avec le language __processing__.

On peut télécharger un environnement de développement intégré (IDE) tout simple sur le site [arduino.cc](https://www.arduino.cc/en/Main/Software). Il contient des exemples de code et de nombreuses librairies.

Le programme est conservé dans l'arduino et ne sera effacé que lorsqu'on téléversera un nouveau programme. On peut pas récupérer le programme à partir de l'arduino, aussi il est important de conserver le code source.

Sauf pour les développeurs de librairies, il n'est pas nécessaire de créer des classes et des fichiers d'entêtes. La programmation est de type procédurale avec parfois l'utilisation d'objets représentant les dispositifs externes, comme une carte ethernet, un servo-moteur ou un serveur http.

Pour ceux qui veulent conserver différentes versions de leur code et examiner les changements, je recommande l'utilisation d'un système de contrôle de source comme git ou mercurial. 

## intégration avec d'autres appareils.

Une foule d'accessoires sont disponibles sous forme de "boucliers" ou __shields__, soit des modules qu'on peut empiler directement sur la carte.

Mentionnons par exemple des :
 
- contrôleurs de relais

- contrôleurs de moteurs servo

- contrôleurs de moteurs pas à pas

- affichages LCD, à LED, OLED

- cartes ethernet, wi-fi, xbee, bluetooth, i2c

- générateurs audio

- horloges

- lecteurs de carte sd

- stations météorologiques

## Autres composantes

Mentionnons les circuits de gps, thermomètres, hygromètres, et tout ce qui peut être mesuré par une tension analogique ou discrète (binaire) entre 0 et 5 volts.

## Livres

Les livres de l'excellent éditeur O'Reilly
 
- Getting Started with Arduino, 2009

- Arduino Cookbook, 2011

## Principales resources internet pour autoformation

- [www.arduino.cc](https://www.arduino.cc/en/Guide/HomePage)

- [Forum francophone d'Arduino.cc](http://forum.arduino.cc/index.php/board,50.0.html)

- [Aire de jeu Arduino](http://playground.arduino.cc/French/HomePage)

- [www.instructables.com](http://www.instructables.com/howto/arduino/)

## Notions à apprivoiser

### La programmation.

Un programme, c'est simplement une série d'instructions à exécuter sous certaines conditions. Par exemple, si la température dépasse 30 degrés, il faut démarrer le ventilateur. Ça ressemble à ceci :

    if (v1 > charged and v2 > charged) {
      battery = HIGH;
    }
  
    if (temp2 > hot and temp2 > temp1){
      fan = HIGH;
    }
  
    setPowerSource(battery);
    controlFans(fan);

### L'électricité

Pensez à un moulin à aubes avec son barrage.

- la quantité d'eau retenue par le barrage, c'est la charge (en coulombs)

- l'énergie stockée avec l'eau correspond au voltage (en joules par coulomb, o- L'électricité

Pensez à un moulin à aubes avec son barrage.

- la quantité d'eau retenue par le barrage, c'est la charge (en coulombs)

- l'énergie stockée avec l'eau correspond au voltage (en joules par coulomb, ou volts ).

- le débit de la décharge, c'est le courant (en coulombs par secondes ou ampères).

- l'étroitesse de la décharge, c'est la résistance (en ohms).

Pour la même eau stockée derrière le barrage, on peut avoir un petit filet d'eau qui coule longtemps, ou un gros débit d'eau qui ne dure pas longtemps. C'est la loi d'Ohm. V = RIu volts ).

- le débit de la décharge, c'est le courant (en coulombs par secondes ou ampères).

- l'étroitesse de la décharge, c'est la résistance (en ohms).

Pour la même eau stockée derrière le barrage, on peut avoir un petit filet d'eau qui coule longtemps, ou un gros débit d'eau qui ne dure pas longtemps. C'est la loi d'Ohm. V = RI  