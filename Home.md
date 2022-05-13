# Bike Companion
This is a log of some of the workings of the project, and how I made it.<br />
The idea behind this project is to turn a bike computer into an interactive pet, which will accompany you on bike rides. <br />

The final product is a box that attaches to the handlebars of your bike with a screen displaying the virtual pet. The following image is an example of what the pet looks like. On the top is current speed + other statistic (can switch between max speed, avg speed, total miles). On the right and bottom left are the food and water. and in the middle left is the pet himself who walks/runs on the wheel at different speeds according to how fast the bike is going.

[[https://github.com/marti693/Bike_Companion/blob/main/example_images/example_image_1.png]]

The following is one of the animations used in the project (without overlays)

![](https://github.com/marti693/Bike_Companion/blob/main/example_images/run_mid.gif)

## Components of the Project
The full design consists of a Raspberry Pi zero, which runs a python script on startup, an Adafruit Powerboost 500, a 4800mah LIPO battery, HiLetgo ILI9341 2.8" SPI TFT LCD Display, and a hall effect sensor. The LIPO battery and Powerboost 500 power the raspberry pi, which is connected to the TFT display. The hall effect sensor is attached on the fork of the front wheel on your bike, and it reads the magnetic field of a magnet attached to the spokes of the front wheel. A 3d printed part was used to house all of the components, and to mount on the bike. Watch this video to see what the final product looked like on the bike: https://drive.google.com/file/d/1VmsGMd6pqK_ocevbRaUjgUpMdF6Lu_CX/view?usp=sharing

All of these components were connected through the Rasperry Pi's GPIO. Check the README for a full table of all of the connections used. To get all of these connections out of the Pi, and make it fit inside the box was a challenge. I think I learned is that longer wires are better than shorter wires when making the connections to other components. Short wires cause construction to be way more difficult, and unless meticulously planned out, short wires will make the construction and layout almost impossible.

## Makeup of the Python Script
The python script handles all image showing and logic used for this project. There is a "game loop", where depending on a speed value, different animations are selected to play. The pygame library is used to display images, and for each animation, the images are displayed one by one by using the blit() function. The other information on the screen, such as speed, distance, and amount of food/water is drawn over top the frame of the animation each time using the blit() function. The game loop also handles the values necessary for the hamster to eat and drink, and controls all of the logic around that. A second component of the script checks values from the GPIO port connected to the hall effect sensor. The time elapsed between each recorded pulse, and the circumference of my wheel is used to calculate speed. This speed variable is global, and is used by the game loop to dictate the animations.

The script uses a threading library to utilize efficient context switching between reading values from the hall effect sensor, and handling the image processing. CPU time is really precious with this project, so a rising edge detector from the GPIO library was used to keep the data collection as low impact as possible. The wait_for_edge() function has incredibly low cpu impact, which is super important for this method of calculating speed.

The program is set to run at 15 frames per second, which the raspberry pi zero does not achieve. This library: https://github.com/juj/fbcp-ili9341 is used to display new images through the tft display as quickly as possible, but it is still not quite quick enough. The program was written in a way to still run just fine even when the processor is very busy, so it only effects the visuals of the project slightly.

This github library was used as a template for the touch screen implementation: https://github.com/BehindTheSciences/ili9341_SPI_TouchScreen_LCD_Raspberry-Pi. The touch screen was able to be used to change which statistic you were displaying in the top right, as well as fill the food and the water. If implementing this project yourself, you need to have an include file from that project, and the include file might need to be edited to resolve syntax errors.

## Construction of a Case

A case was created to house all of the components and mount it to your bike. The case contains: A hole for a switch, a hole for the hall effect sensor wires, a hole for the power chip to plug in, holes for zip ties to hold the case to the handlebars, and a clip-in top to hold the screen in place. The case was designed to go on a forward facing part in the neck of the handlebar, which some bikes do not have. The following photos show a top view, and bottom view of the case.

[[https://github.com/marti693/Bike_Companion/blob/main/example_images/case_top_view.png]]
[[https://github.com/marti693/Bike_Companion/blob/main/example_images/case_bottom_view.png]]

## Considerations and Possible Improvements
One consideration that had to be made was power efficiency vs reliability. For this project, I built it with only one switch. If I used the switch to disable the power chip, the pi would have a cold startup and cold shutdown every time, which actually caused some corruption to the SD card. To avoid corrupting the SD card, I used the switch to do a power on/shut down routine on the pi, which is a much more defensive way to handle power, even if it is slightly less power efficient. This means nothing ever disabled the power chip. In the end the power chip failed, so a revised system would use a button for safe shutdown, and a power switch to disable the power chip for optimal reliability and power consumption. 

Another problem with the design is with the hall effect sensor and calculating speed. At low speeds, it works fine, but at higher speeds (around 25mph), there seems to be a bouncing effect, as well as fluctuations in the speed detected. An easy fix for this is to check each reading and discard extraneous readings, as well as average the last 5-10 readings for the final speed shown. I believe commercial bike computers do this same process, and it would not be difficult to implement in code.
