Still a work in progress

This page runs through the tests I conduct on a newly assembled and flash board to verify all functions are working. Testing is manually done as this is a likely low-quantity device with no need for elaborate automated testing.

Testing is conducted in 2 phases

1. Standalone with test pattern
2. Connected inside a PC with ISA

Power from programmer module or 5V power source to pin headers. 

# Standalone with test pattern
I used a USB breakout board to power the board with 5V although you can power it up from the programmer module as well.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/809b3769-a392-4224-894c-1f085549809d" width="400">

The board generates a test pattern on all interfaces, HDMI, VGA and composite when it is first powered on. Only when it is commanded from the host PC will the display change to what is required.

I go through all modes and check the outputs using displays connected to all 3.

## MDA mode
Place the switches in this mode then power cycle/on the board

| 1    | 2    | 3    | 4    | Function       |
|------|------|------|------|----------------|
| open | open | open | open | MDA 70Hz green |

### HDMI
Connecting a screen to the HDMI port, you should see something like the following with some characters blinking:
<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/7249e757-3ee7-47f9-8586-14b11758fb45" width="400">

| 1      | 2      | MDA colour |
|--------|--------|------------|
| open   | open   | Green      |
| open   | closed | Yellow     |
| closed | open   | White      |
| closed | closed | Red        |

Now cycle through the 4 colours to verify that they display similar to what is shown below. The characters shown need not match exactly.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/bf29f631-c2dc-481e-ac4a-5a1382fd86d5" width="400">

### VGA

WIP...