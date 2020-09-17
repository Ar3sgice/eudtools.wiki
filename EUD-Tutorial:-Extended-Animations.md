### Orders.dat Animation

There is a field called "Animation" in Orders.dat. It controls the animation that runs when a unit uses the order.

It only works for the spell-casting orders such as "Use Ability (Stasis Field)". Normally, it is set to "Cast Spell" (7).

Some spells don't use those orders, e.g. ScannerSweep, DefensiveMatrix and StimPacks. These spells can be given to any unit without worrying about castspell animations.

### Extended Animations

In fact, this value is not limited to regular animations (0-27). We can set the value to up to 255.

When the value is above the regular limit, its iscript will overflow the regular header and enter the unknown region, and play animation scripts normally impossible to reach.

Check here for decompiled code for those extended animations: [https://ar3sgice.github.io/eudtools/Include/IceDC.html](https://ar3sgice.github.io/eudtools/Include/IceDC.html)

![](https://github.com/Ar3sgice/eudtools/blob/master/Include/Wiki/defi61.jpg?raw=true)

Protip: you can press up and down arrows in the input field to comfortably go through codes.

### But if the animation has no castspell command the unit won't cast the spell! What's the point of doing this!?

Incorrect. It still drains the mana, which means if we detect the change via CUnit we can make it trigger a spell.

Also sometimes there are animation codes that get lucky enough to run into a 0x27 castspell, albeit really rare.

### Examples

```
Masked MemoryAddr(6704592, Set To, 1241513984, -16777216);
```

This changes Stasis Field order animation to 74.

Whenever an arbiter casts stasis field, the script adds an archon being and an archon swirl to the arbiter.

![](https://raw.githubusercontent.com/Ar3sgice/eudtools/master/Include/Wiki/arbiterarchon.jpg)

```
playfram	0x12	# frame set 1
wait	1
nobrkcodestart
wait	1
playfram	0x13	# frame set 1
wait	2
playfram	0x14	# frame set 1
wait	2
playfram	0x15	# frame set 1
wait	2
playfram	0x16	# frame set 1
wait	2
playfram	0x17	# frame set 1
wait	2
playfram	0x18	# frame set 1
wait	2
playfram	0x19	# frame set 1
wait	2
playfram	0x1a	# frame set 1
wait	2
imgol	135 0 0
imgol	136 0 0
sigorder	4
nobrkcodeend
wait	2
playfram	0x00	# frame set 0
wait	1
playfram	0x01	# frame set 0
wait	1
playfram	0x02	# frame set 0
wait	1
playfram	0x03	# frame set 0
wait	1
playfram	0x04	# frame set 0
wait	1
playfram	0x05	# frame set 0
wait	1
playfram	0x06	# frame set 0
wait	1
playfram	0x07	# frame set 0
wait	1
playfram	0x08	# frame set 0
wait	1
playfram	0x09	# frame set 0
wait	1
playfram	0x08	# frame set 0
wait	1
playfram	0x07	# frame set 0
wait	1
playfram	0x06	# frame set 0
wait	1
playfram	0x05	# frame set 0
wait	1
playfram	0x04	# frame set 0
wait	1
playfram	0x03	# frame set 0
wait	1
playfram	0x02	# frame set 0
wait	1
playfram	0x01	# frame set 0
wait	1
goto	9826
```

The archon beings can use attacks together with the arbiter main image, doubling every attack with an archon beam.

If it casts another stasis field, another pair of archon being and swirl will be added.