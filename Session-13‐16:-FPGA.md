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

### Reto 1: Encender un led. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto1.ice) 

PICTURE HERE

### Reto 2: Encender dos led. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2.ice) 

PICTURE HERE

### Reto 2.1: Encender cuatro led. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2-1.ice) 

PICTURE HERE

### Reto 2.2: Encender ocho led. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2-2.ice) 

PICTURE HERE

### Reto 3: Encender leds con etiquetas. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto3.ice) 

PICTURE HERE

### Reto 4: Encender led con un pulsador. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto4.ice) 

PICTURE HERE

### Reto 5: Encender 2 leds con 2 pulsadores. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto5.ice) 

PICTURE HERE

### Reto 6: Pulsador invertido. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto6.ice) 

PICTURE HERE

### Reto 7: Dos LEDs en oposición de fase. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto7.ice) 

PICTURE HERE

### Reto 8: Dos leds y dos pulsadores en buses. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto8.ice) 

PICTURE HERE

### Reto 9: Etiquetas y buses. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto9.ice) 

PICTURE HERE

### Reto 10: Mostrando un número en los 8 LEDs. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto10.ice) 

PICTURE HERE

### Reto 11: Separando y juntando buses. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto11.ice) 

PICTURE HERE

### Reto 12: Contador con Leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto12.ice) 

PICTURE HERE