## Run
Configure MAME 0.282b for VGA 50 Hz in NextZXOS testcard (hold down V at power on).

Run [L2TimingTest.nex](https://github.com/Threetwosevensixseven/L2TimingTest/raw/main/bin/L2TimingTest.nex) in MAME and hardware.

## Results

Hardware looks like this. Screen is static with no timing variation per frame:

[[/images/hardware1.jpg|hardware1.jpg]]


MAME looks like this.  Screen is static with no timing variation per frame:

[[/images/mame1.png|mame1.png]]


## Notes

Sjasmplus source is [here](https://github.com/Threetwosevensixseven/L2TimingTest/blob/main/src/asm/main.asm).

Code sets up 320x256 layer 2, with solid colours in different 8K MMU banks. Video line offset is set to 32 with `nextreg 100,32`. `im2` is set for line interrupt with no frame interrupt. 

Interrupt handler (screen.asm) immediately does magenta border, then 5838 pairs of `nextreg 18, 9:nextreg 18, 14` running flat out, to create pattern. Then ends with `nextreg 18, 9` (sets blue/green vertical stripes) blue border, then some timing padding to create constant Ts every frame.

CPU is running at 14MHz with `nextreg 7,2`. This is to avoid the extra complication of CPU wait states at 28MHz to meet SRAM timing.

It looks like the `nextreg 100,32`. `im2` is not being respected when firing video line input, as everything is shifted up by 32 lines. However Ped7g [linesIRQ.sna](https://github.com/MrKWatkins/ZXSpectrumNextTests/tree/develop/Tests/Timing/ScanlineReadingAndInterrupt) test does not have swrong vertical offset the same way. 

There are also some horizontal difference in how the pattern displays. This can be investigated further after finding the problem with vertical offset, maybe.





