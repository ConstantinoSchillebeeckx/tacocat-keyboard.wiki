# PCB

## PCB BOM

[BOM](https://www.digikey.com/classic/RegisteredUser/BOMBillOfMaterials.aspx?path=1&exist=1&id=5155922)

# Wooden keys

### CAM

Cutting out wooden keys starts with a 3D model of the keys we need, I put together a small assembly of various keys (download [here](http://a360.co/2po9zOA)) and laid them out close to one another.  In the render below you'll see that I also added two holes for alignment pins. These pins will make more sense later, just know we need them because we will be cutting on two sides of our stock piece of wood - without them it'd be almost impossible to align things properly.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/render_cam.png' />

From CAD (computer aided design) we jump into CAM (computer aided manufacturing) - this is where we setup how parts will get cut out. Our workflow is organized around *setups* which define a particular orientation of our stock material; the steps will look like this:
- setup1 (top of keys)
  - roughing pass to get rid of bulk material
  - detail cut of outside key surface
- setup2 (bottom of keys)
  - roughing pass to get rid of bulk material
  - detail cut of the inside of the switch stem
  - detail cut of the inside of the key
- setup3
  - laser etch the key caps
- setup4 (same as setup2)
  - cutout the keys

When putting together your *setups* it's important that the work coordinate system (WCS) be placed in the proper position (and with Z pointing 'up'). In the images below, you'll notice the WCS has been placed at the center of one of the pins; you'll also notice that as the part is flipped, the WCS of the new setup is essentially in the same spot (from the perspective of the machine) - this ensure things are aligned on both sides of the setups.

<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/cam_SS_top.png' />
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/cam_SS_bottom.png' />

Once you have your CAM properly setup, you can export the G-code for the CNC.

:fire: I've setup my model in SI units; depending on your CNC setup, you'll want to export your G-code in the proper units - in my case I exported everything in *Imperial* units.

### End mills

Before cutting out your parts, you'll need the proper end mills, I'm using the following:

- [1/4" flat](https://www.amazon.com/CGC-Tools-CEM14F2-Primate-Diameter/dp/B00NHDT91I)
- [1/8" ball nose](https://www.amazon.com/dp/B01AIMCLHY/ref=cm_sw_r_cp_ep_dp_6-d2ybDB1ZYP3)
- [1/32" flat](https://www.amazon.com/gp/product/B006KVFBNE/)

### Stock setup

To ensure that our part get aligned properly after we flip it, we'll be using alignment pins. Instead of cutting holes into the CNC surface, I'm going to be using a sacrificial plank between our stock and the CNC surface. 

:fire: You'll want to plane both contact surfaces so that they are perfectly parallel - this is important because if they aren't, things won't align when flipping your stock.

You'll notice I've attached this sacrificial piece with 4 screws and ensured it sits flush with the CNC surface.
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/wooden_keycaps-1.jpg'/>

Then we attach our stock, I'm using a piece of leopard hardwood to test how the keys turn out. **Plane it** and attach it to your sacrificial plate and ensure it sits flush with it.
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/raw/master/assets/img/wooden_keycaps-2.jpg'/>

Zero all your axes and make sure your screws stay out of the way; here I'm comparing to a previously cut piece to get a sense of where my cuts are going to land - looks like the screws won't get hit!
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/blob/master/assets/img/wooden_keycaps-3.jpg' />

This is what our part looks like after the alignment pins have been drilled and the top roughing cut has finished; our keys are starting to take shape!
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/blob/master/assets/img/wooden_keycaps-5.jpg' />

After the detailed cuts you can see that our keys have taken their final outside form. I'm not very happy about how this wood turned out, I don't think I'm going to be using it for the final version of the keyboard.
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/blob/master/assets/img/wooden_keycaps-6.jpg' />

With the top setup finished, we can flip our part. Make sure you're flipping it around the proper axis, otherwise things won't line up; I've indicated the rotation axis with the blue lines and arrow.
<img src='https://github.com/ConstantinoSchillebeeckx/tacocat-keyboard/blob/master/assets/img/wooden_keycaps-7.jpg' />

# Case

# Assembly