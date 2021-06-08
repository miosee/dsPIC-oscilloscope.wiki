# Schéma-bloc

![](https://github.com/miosee/dsPIC-oscilloscope/blob/main/Documentation/schéma-bloc%20général.png)

Le système est constitué de 4 blocs :
* une chaine analogique, chargée de mettre en forme le signal fourni à l'[ADC](https://github.com/miosee/dsPIC-oscilloscope/wiki/ADC) du µC
* un micro-contrôleur (µC), chargé de numériser le signal et de le transmettre au PC
* un convertisseur USB-UART, chargé de faire l'interface entre le µC et le PC
* un PC, chargé de commander le µC ainsi que de récupérer et afficher le signal numérisé.

# La chaine analogique

La chaine analogique doit adapter le signal d'entrée à la plage de tension de l'ADC.  En effet, le signal d'entrée peut varier de -2V à +2V et la plage de tension de l'ADC du µC est 0V -> 3,3V.
Le signal doit donc être atténué de 4V à 3,3V.  Il faut aussi ajouter un offset pour qu'un signal d'entrée de 0V corresponde à 1,65V à la sortie de la chaine d'acquisition.
Par contre, la chaine ne comprendra pas de filtre de garde : la fréquence d'échantillonnage sera variable, ce qui rend le dimensionnement du filtre compliqué.  De plus, sans filtre de grade, il sera possible d'observer le repliement spectral, ce qui est pédagogiquement intéressant.

# Le micro-contrôleur

Le micro-contrôleur n'a pas besoin de performances particulières. Le projet aura uniquement besoin de 3 périphériques qu'on trouve dans tous les µC : 
* un ADC pour numériser le signal
* un TIMER pour définir la période d'échantillonnage
* un UART pour communiquer avec le PC.  Certains µC possède un périphérique USB, mais leur utilisation est BEAUCOUP plus compliquée que celle d'un UART et nous pouvons nous contenter des performances de l'UART.

Nous utiliserons un [dsPIC33FJ128MC802](https://github.com/miosee/dsPIC-oscilloscope/wiki/dsPIC33FJ128MC802)

# Le convertisseur USB-UART

# Le PC

