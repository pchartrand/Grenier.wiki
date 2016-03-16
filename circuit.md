## Les entrées

Deux entrées analogiques mesurent la tension aux bornes d'une résistance en série avec des résistances à coefficient de température négatif, qui servent de thermomètres.

Deux autres entrées analogiques surveillent les voltages aux bornes des panneaux solaires. Il faut utiliser un diviseur de potentiel pour utiliser une portion seulement de la tension totale, qui peut atteindre 24 volts, ce qui est plus que le maximum admissible. C'est le rôle des deux potentiomètres ajustables à gauche du circuit.

## Les sorties

Les 5 sorties numériques contrôlent 5 relais. Il faut mettre des transistors entre les sorties et les relais pour éviter de demander trop de courant à l'arduino. Des diodes luminescentes (led) servent à montrer l'état des relais.

Deux relais contrôlent si la source de voltage des deux premiers ventilateurs proviendra des panneaux solaires ou de la batterie, deux autres relais contrôlent les ventilateurs un et deux, un dernier relai contrôle le troisième ventilateur.