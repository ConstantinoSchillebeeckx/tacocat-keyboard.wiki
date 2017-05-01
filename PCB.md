:construction: this repo is still in progress of being completed :construction:

This guide will walk you through the assembly process of the tacocat keyboard PCB.

The board can be ordered from [OshPark](https://oshpark.com/) by clicking the image below.

<a href="https://oshpark.com/shared_projects/jsQ9hCTr"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a>

### Layout & design

The general layout and connectivity of the circuit boards is shown below; the two boards communicate via the I2C bus. The Eagle design files can be downloaded [here](https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/tree/master/PCB).

<img src="https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/circuit_layout.png" width=500 />


### BOM

A complete list of materials needed to build the board can be found [here](https://www.digikey.com/classic/RegisteredUser/BOMBillOfMaterials.aspx?path=1&exist=1&id=5155922).


### Assembly

**A note on tools** 

I've designed the board with as many through hole components as I could to make it easier to solder for those that don't have a lot of experience with it. That being said, there are multiple [SMD](https://en.wikipedia.org/wiki/Surface-mount_technology) components which are quite small and can be difficult to solder. Having the proper tools will make this much easier including:
- a small tipped soldering iron
- flux
- small diameter solder
- a good light & loop
- some sort of volt meter to check continuity

#### Micro USB

We begin with perhaps the most difficult part to solder: the micro USB port. If you haven't soldered something this small, I'd recommend you watch this [video](https://www.youtube.com/watch?v=jGZKsuaJlpo&t=37m18s) for some great advice. My approach was to tin the pins on both the board and the port. With a wish and a prayer hopefully you get some good connectivity.

:whale: on the next revision of the PCB, I'll be using a [different micro USB port](https://www.digikey.com/product-detail/en/wurth-electronics-inc/629105136821/732-3155-1-ND/2627308) that has (I'm hoping) pins that are a bit easier to solder; I'll also be making the pads longer.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-1.jpg' />

#### LIPO JST

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-2.jpg' />

### TRRS

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-3.jpg' />

#### Pogo pins

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-4.jpg' />

#### LEDs

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-5.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-6.jpg' />

#### Passives

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-7.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-8.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-9.jpg' />

#### Headers

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-10.jpg' />

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-10.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-11.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-12.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-13.jpg' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/pcb-14.jpg' />

