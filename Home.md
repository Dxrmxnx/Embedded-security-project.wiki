# 1. Analyse de la cible

En se connectant initialement au port USB, nous constatons que celui-ci ne constitue pas le point d'entrée direct de la cible. Afin d'identifier les mécanismes d'accès et la structure interne, nous procédons au désassemblage du firmware à l'aide de l'outil `objdump`.

Cette analyse statique nous apporte plusieurs informations:
* **Bibliothèques et variables :** Identification des dépendances logicielles et de l'espace mémoire.
* **Communication série :** Repérage des routines d'accès via `SoftwareSerial`.
* **Configuration des broches (Pinout) :**
  * Les broches **10 et 11** sont utilisées respectivement comme TX et RX pour le `SoftwareSerial`.
  * La **broche 13** (initialisée en mode `output`) est configurée pour servir de signal de déclenchement (*trigger* hardware).
* **Section Data :** 
  * Découverte de la chaîne du mot de passe en clair.
  * Identification du message d'erreur (`ACCESS DENIED`) et de la configuration du débit (*baudrate*).

> *Remarque :* Le fait de retrouver le mot de passe dès cette phase d'analyse statique met en évidence une vulnérabilité critique de conception. Bien que contournable par cette méthode, l'objectif de notre démarche est d'exploiter et de documenter l'attaque par analyse de puissance.


# 2. Mise en oeuvre de l'attaque
## 2.1 Configuration matériel
Afin de réaliser l'attaque, nous réalisons le montage décrit ci-dessous. Nous interfaçons le ChipWhisperer-Nano avec une carte Arduino Uno dont le microcontrôleur a été déporté sur une breadboard.

<img width="1127" height="617" alt="image" src="https://github.com/user-attachments/assets/0c72675a-afe1-4eb6-82bf-3082764a8779" />

> Nous appliquons une valeur de 100Ω pour la résistance de shunt et des valeur de 330μF d’un côté et 100μF de l'autre pour les condensateurs

Sur le tableau suivant, n détaille les branchements entre le STM32 de l'Arduino et le Chipwisperer Nano
| Fonction | Côté Cible (STM32F0) | Côté ChipWhisperer-Nano |
| :--- | :--- | :--- |
| **VREF** | 5V | Pin 8 |
| **GND** | GND | Pin 2 |
| **UART TX** | Broche 14  | Pin 10 |
| **UART RX** | Broche 16 | Pin 12 |
| **Trigger** | Broche 19, | Pin 14 |
| **Mesure** | Mesure, pin centrale | Mesure, pin centrale |

Note : Le signal de trigger a été déplacé sur la broche 19 (correspondant à la pin 13 de l'Arduino) afin d'assurer la synchronisation physique de l'oscilloscope (Trigger) lors des captures de traces

## 2.2 Exploitation de la vulnérabilité
Pour cette attaque, nous appliquons la méthode d'analyse de puissance Single Power Analysis (SPA). La vulnérabilité exploitée réside dans la fuite d'informations que nous obtenons lors de la comparaison entre les caractères du mot de passe entré et ceux du mot de passe stocké.

Nous envoyons un message quelconque ("abcd") afin de tester la communication et de démontrer la possibilité d'analyser la consommation électrique:

<img width="547" height="388" alt="image" src="https://github.com/user-attachments/assets/745c0fc1-3d87-415a-a8c7-662b7ff5b900" />

### Algorithme de l'attaque SPA (Single Power Analysis)

Afin de réaliser l'attaque nous appliquons l'algo suivant:

```text

Pour chaque position du mot de passe  
    Pour chaque caractère (ch) du CHARSET :
        Pour i allant de 0 à n_avg :
            - Armer l'oscilloscope (scope.arm())
            - Envoyer le mot de passe partiel + le caractère candidat sur le port série
            - Capturer la trace de consommation électrique
        Fin Pour

        - Calculer et stocker la trace moyenne pour ce caractère
    Fin Pour
    - Calculer la moyenne globale de toutes les traces du charset
    - Calculer la distance euclidienne (L2) entre chaque trace candidate et la référence
    - Sélectionner le caractère qui présente la plus forte divergence (distance maximale)
    
    - Tester le nouveau mot de passe candidat sur la cible :
        Si l'accès est autorisé (le message "ACCESS DENIED" disparaît) :
            - Le mot de passe complet est trouvé, fin de l'attaque.
        Sinon :
            - Valider ce caractère dans le préfixe et passer à la position suivante.
    Fin Si

Fin Pour

```

> Note : Nous ajustons le nombre de répétitions n_avg en fonction des résultats obtenus. Ici, cela est possible car nous connaissons le mot de passe final ; dans le cas où il ne serait pas connu, nous pouvons augmenter le nombre de répétitions afin d'accroître la fiabilité de notre résultat, tout en gardant à l'esprit que cela augmente le temps d'exécution du programme.

Voici un aperçu du résultat obtenu pour le premier caractère:
<img width="1017" height="197" alt="image" src="https://github.com/user-attachments/assets/16bc8d5a-8d0e-4300-858d-49982be7cdd4" />

# 3. Évaluation et Contre-mesures

<img width="631" height="351" alt="Diagramme sans nom drawio" src="https://github.com/user-attachments/assets/3a21218d-8649-482b-a6df-63d8ceb1a629" />


## 3.1 Score
L'évaluation de la criticité de la faille via la norme **CVSS v3.1** donne les résultats suivants :

* **Vecteur d'attaque (AV) :** Physique
* **Complexité d'attaque (AC) :** Grave (L)
* **Privilèges requis (PR) :** Aucun
* **Interaction utilisateur (UI) :** Aucune
* **Impact sur la confidentialité (C) :** Élevé 

**Score final :** **4.3 (Moyen)**

## 3.2 Contre-mesures

Pour entraver cette attaque nous pouvons appliquer les quelques contre-mesures suivantes:
* **Temps d'exécution constant:** Eviter les sorties prématurées (*early exits*) lors de la comparaison des chaînes. La fonction de vérification doit parcourir l'intégralité du mot de passe même si un caractère est incorrect, en accumulant les erreurs à l'aide d'une opération logique (comme un `XOR`) afin d'uniformiser la consommation électrique.

* **Hachage sécurisé :** Le mot de passe ne doit pas être stocké en clair dans le binaire du microcontrôleur. On doit sauvegarder le hachage du mot de passe, puis comparer le hachage de la saisie utilisateur avec la valeur enregistrée.


---
> *Note : Afin de formaliser la rédaction de ce rapport et le développement des scripts d'automatisation associés, j'ai eu recours à l'assistance d'un outil d'intelligence artificielle.*