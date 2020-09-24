### Locating CUnit address of your unit

For most of the methods here to created a triggered spell, CUnit editing will be required. To do this we need to locate the CUnit address of the unit casting the spells.

For preplaced units, we can use Pure EUDs with fixed CUnit address.

For units created with triggers, we need to use dynamic CUnit EUDs with EUD Editor 3.

### Static CUnit for preplaced units

In SCMDraft version 0.9.10, when you look at the unit properties, there is an "Index" property.

This Map Index converts to CUnit Index in the following formula:

```
If MapIndex == 0: CUnit Index = 0
If MapIndex > 0: CUnit Index = 1700 - MapIndex
```

### Dynamic CUnit for units created with triggers

Use EUD Editor 3 for this. First create a global variable, then set the next unit pointer to it before creating the unit.

[ADD PIC HERE]

### Non-targeting spells

Usually the best way is to make a button that creates units, then detect the Build Queue of the unit trying to create it.

It won't actually create the unit because Starcraft limits this ability to buildings only.

When a non-building unit tries to create unit, it puts the unit into its Build Queue, then the progress is stuck at 0% until we detect the queue and reset to empty.

Note: "Empty" queue is set to unit 228 (None) instead of unit 0 (Marine).

[ADD PIC HERE]

Note that there was another value being set in the "Reset" trigger. This is the unit's Secondary Order.

Setting it back to 2 (Idle) will stop the unit from "trying to create" the unit. Otherwise, it may show a bug for making an empty unit.

For EUD Editor 3 / Dynamic CUnit version:

[ADD PIC HERE]

### Targeting spells

This is similar as above, but we use Create Building rather than Create Unit.

Creating buildings will let players input a target coordinate for the order. This coordinate is put into CUnit Order Coordinates where we can detect it easily.

The building graphic can be changed to a cursor, a dot, a beacon or like Start Location to mention it was a spell indicator.

Needs to set the order requirement for Build (Protoss) to not limit itself to probes, or it will not work.

[TO BE ADDED]

### Targeting spells costing energy instead of resources

[TO BE ADDED]