La chaine analogique doit adapter le signal d'entrée à la plage de tension de l'[ADC](https://github.com/miosee/dsPIC-oscilloscope/wiki/ADC).  En effet, le signal d'entrée peut varier de -2V à +2V et la plage de tension de l'ADC du µC est 0V -> 3,3V.

Le signal doit donc être atténué de 4V à 3,3V.  Il faut aussi ajouter un offset pour qu'un signal d'entrée de 0V corresponde à 1,65V à la sortie de la chaine d'acquisition.

Par contre, la chaine ne comprendra pas de filtre de garde : la fréquence d'échantillonnage sera variable, ce qui rend le dimensionnement du filtre compliqué.  De plus, sans filtre de garde, il sera possible d'observer le repliement spectral, ce qui est pédagogiquement intéressant.
