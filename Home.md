# Getting started
There are three input files needed to run the compiler
- Technology file (examples/tech.json)
- Object definition file (examples/devices.json)
- Netlist in SPICE (examples/devices.spi)


#Technology file
The technology file is divided into sections: layers, technology, rules
##layers
All GDSII layers used must be described here. Some common layers are OD, PO, M1, M2, etc. But you can define your own layers, for example
```
"PO"  : { "number" : 7,         //GDS layer number
          "datatype" : 0,       //GDS layer datatype
          "material" : "poly",  //Type of layer [poly,cut,metal,marker,implant]    
          "previous" : "",      //Previous layer in the connect stack. for M1 it would be CO
          "next" : "CO",        //Layer to used to connect to the next routing layer
          "pin" : "PO_pin" ,    //Layer to be used for pins in this layer (i.e port text)
          "color" : "red"       //Color of layer in cic-gum
        }
```