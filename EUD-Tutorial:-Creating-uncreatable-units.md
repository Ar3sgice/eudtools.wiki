### Uncreatable units

Normally, some units are available in SCMDraft but cannot be created via triggers.

Example: Aldaris, Vespene Orb, Dark Swarm, Start Location.

### How to solve the problem

Set the "StarEdit Availability Flags" for the unit. Set flag 0x02 "Unit Listing & Palette" to allow creation.

```
Masked MemoryAddr(6690500, Set To, 2, 2); // Start Location; set mask = value to only change that flag.
Create Unit("Player 1", "Start Location", 1, "Anywhere");
```

Note that some units still cannot be created after setting this, for example Scarabs and Interceptors.

Mineral Fields and Vespene Geyser are also special that they always become player 12 when created.

### Creating buildings off terrain boundaries

Set its "Building Dimensions" to 5x5. For example, for Photon Cannon:

```
MemoryAddr(6695656, Set To, 327685);
Create Unit("Player 1", "Protoss Photon Cannon", 1, "Anywhere");
```

This will create the Photon Cannon even if the terrain is unplaceable for buildings or if some units occupy the place.

However, the location it actually gets created will drift for 1 grid to the top-left from its original location.