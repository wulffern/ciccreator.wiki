The object definition file contains the almost everything except for the placement information, and the connectivity, both of which are in the Netlist.

The two main objects are `header`and `cells`. 

##Header
In `header`you can write whatever you want, everything is ignored by the compiler as long as it follows JSON syntax.

##Cells
`cells` is an array of all the cells in the design. The order of the cells are important, since a cell can't be referenced until it's been created. 

##Cell
Cell is the fundamental object of all objects in the layout (Ok, some object, like Port, inherit only Rect, but most inherit Cell). Cell can be found in `cic-core/src/core/cell.cpp`

###Properties
In the object definition file the Cell can contain certain properties
- name [mandatory] : Name of the cell, must be uniq
- class [optional] : will use `LayoutCell` if it's not specified. In `cic-core/src/core/design.cpp`constructor there is a list of allowed cells
- inherit [optional] : Cell from which this cell will inherit all instructions
- leech [optional] : Cell from which this cell will copy all instructions, but will not follow the inheritance hierarchy. In other words it only cares about the first parent, no grandparents.
- comment [optional] : can occur anywhere, and is ignored by the compiler
- new [optional] : Arguments to use for the constructor (NOT IMPLEMENTED AS OF 2016-06-03)

##Action
Each cell will trigger actions in a specific sequence. The sequence is as follows:
- Create object if the class exists
- Set name
- Run `afterNew`
- Set all properties

 The function that are called can be put into sequence with the following actions:
- afterNew  : Happens just after the object has been created, but before properties are set
- beforePlace : Happens after
