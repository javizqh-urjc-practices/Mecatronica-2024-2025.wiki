In the 11 session it was just an introduction to why pcbs are important and that we were going to use KiCad to design them.

In the 12 session we start using KiCad. I am having multiple errors of KiCad segfaulting and not launching at all with whatever version I'm using. To solve this I started using the AppImage and it worked fine.

To learn the basics of pcb developing using KiCad we designed a basic one that will house 2 leds.

This board will need to have 2 pins for each leds voltage and another one for ground.

The first step will be doing the basic sketch for this problem:

![Basic Sketch](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session12/Pcb1.png)


After checking our design with the included checker we find out that we are missing a flag. This flag will tell the design which line will carry power.

![Basic Sketch With Flag](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session12/Pcb2.png)

With the checker passed we now can continue with the creation of our pcb. The next step is designing the real pcb.

First we connect everything together:

![Basic PCB](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session12/Pcb3.png)

And then we run the cables, taking into account the different voltages to use different wire widths.

![PCB](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session12/Pcb4.png)

Lastly we can render our PCB in 3D after adding the parts we need from the vast lybrary that KiCad has.

![PCB 3D](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/blob/main/img/session12/Pcb5.png)

All the files from this project can be found [here](https://github.com/javizqh-urjc-practices/Mecatronica-2024-2025/tree/main/session12).