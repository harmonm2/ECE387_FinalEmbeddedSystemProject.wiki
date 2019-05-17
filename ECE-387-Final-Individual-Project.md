### Click Demo of Project

[![Demo of ECE 387 Final Individual Project](http://img.youtube.com/vi/IE0jexhN3lg/0.jpg)](http://www.youtube.com/watch?v=IE0jexhN3lg)

# The Creation of a Retro Arcade Game on Arduino Utilizing Accelerometer and GPS Modules

## Introduction
<p>
The objective of this project was to create a video game that could improve the gym environment. This led to the proposal of a video game that requires a user to be in the gym to play the game and gain steps. A single step in the game counts as one step in the real world. The project was completed using a modular method of design, where each part was individually tested and then merged into a cohesive whole. The desire to build this device was based on the lack of motivation some people have towards going to the gym. A typical psychological rule is that adding a good habit with another habit bundles the two habit together. A trend in the modern world is higher uses of mobile phones for gaming. By creating a game that must be played at the gym, the habit of going to the gym can be bundled with the joy of playing videogames. This could help reduce health risks associated with lack of activity.
</p>

Development of the project: 
- designed environment, enemies, and player
- the defined environment in Arduino by creating a char array of pixel values either 0 or 1
- drafted code for initializing menu and environment
- drafted code for player movement using buttons
- created a separate module to test the GPS 
-  created a separate module to test the Pedometer
- created a separate module to test the Joystick
- wired all connections, used modules to test the functionality of all parts
- created menu screen
- start button takes you to the game screen
- discovered multiple limitations with the LCD
        -can only define eight specialized characters
        - consequently, the obstacles I designed could not be added in the game
	- the LiquidCrystal library is very basic
		- this led to problems implementing a redraw function into the game
			- the problem appeared when changing from one specialized character frame to the next
			- consequently, the background of the game was removed and then use the setCursor method to move the circle around with Joystick
- Miami Gym GPS coordinates
	- const double gymLatitude = 39.502752;
	- const double gymLongitude = -84.737871;
- discovered limitations with the GPS
	- need to be outside to get a "fix" / long, lat coordinates

## Main

### Game Development
As I began to develop the project, I had a vision of designing a game that is similar to a retro shooter like Space Invaders. However, I wanted the game to have a western theme. Below, is the original game design with a designed background, boss, player, and enemies. This would later be shown to be difficult to implement. 

![Initial Game Sketch](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/GameSketch.jpg)

Below is a game sketch animated I created using [https://www.piskelapp.com/](Piskel) to help illustrate the desired game mechanics. 

![Game Sketch Animated](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/gameIdea.gif)

<p>
The components used for this project can be seen below. Here is the component list for the project: 
</p>

Component List:
- [Super Starter Kit Uno R3 Project $35.00](https://www.amazon.com/ELEGOO-Project-Starter-Tutorial-Arduino/dp/B01D8KOZF4)
- [ADXL335 Triple-Axis Accelerometer $14.95](https://www.adafruit.com/product/163)
- [Adafruit Ultimate GPS Breakout $39.95](https://www.adafruit.com/product/746)
- The Elegoo Uno R3 and LCD are in the kit
- Total: $89.90

### Accelerometer

<p>
The first is an ADXL335 Accelerometer chip that was used for the step count. 
</p>

![ADXL335 Accelerometer Chip](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/IMG_20190516_091250.jpg)

### GPS Module

<p>
Below is the GPS module for the project. This was used to verify a player was within the vicinity of the gym to play the game. Using NMEA sentences outputted by the GPS, the longitude and latitude of the chip could be obtained. 
</p>

![Ultimate GPS Breakout Chip](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/IMG_20190516_091432.jpg)

<p>
Below are the longitude and latitude of the Miami Unversity Gym. This was used as the basis for GPS testing. The user had to be within this gym location to play the game. Testing the functionality of verifying the game location with a single place is okay for prototyping. For a developed game, the information from Google Maps can be rented to determine the longitude and latitude of various gyms.
</p>

![Longitude and Latitude for Miami University Gym](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/gymGPSCoordinates.PNG)

<p>
Below are the two NMEA sentence results from the GPS. The GPS outputs more than two sentences normally. For the purposes of this project, only the GGA and RMC sentences are needed. 
</p>

![NMEA Results from GPS Chip](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/GPS_Test_Results.png)

### LCD Display

Below is the LCD display used. Due to time constraints, I could not acquire a new LCD display with a more developed library. If I had more time and money I would upgrade to a [Raspberry Pi](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) and [higher resolution display](https://www.adafruit.com/product/1652). The 16 x 2 LCD display really limited the creation of a fun game on the device. The current [LiquidCrystal Library](https://www.arduino.cc/en/Reference/LiquidCrystal) is limited. This is because the creatChar() method only allows for 8 special characters to be made. Originally, I have created a total of 32 frames for the environment. This was only the start of limitations. After, reducing the environment to 6 frames, I had to eliminate the background completely. The LiquidCrystal library does not allow for easy single pixel changes. Thus, a new implementation of the library would be needed. However, this was a big challenge and I was not able to complete it. I used the setCursor() method with the Joystick module to redraw frames.

![LCD Display Chip](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/IMG_20190516_091823.jpg)

The image below shows the full setup of the project. 

![Project Setup](https://github.com/harmonm2/ECE387_FinalEmbeddedSystemProject/blob/master/IMG_20190516_104320.jpg)

## Conclusion

In conclusion, I was able to complete the main functionality of the project. However, the 16 x 2 LCD created unseen limitations that hindered the development of the original game idea. The GPS module was used to check where the user's location is to only play within the gym area. A pedometer was added to create a step count currency for playing the game. A joystick module was used to control the dot. The project has room for development once higher quality materials are acquired.