# 1. Analyse de la cible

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

Il est intéressant de noté que le mot de passe est trouvé des cette première étape même si ce n'était pas l'objectif attendu, ce point sera approfondi dans les contre-mesures a mettre en place.

# 2. Mise en oeuvre de l'attaque

# 3. Evaluation et contre-mesures



| Fonction | Côté Cible (STM32F0) | Côté ChipWhisperer-Nano |
| :--- | :--- | :--- |
| **Alimentation** | VCC / GND | Sorties d'alimentation CW-Nano[cite: 1, 2] |
| **Horloge** | Entrée d'horloge | `scope.io.clkout` (7.5 MHz)[cite: 1, 3] |
| **UART TX** | Pin 10 (SoftwareSerial)[cite: 4] | Réception (`RX`) |
| **UART RX** | Pin 11 (SoftwareSerial)[cite: 4] | Transmission (`TX`) |
| **Trigger** | Pin 13 (Sortie / Output)[cite: 4] | Entrée Trigger (`TIO4`)[cite: 1] |