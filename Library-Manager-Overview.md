![image](https://user-images.githubusercontent.com/168609/177533970-b51e7620-2ec7-428d-9964-b230938a2c98.png)

The library manager is where you create, manage, and organize interfaces, schematics and models. It is structured in 3 panels, on the left you connect to a workspace and browse interfaces grouped under categories, in the middle panel you see all the models and schematics that belong to that interface. And to the right you see all the properties of the schematic/model (top) and the interface (bottom).

In Mosaic, and interface defines the symbol and ports of a group of models/schematics that can be easily swapped out. This allows for easy adjustment of testbenches, design reuse, and testing different topologies. In Mosaic, all MOSFETs from different PDKs have the same interface, allowing to easily adapt a design to a new technology.

# Interface Categories

On the left is a list with categories, which can be unfolded to reveal the interfaces inside them. Categories can be arbitrarily nested, and interfaces can be in multiple categories. The "Everything" category shows all the interfaces as you might expect.

Categories belong to schematics/models rather than interfaces, so when an interface is selected, the middle area only shows the models and schematics belonging to that interface that also belong to the current category. Selecting an interface in the "Everything" category shows all its models and schematics.

**Unstable** Categories are currently assigned in the schematic properties on the right, but in the future could be drag & dropped.

![image](https://user-images.githubusercontent.com/168609/177535593-e83b15a9-adfb-4fcb-abce-0330597acf07.png)
