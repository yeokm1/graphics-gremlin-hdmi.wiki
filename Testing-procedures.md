This page runs through the tests I conduct on a newly assembled and flash board to verify all functions are working. Testing is manually done as this is a likely low-quantity device with no need for elaborate automated testing.

Testing is conducted in 2 phases

1. Standalone with test pattern
2. Connected inside a PC to an ISA motherboard

Power is supplied from programmer module or 5V power source to pin headers. 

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
The test procedures for the 3 CGA modes are very similar hence I shall combine them all in this section and only mention the differences.
Place the switches in your desired mode then power cycle or reset the board. 

| 1    | 2    | 3      | 4      | Function                                 |
|------|------|--------|--------|------------------------------------------|
| open | open | open   | closed | CGA 70Hz, VGA mode, normal font          |
| open | open | closed | open   | CGA 60Hz, VGA mode, normal font          |
| open | open | closed | closed | CGA 60Hz overscan, VGA mode, normal font |

HDMI is always active on all modes.  VGA and Composite is determined by the status of Switch 1.

### HDMI

Connecting a screen to the HDMI port, you should see something like the following with some characters blinking:

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/13c89a63-322a-43e4-946c-4ba998559829" width="400">

On some monitors, you can show the specifications of the displayed signal. 

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/dec09042-499a-4936-a313-9ba346f6b350" width="800">

Above shows what to expect in the 3 CGA modes under normal font. I'm using by Dell P1917S as it can display what is the specification of the received signal.

1. CGA 70Hz: 640 x 400 x 71Hz
2. CGA 60Hz: 640 x 400 x 60Hz
3. CGA 60Hz overscan: 704 x 416 x 60Hz with black bars on the right and bottom. 

To test thin font, change switch 2 to closed with no changes to resolution and refresh rate.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/4518ed64-6c57-46e1-b65c-f5b43fa76a23" width="800">

The fonts now appear thinner.

### VGA

Maintaining the same switch settings as above, connect the VGA cable to a monitor. All the VGA output should look similar. Your monitor may align the display area to either the centre or top left.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/9b47f3a0-4dc0-48b0-80d3-fe63ec28e12a" width="400">

Thick font.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/0741732b-cc12-413c-a7f6-85dd9aa4980a" width="400">

Turn Switch 2 closed to enable thin font.

### Composite

Connect a Composite cable from the board to a monitor. The CGA 60Hz modes should show the same result as overscan only works for HDMI. CGA 70Hz mode will not display anything.

| 1      | 2    | 3      | 4      | Function                                       |
|--------|------|--------|--------|------------------------------------------------|
| closed | open | open   | closed | CGA 70Hz, invalid composite mode, normal font  |
| closed | open | closed | open   | CGA 60Hz, composite mode, normal font          |
| closed | open | closed | closed | CGA 60Hz overscan, composite mode, normal font |

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/e2950d91-3bf7-44e5-8481-a10012fb0e5a" width="400">

Thick font

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/53283c37-e9d8-4070-b5a2-32e8513559af" width="400">

Turn Switch 2 closed to enable thin font. Thin font is indistinguishable from thick font in composite.

# Connected inside a PC to an ISA motherboard

For a truly complete test, the board should be placed into a vintage PC with an ISA slot. The existing graphics card need to be removed to avoid confusing the BIOS.

Then repeat the above tests again.

## MDA mode

Your system BIOS may need to be adjusted to display in Monochrome mode.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/771d48d2-7ba1-474b-9c83-f1271b086601" width="800">

In this photo, the card is placed onto a 486 motherboard. The 4 different colours are cycled through in HDMI.

VGA will be displayed as amber.

## CGA mode

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/ce08559a-7d22-4f41-92d3-7e8803d87d52" width="800">

Here the card is in my IBM 5155. The software [CGA Compatibility Tester](https://github.com/MobyGamer/CGACompatibilityTester) can be used to verify the card function such as colour palette. Do not expect all tests to pass as the implementation is not entirely perfect.