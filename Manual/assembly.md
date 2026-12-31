# Long John Toolsetter 2.0 build guide

For the Milo V2.0 and Miley V2.0. For the Milo V1.5, see the [V1 instructions](https://millenniummachines.github.io/docs/long-john/assembly_manual/assembly_manual/).

<img src="images/overview.png" width="600" alt="Exploded view of the toolsetter with all its parts">

## Parts

| Part | Standard | Qty | Notes |
|---|---|---:|---|
| Housing | | 1 | Printed: [Toolsetter-Housing-S.stl](../stls/Toolsetter-Housing-S.stl) |
| 5x7x8 mm sleeve bearing | | 2 | In a HartK sexbolt kit |
| M5x20 sex bolt | | 1 | In a HartK sexbolt kit |
| M4x6 SHCS | ISO 4762 / DIN 912 | 1 | In a HartK sexbolt kit |
| M2x10 self-tapping screw for plastic | | 4 | In a HartK sexbolt kit |
| HartK sexbolt PCB | | 1 | In a HartK sexbolt kit |
| 6x30 mm pin | ISO 2338 / DIN 7 | 1 | Reference surface for a touch probe |
| M6x10 BHCS | ISO 7380-1 | 2 | Bolts the toolsetter to a Fixated V2 plate |
| Cable with a 2-pin JST-XH plug | | 1 | Long enough to reach your control board |

You also need medium-strength threadlocker.

## Printing

These are the "S" (structural) settings from the Milo V2.0 print list:

| Material | Nozzle | Layer height | Walls | Top/bottom layers | Infill |
|---|---|---|---:|---:|---|
| ABS | 0.4 mm | 0.2 mm | 6 | 6 | 45%, gyroid or cubic |

Print it flat on its base, the way the STL is oriented. The support for the PCB pocket is part of the STL, so leave slicer supports off. It is made for 0.2 mm layers, so don't change the layer height.

## Assembly

### 1. Remove the printed support

<img src="images/step1-support.png" width="500" alt="The printed support comes out of the bottom of the housing">

Pry the support block out of the bottom of the housing with a small flat screwdriver. Clean up any strands left in the pocket so the PCB can sit flat.

### 2. Fit the bearings and the pin

<img src="images/step2-bearings-pin.png" width="500" alt="Two bearings go into the tower and the pin into the hole beside it">

1. Press both bearings into the tower from the top, one after the other, until they stop on the ledge inside. The upper one stands about 3 mm out of the tower.
2. Push the pin into the hole next to the tower until it reaches the bottom. Its top ends up about 1 mm below the top of the tower.

The top of the pin is a reference surface, so it must not move. If it is loose, glue it in.

### 3. Fit the bolt

<img src="images/step3-bolt.png" width="500" alt="The bolt goes in from the top and the M4 screw from below">

1. Slide the sex bolt through the bearings from the top.
2. Put a little threadlocker on the M4x6 screw and screw it into the bolt from below.
3. Check that the bolt slides up and down freely under its own weight.

The machine vibrates a lot, and this screw will work loose without threadlocker. Keep threadlocker off the plastic, because it can weaken ABS.

If you want to help the bolt return, you can fit a light compression spring around it, under its head. It isn't required.

### 4. Fit the PCB

<img src="images/step4-pcb.png" width="500" alt="The PCB goes into the bottom of the housing with four screws">

1. Put the PCB into the pocket with the switch facing up and the connector towards the cable opening.
2. Fasten it with the four M2x10 screws. Don't use threadlocker, and don't overtighten them: they cut their own thread in the plastic.
3. Press the bolt and release it. The switch should click, and the bolt should come back up.

### 5. Bolt it to the table

<img src="images/step5-mount.png" width="500" alt="Two M6 screws hold the toolsetter to the table">

1. Plug the cable into the PCB through the opening.
2. Bolt the toolsetter to two M6 holes that are 60 mm apart, using the M6x10 screws. On a Fixated V2 plate, that is every third hole. For another table, pick a screw length that suits its holes: the base is 4.5 mm thick.

Choose a place the spindle can reach, out of the way of your work and clamps. The bolt and the pin must both be within reach: a touch probe measures the pin, and tools touch off on the bolt.

## Wiring

The toolsetter is a normally open switch with two wires. They can go either way round.

| Board | Connect to |
|---|---|
| Scylla | The toolsetter input: **PE7** and **GND**. Leave V-TOOL empty. |
| Fly CDYv3 (Milo V1.5) | The **Z-MAX** endstop connector, as in the [V1 instructions](https://millenniummachines.github.io/docs/long-john/assembly_manual/assembly_manual/#electronics-assembly) |

The Scylla has jumpers for the toolsetter input. See [Touch probe and toolsetter](https://millenniummachines.github.io/docs/milo_2.0/install_rrf/#touch-probe-and-toolsetter) for how to set them, and for the matching `toolsetter.g`.

## Check it

With the board on, send this in the Duet Web Control console:

```gcode
echo sensors.probes[1].value[0]
```

It should show `0`. Hold the bolt down and send it again: it should now show `1000`. If it is the wrong way round, see [Check inputs and motion before first use](https://millenniummachines.github.io/docs/milo_2.0/install_rrf/#check-inputs-and-motion-before-first-use).

Then set the toolsetter up in [nxt](https://millenniummachines.github.io/docs/nxt/install/) or [MillenniumOS](https://millenniummachines.github.io/docs/millennium-os/manual/chapters/20_installation/). When it asks for a reference surface, use the top of the pin.
