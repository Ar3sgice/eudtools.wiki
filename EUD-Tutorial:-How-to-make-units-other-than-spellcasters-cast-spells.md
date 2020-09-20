### First of all

Add spell buttons and requirements for that unit. Of course, there are other tutorials about this, so you already knew how to do this.

What you don't know is how to get a unit that originally cannot cast spells to do it.

### The Problem

Units other than traditional spellcasters have no castspell animation. Most of the spells require a castspell animation to cast successfully, more specifically, an opcode `0x27 castspell` in their animation `+7 CastSpell`.

### Spells that do not require this animation

Some of the spells don't require this animation, and can be added to all units with no problem. These include:

- Stim Packs
- Spider Mines
- Scanner Sweep
- Defensive Matrix (it uses its own animation)
- Recall
- I think there is more but haven't tested all

### Iscript Index

Since the problem is having no animation, we can change unit graphics to spellcasters having the animations... but that's certainly the solution we want.

We want them to keep their original unit models, while somehow getting an animation they don't have.

Changing the Iscript Index in images.dat can help with this. It makes the unit (or any other image) use the iscripts (image scripts) for another unit, while keeping their own unit model.

[TO BE ADDED]

### Picking Iscripts

[TO BE ADDED]

### Using another unit

[TO BE ADDED]

### Using the Attack Animation with CUnit/Orders

[TO BE ADDED]