# PCB

## PCB BOM

[BOM](https://www.digikey.com/classic/RegisteredUser/BOMBillOfMaterials.aspx?path=1&exist=1&id=5155922)

# Wooden keys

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

# Case

# Assembly