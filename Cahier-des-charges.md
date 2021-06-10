## Contraintes

* Le système sera basé sur le micro-contrôleur utilisé dans le projet intégré : le [dsPIC33FJ128MC802](https://github.com/miosee/dsPIC-oscilloscope/wiki/dsPIC33FJ128MC802)
* La tension d'entrée sera comprise entre -2V et +2V (c'est la plage de sortie du générateur du Picoscope que nous utiliserons source de signal pour tester notre système)
* La fréquence d'échantillonnage doit pouvoir varier de 100Hz à 100kHz
* Le déclenchement (trigger) d'une acquisition est donné par le PC
* Une acquisition comprend 1000 échantillons.


## Analyse des fonctionnalités nécessaires
* Le choix du µC est imposé. Il constituera le bloc central de notre système.  Il contiendra le code embarqué (firmware) de notre système.
* Notre µC possède un [ADC](https://github.com/miosee/dsPIC-oscilloscope/wiki/ADC), que nous utiliserons donc pour numériser le signal. Sa plage d'entrée  est [0V -> 3,3V].  Nous aurons donc besoin d'une chaine analogique pour transformer le signal d'entrée puisqu'il varie [-2V -> 2V].
* Par contre, notre µC ne possède pas de périphérique USB.  Nous utiliserons un [convertisseur USB-UART](https://github.com/miosee/dsPIC-oscilloscope/wiki/Convertisseur-USB-UART), qui sera notre 3ème bloc fonctionnel.
* Enfin, il faudra écrire une [application pour le PC hôte](https://github.com/miosee/dsPIC-oscilloscope/wiki/Application-PC).  Nous l'écrirons en Python.

Sur base de cette première analyse, nous pouvons dessiner un [schéma-bloc général](https://github.com/miosee/dsPIC-oscilloscope/wiki/schéma-bloc-général) de notre système.

