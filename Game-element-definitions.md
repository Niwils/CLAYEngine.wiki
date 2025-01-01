# Game element definitions

## Overview
The role of the CLAY Engine is to be as versatile as possible. As such, the engine provide the following basic elements the game designer is allowed to instantiate with custom settings (not exhaustive description):
* **WorldElement**, an element the player is not allowed to alter or modify. It is generally a simple sprite/animation such as a parking spot, a tree, or any outside object.
* **FacilityElement**, an element that is part of the factory, such as walls, unassigned floor tiles, etc.
* **ItemFamily**, a list of all all Items types the game provides. In the case of a car factory, the item families could be a chassis, a drivetrain, a seat, a wheel, etc.


The game design elements are described in a definition JSON file, called _Game Element definition file_.

This file 