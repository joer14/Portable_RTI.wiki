Creating the first PCB as a smaller version was a good exercise as it identified many design flaws that thankfully didn't make into the first real prototype. 

In addition to the list below, the next version should have the following features:
* Support for up to 16 High Power LEDs 
* A circular PCB

**Here are some improvements I'd like to make in the next version:**

1. Fix Mounting Drill Hole Size and Placement
    * One quicker option for this would be to ignore the existing mounting holes and make up our own mechanism for mounting the board(s).
2. Add revision number and other info to board (Silk Screen or on etch)
3. Determine all components needed for version 2, and then possible create 2 PCBs instead of 1 as is used in the traditional product.  
4. Create more accurate footprint for the LED 
    * Investigate attaching LED using adhesive instead of screws
    * Do math on thermal properties of LEDs
5. If we use the same regulator, fix the footprint so that it can dissipate heat more efficiently. 
6. Investigate Power Source Options
    * Using the Linear LDO Regulator with the shutdown mode, can we provide sufficient power and dissipate heat correctly?
    * If we need a switching buck regulator, reverse engineer the existing design or source a design for it.  
7. Add Current Limiting Protection to the LEDs
    * Current Mirror maybe using mosfets. Explore other options.
    * Op Amp Solution?
8. Possible add micro directly to the board
    * Maybe choose a smaller microcontroller that still has integrated usb support
    * Use shift registers to drive LEDs.
    * Could use [Arduino Pro Mini](https://www.sparkfun.com/products/11113) and an [external breakout.](https://www.sparkfun.com/products/11736)
9. Improve buttons/mode feedback
10. Determine appropriate decoupling cap(s)
11. Determine the best screw terminals (or other methods) for internal connections. 