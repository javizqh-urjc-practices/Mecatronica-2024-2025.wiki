In the first session we just installed IceStudio and check if the installation was succesful. For me I needed to install the python enviroment package for python 3.12 because the older one I had was not working well. After installing that and using the IceStudio AppImage I was able to get it working,because the deb version kept crashing. 

The FPGA that we are using is the Alhambra II.

PICTURE HERE

After some tweaking I downloaded the appropriate board in IceStudio an used one of the examples to check if it worked.

To finish this first session I downloaded the [ICM](https://pypi.org/project/icm/) tool (Icestudio Collection Manager) and use this to download all extra packages that we will use in IceStudio with the next command:
```bash
icm install iceWires iceIO iceGates iceMux iceCoders iceFF iceRegs Collection-Jedi
```

In the next session we started doing challenges to see how to develop in IceStudio.

## Challenges session 14

### Challenge 1: Turn on one led. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto1.ice) 

PICTURE HERE

### Challenge 2: Turn on two leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2.ice) 

PICTURE HERE

### Challenge 2.1: Turn on four leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2-1.ice) 

PICTURE HERE

### Challenge 2.2: Turn on eight leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2-2.ice) 

PICTURE HERE

### Challenge 3: Turn on leds with tags. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto3.ice) 

PICTURE HERE

### Challenge 4: Turn on leds with a button. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto4.ice) 

PICTURE HERE

### Challenge 5: Turn on 2 leds with 2 buttons. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto5.ice) 

PICTURE HERE

### Challenge 6: inverted button. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto6.ice) 

PICTURE HERE

### Challenge 7: 2 leds in opposed states. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto7.ice) 

PICTURE HERE

### Challenge 8:2 leds and 2 buttons using buses. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto8.ice) 

PICTURE HERE

### Challenge 9: Tags and buses [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto9.ice) 

PICTURE HERE

### Challenge 10: Showing a number in 8 leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto10.ice) 

PICTURE HERE

### Challenge 11: Separating and joining buses. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto11.ice) 

PICTURE HERE

### Challenge 12: Counter with leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto12.ice) 

PICTURE HERE

## More complex examples

Here are some cool examples that are a little more complex than the challenge above

### Videogame 6: Pixel control using 2 buttons (Sw1 = Forward, Sw2 = Backwards). [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Videojuego6.ice) 

PICTURE HERE

### Pixel with gravity: Pressing the button launches the pixel up and it falls thanks to gravity. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/PixelGravedad.ice) 

PICTURE HERE