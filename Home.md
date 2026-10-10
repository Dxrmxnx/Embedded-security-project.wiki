# 1. Vecteur d'attaque

en se connectant au port USB nous apprenons qu'elle n'est pas le point d'entré de la cible. Afin de trouver ce point d'accès on procède au désassemblage du firmware à l'aide d'objdump. 

### Nous obtenons plusieurs informations utils:

- Les bibliothèque utilisés
- Varibles
- Information sur un accès SoftwareSerial

En accédant à l'initialisation des pin:
- les pins utilisés comme TX et RX de SoftwareSerial -> 10 et 11
- Pin initialisée en output -> 13 (elle devrais nous servire de trigger)


En accedant a la section data:
- Nous retrouvons le mot de passe
- Le message nous indiquant que l'accès principale n'est pas le bon
- une indication sur le baudrate
