This guide will walk you through the assembly process of the tacocat keyboard PCB.

The board can be ordered from [OshPark](https://oshpark.com/) by clicking the image below.

<a href="https://oshpark.com/shared_projects/jsQ9hCTr"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a>

### Layout & design

The general layout and connectivity of the circuit boards is shown below; the two boards communicate via the I2C bus. The Eagle design files can be downloaded [here](https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/tree/master/PCB).

<img src="https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/circuit_layout.png" width=500 />


### BOM

A complete list of materials needed to build the board can be found [here](https://www.digikey.com/classic/RegisteredUser/BOMBillOfMaterials.aspx?path=1&exist=1&id=5155922).


### Assembly

#### A note on tools

I've designed the board with as many through hole components as I could to make it easier to solder for those that don't have a lot of experience with it. That being said, there are multiple [SMD](https://en.wikipedia.org/wiki/Surface-mount_technology) components which are quite small and can be difficult to solder. Having the proper tools will make this much easier including:
- a small tipped soldering iron
- flux
- small diameter solder
- a good light & loop
- some sort of volt meter to check continuity
- tweezers

#### Before starting

Because the boards are symmetric, and if you're working on both sides as the same time, it's easy to get confused which board is which. During assembly, I added parts where I shouldn't have because it's difficult to tell the boards apart. I'd suggest putting a colored sticky note on one of the boards to distinguish it from the other OR just working on one board at a time!

#### Micro USB (underside)

We begin with perhaps the most difficult part to solder: the micro USB port. If you haven't soldered something this small, I'd recommend you watch this [video](https://www.youtube.com/watch?v=jGZKsuaJlpo&t=37m18s) for some great advice. My approach was to tin the pins on both the board and the port. With a wish and a prayer hopefully you get some good connectivity.

:whale: on the next revision of the PCB, I'll be using a [different micro USB port](https://www.digikey.com/product-detail/en/wurth-electronics-inc/629105136821/732-3155-1-ND/2627308) that has (I'm hoping) pins that are a bit easier to solder; I'll also be making the pads longer.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-1.jpg' />

#### LIPO JST (underside)

When soldering the JST connection on the underside of the board, don't forget to solder the front corners; this will add mechanical strength to the port.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-2.jpg' />

#### TRRS (underside)

Add the TRRS passthrough jacks on the underside **left** half of the keyboard. This is the point where I wasn't careful and added them to the wrong side 😢 

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-3.jpg' />

#### Pogo pins (underside)

The design calls for the male pins to be attached to the **left** half of the board - I accidently added them to the wrong side. This won't impact any functions of the board; however it does mean I'll have to use (the more expensive) male end to any add-on modules I build.

:whale: the male pins have two plastic alignment pins on the part - you'll have to either cut those off or enlarge the drill holes in the PCB for them to fit. I went with the latter.

The female pins are attached to the **right** half of the board; I first soldered the male side and then placed the boards end to end so that I could align the female ports. I then soldered a single pin and ensure things were properly aligned.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-4.jpg' />

#### LEDs (topside)

Next up are the LEDs - I first tinned one of the pads for each LED and used this (along with tweezers) to get the LED module in place and aligned.  I did this for an entire row and then ensure they were sitting flat on the board before soldering the remaining 3 pads.

:whale: careful to align the LED in the proper pin orientation!

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-6.jpg' />

With a single row finished, I attached the board to a random Arduino I had laying around and ensure all the LEDs were working and attached properly.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-5.jpg' />

For those wondering, I checked the current draw on a full half board of 22 LEDs

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/current_draw.png' />

I found that:
- at full brightness of all three colors, draw was ~0.8A (0.036A per LED)
- each color drew the same amount of current no matter the brightness
- even a PWM value of 100 is quite bright!

NOTE: the above values were recorded at 5V, whereas as the system will be running at 3.3V.

#### Passives

Next we do all the passives (capacitors & diodes) - you can solder these on either the top or bottom side. I'd recommend placing them all first and then soldering them all in place; this will make things go faster.

:whale: careful to align the diodes in the proper pin orientation!

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-7.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-8.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-9.jpg' />

#### Headers

For the male headers, I like to use a breadboard to get them aligned properly; place them in the board and then put the PCBs on the headers. Solder away!

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-10.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-11.jpg' />

#### Cherry MX switches

I decided to go with the Cherry MX milky white keys, which I couldn't find in the PCB mount version (with the alignment pins). So I cutout the [panel](https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/blob/master/assets/laser/panel_layout.dxf) in some scrap plexi and placed the keys top down into the holes. Then I put the PCB on the switches and used a weight to add some down force to the switches so that they would square up in the panel.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-13.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-14.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-15.jpg' />


#### Microcontroller

Before you go soldering the ESP32 in, I highly recommend that you check the continuity of all the power pins. To do that, check that the `VBAT` & `VUSB`  pins aren't shorted with any of the other header pins (use the continuity tester).

You'll also want to unsolder the built-in LIPO plug that comes with the Sparkfun board, otherwise the board that installs on the right half won't fit. 

:whale: Speaking of which, be careful to solder the boards in the correct way; notice that one sits upside down compared to the other. The left keyboard half gets the ESP32 installed with the Sparkfun logo visible; the right keyboard half gets the ESP32 installed with the Sparkfun logo hidden.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-12.jpg' />

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-16.jpg' />