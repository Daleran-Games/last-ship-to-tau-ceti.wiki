## Player and Control
Right now two options need to be tested to see which system plays together.
### Indirect
The player and/or characters are not controlled directly. Rather the player uses the mouse to select ship systems and options in order to play the game.
### Direct
The player controls a platformer character that he moves around the ship performing all of the various tasks.

## Ship
### Compartments
The ship will be made of various compartments which link systems together and provide a container for all the parts. Each compartment has a frame, part slots, and state. Part slots are a template for what kinds of parts can go in the slot.

**Compartment States**
* Sealed: Does the compartment contain atmosphere? If not then the it will leak based on the amount of sealed it is.
* Power: The amount of electricity currently available for use in this compartment. If the compartment does not have power the light will turn off and atmospheric system will stop functioning.
* Thermal: The internal temperature of the atmosphere in the compartment and the rates at which it is gaining and losing air.


### Systems
The ship will consist of various systems of multiple parts that must be managed by the player. The list below is categorized by the importance of each system to test the concepts.
1. **Power:** Power is created by converting a fuel into power. The power systems are then distributed throughout the ship via conduits. Conduits can be placed on a grid system to route power anywhere in a ship. Almost all ship systems use power in some way.
2. **Fuel:** Fuel is moved around the ship primarily to fuel both the reactor and the engine. It is combustible hit with projectiles.
3. **Damage and Condition:** Each part can take damage and has a condition. Parts that are active will slowly have their condition be decreased over time through use. Using a part harder will cause it to become damaged faster.
4. **Cargo:** 
5. **Propulsion:** The engine of the ship consumes power and fuel to get the ship to the destination faster.
6. **Oxygen:** Each compartment has an atmosphere level which must be maintained by the recycling and addition of oxygen from the oxygen tanks. 
7. **Heating & Cooling:** Heat flows from parts and through the ship to radiators which disperse the heat. Ship cabin temperature must also be maintained or else the crew will sustain damage.
8. **Sensors and Radar:** Controls not only your ability to detect threats along your travel path but also give each part a radar cross section which determine's its ability to be detected.
9. **Armor:** Armor is a closely related to condition but not quite the same. Armor is the the ability of any part to stop a projectile from passing through it. The projectile can pass by, pass through, or be stopped by the part.
10. **Radiation:** Radiation can slowly damage electronics and crew. Shielding can help stop radiation damage.

### Parts & Items
The ship is nothing more than a collection of parts. Other than the frame, everything on a ship is a parts. Parts will come in various sizes that can live in compartments. Some parts can be stacked and other parts 

**Part Properties**
* Conditions: The condition of the part.
* Quality: Handles how the condition of the part degrades with normal use.
* Armor: How the part stops projectiles or damage from cascading.
* Size: The size of the part relative to other parts (Tiny, Small, Medium, Large, Huge, Hull) Also controls whether a projectile will miss the part or hit the part.
* Heat: The thermal capacity of the part, the rate it can exchange it, and the current heat of the part.

**Part States**
* Installed: The part is installed in a compartment and is in use. It cannot be moved without uninstalling it.
* Secured: The part is not installed but is stored and secured on the ship, either in a crate, shelf, or floor attachment. 
* Active: The part is installed and actively functioning. Not all parts need to be activated, only parts that actively do something such as a reactor. 

## Combat

## Universe