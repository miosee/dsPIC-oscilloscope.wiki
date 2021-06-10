# Schéma-bloc

![](https://github.com/miosee/dsPIC-oscilloscope/blob/main/Documentation/schéma-bloc%20général.png)

Le système est constitué de 4 blocs :
* une [chaine analogique](https://github.com/miosee/dsPIC-oscilloscope/wiki/chaine-analogique), chargée de mettre en forme le signal fourni à l'[ADC](https://github.com/miosee/dsPIC-oscilloscope/wiki/ADC) du µC
* un [micro-contrôleur](https://github.com/miosee/dsPIC-oscilloscope/wiki/dsPIC33FJ128MC802) (µC), chargé de numériser le signal et de le transmettre au PC
* un [convertisseur USB-UART](https://github.com/miosee/dsPIC-oscilloscope/wiki/convertisseur-USB_UART), chargé de faire l'interface entre le µC et le PC
* une [application pour le  PC hôte](https://github.com/miosee/dsPIC-oscilloscope/wiki/Application-PC), chargé de commander le µC ainsi que de récupérer et afficher le signal numérisé.