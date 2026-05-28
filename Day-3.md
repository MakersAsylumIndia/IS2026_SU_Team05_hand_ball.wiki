## DAY 3
We built a handball game scoring and target system using an Arduino Mega 2560 as the brain, connected to a 1.3 inch OLED display, a 16x16 WS2812B RGB LED matrix, and 4 push buttons labelled Start, Stop, P1, and P2.

The journey started with getting the OLED to work. The display turned out to be an SH1106 controller rather than the common SSD1306, which is why the Adafruit library wasn't showing anything despite initialising correctly. Switching to the U8g2 library fixed it immediately. Buttons were then wired using INPUT_PULLUP, so no external resistors were needed, with each button connecting from its digital pin to GND.

For the RGB matrix, we used the FastLED library with a single data wire on pin 6. The matrix had a serpentine wiring pattern, which required a custom xy() mapping function to convert x,y coordinates to the correct LED index. The display was initially mirrored, which was fixed by swapping the even and odd row logic in the xy() function. Brightness was kept low at 10 to stay within the Arduino's 5V power limits without needing an external supply.
The game flow works like this — pressing Start resets scores and shows the HANDBALL home screen on the OLED while the matrix clears. When P1 presses their button, the OLED shows Player 1's score screen and the matrix lights up a random 4x4 red square somewhere on the panel — that is the target the player has to hit with the ball. When P2 presses their button, the OLED switches to Player 2's score, and the matrix shows a blue 4x4 target at a new random position. Every button press generates a new random target position guaranteed to be different from the previous one. Pressing Stop ends the game, showing GAME OVER on the OLED and flashing the entire matrix red.
___

For the Velostat v1, we used a single sheet of Velostat and dual-layered desolder wire connected to ground, analogue pins and 10k ohm resistors, and used a simple code to collect the data. We then scaled it up to dual-layered copper sheets and found the optimal range of values that count as a hit, and which don't. We then worked out the optimal area of velostat and sizing of copper sheets for the final version
<img width="899" height="1599" alt="circuit_diagram_oled_rgb" src="https://github.com/user-attachments/assets/d5777eb7-32c9-4a20-b771-cb5fed5b04ef" />
<img width="960" height="1280" alt="oled_test_code" src="https://github.com/user-attachments/assets/1682df9b-6a1d-4c53-a2a9-10b4824f86f1" />
<img width="2129" height="1650" alt="velostat_size_design" src="https://github.com/user-attachments/assets/82a7d5c2-a7d4-4a1d-84d2-6f6f0acc52d6" />
on.

