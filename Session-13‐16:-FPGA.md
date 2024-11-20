In the first session we just installed IceStudio and check if the installation was succesful. For me I needed to install the python enviroment package for python 3.12 because the older one I had was not working well. After installing that and using the IceStudio AppImage I was able to get it working,because the deb version kept crashing. 

The FPGA that we are using is the Alhambra II.

![Alhambra II Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session13/ex.jpg)

After some tweaking I downloaded the appropriate board in IceStudio an used one of the examples to check if it worked.

To finish this first session I downloaded the [ICM](https://pypi.org/project/icm/) tool (Icestudio Collection Manager) and use this to download all extra packages that we will use in IceStudio with the next command:
```bash
icm install iceWires iceIO iceGates iceMux iceCoders iceFF iceRegs Collection-Jedi
```

## Challenges session 14
In the next session we started doing challenges to see how to develop in IceStudio.

### Challenge 1: Turn on one led. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto1.ice) 

![Challenge 1 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex1.png)

### Challenge 2: Turn on two leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2.ice) 

![Challenge 2 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex2.png)

### Challenge 2.1: Turn on four leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2-1.ice) 

![Challenge 2.1 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex2.1.png)

### Challenge 2.2: Turn on eight leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto2-2.ice) 

![Challenge 2.2 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex2.2.png)

### Challenge 3: Turn on leds with tags. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto3.ice) 

![Challenge 3 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex3.png)

### Challenge 4: Turn on leds with a button. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto4.ice) 

![Challenge 4 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex4.png)

### Challenge 5: Turn on 2 leds with 2 buttons. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto5.ice) 

![Challenge 5 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex5.png)

### Challenge 6: inverted button. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto6.ice) 

![Challenge 6 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex6.png)

### Challenge 7: 2 leds in opposed states. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto7.ice) 

![Challenge 7 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex7.png)

### Challenge 8: 2 leds and 2 buttons using buses. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto8.ice) 

![Challenge 8 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex8.png)

### Challenge 9: Tags and buses [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto9.ice) 

![Challenge 9 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex9.png)

### Challenge 10: Showing a number in 8 leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto10.ice) 

![Challenge 10 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex10.png)

### Challenge 11: Separating and joining buses. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto11.ice) 

![Challenge 11 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex11.png)

### Challenge 12: Counter with leds. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Reto12.ice) 

![Challenge 12 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/Ex12.png)

## More complex examples

Here are some cool examples that are a little more complex than the challenge above

### Videogame 6: Pixel control using 2 buttons (Sw1 = Forward, Sw2 = Backwards). [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/Videojuego6.ice) 

![Example 1 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/ex1.png)

### Pixel with gravity: Pressing the button launches the pixel up and it falls thanks to gravity. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session13/PixelGravedad.ice) 

![Example 2 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session14/ex2.png)

## Examples from session 15

In this session we were taught how to control signals and clocks. Here are some of the best examples of using this to modulate the brightness of some leds using PWM, control some motors and make some sound.

### Example 1: PWM at 50Hz. 10% brightness. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session15/PWM.ice)

![Example 1 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session15/ex1.png)

### Example 2: PWM at 50Hz. Led 0 has 10% brightness. Pressing the button increases it to 60%. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session15/PWM2.ice)

![Example 2 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session15/ex2.png)

### Example 3: PWM at 50Hz. Leds with 8 intensities using a table. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session15/PWM3.ice)

![Example 3 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session15/ex3.png)

### Example 4: Motor switching between 2 positions. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session15/Servo.ice)

![Example 4 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session15/ex4.png)

### Example 5: Motor switching between 3 positions. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session15/Servo2.ice)

![Example 5 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session15/ex5.png)

### Example 6: Play the DO-RE-MI-LA sequence using a button. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session15/Notas.ice)

![Example 6 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session15/ex6.png)

## Examples from session 16

In this session we were taught use a Risc-V processor inside the FPGA. We are using the [FemtoRV](https://github.com/BrunoLevy/learn-fpga) created by [Bruno Levy](https://github.com/BrunoLevy). Here are some examples of how to use it.

### Example 1: Counter with a Risc-V processor. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session16/RiscV1.ice)

![Example 1 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session16/ex1.png)

### Example 2: Counter with a Risc-V processor using a RiscV block. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session16/RiscV2.ice)

![Example 2 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session16/ex2.png)

### Example 3: Light leds with a Risc-V processor. [Code here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/session16/BTNS-led.ice)

![Example 3 Image](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session16/ex3.png)