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

I go through all modes and check the outputs using displays connected to all 3. Using a different bitstream (using switches 3 and 4) will require a power cycle to the board or board reset using `iceprog -t`. Changing the display configuration (using switches 1 and 2) can be done on-the-fly.

## MDA mode
Place the switches in this mode then power cycle/on the board

| 1    | 2    | 3    | 4    | Function       |
|------|------|------|------|----------------|
| open | open | open | open | MDA 70Hz green |

MDA mode only outputs to HDMI and VGA, composite is not available.

### HDMI
Connecting a screen to the HDMI port, you should see something like the following with some characters blinking:

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/7249e757-3ee7-47f9-8586-14b11758fb45" width="400">

| 1      | 2      | MDA colour |
|--------|--------|------------|
| open   | open   | Green      |
| open   | closed | Yellow     |
| closed | open   | White      |
| closed | closed | Red        |

Now cycle through the 4 colours on-the-fly to verify that they display similar to what is shown below. The characters shown need not match exactly.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/bf29f631-c2dc-481e-ac4a-5a1382fd86d5" width="400">

### VGA
Connect to a VGA monitor and you should see the following.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/31a16bc2-b12e-4720-9896-0a4400139eb3" width="400">

Only orange colour is available and switches 1 and 2 have no effect.

## CGA modes
The test procedures for the 3 CGA modes are very similar hence I shall combine them all section and only mention the differences.
Place the switches in your desired mode then power cycle or reset the board. 

| 1    | 2    | 3      | 4      | Function                                 |
|------|------|--------|--------|------------------------------------------|
| open | open | open   | closed | CGA 70Hz, VGA mode, normal font          |
| open | open | closed | open   | CGA 60Hz, VGA mode, normal font          |
| open | open | closed | closed | CGA 60Hz overscan, VGA mode, normal font |

HDMI is always active on all modes.  VGA and Composite is determined by the status of Switch 

### HDMI

Connecting a screen to the HDMI port, you should see something like the following with some characters blinking:

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/13c89a63-322a-43e4-946c-4ba998559829" width="400">

On some monitors, you can show the specifications of the displayed signal. 

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/dec09042-499a-4936-a313-9ba346f6b350" width="800">

Above shows what to expect in the 3 CGA modes under normal font. For overscan, black bars should appear on the right and bottom. I'm using by Dell P1917S as it can display what is the specification of the received signal.

To test thin font, change switch 2 to closed.




### VGA

| 1    | 2    | 3    | 4      | Function                         |
|------|------|------|--------|----------------------------------|
| open | open | open | closed | CGA 70Hz, VGA mode, normal font  |


### Composite


WIP...