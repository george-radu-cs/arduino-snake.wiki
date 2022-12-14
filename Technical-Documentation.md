<!-- Technical Documentation -->

# What is this about?

This wiki contains information about the project setup, hardware chosen, software decisions, and other design choices that I made according with the challenges I've come across while working on this project.

# 🧰 Hardware

## 🛠️ Components used

⚙️ Arduino Uno - 1\
⚙️ Small breadboard - 1\
⚙️ Matrix driver MAX7219 - 1\
⚙️ 8x8 Led Matrix 1088AS - 1\
⚙️ 16x2 LCD - 1\
⚙️ Joystick - 1\
⚙️ Buzzer - 1\
⚙️ Potentiometer - 1\
⚙️ 100Ω resistor - 1\
⚙️ 100kΩ resistor - 1\
⚙️ 1kΩ resistor - 1\
⚙️ 10μF electrolytic capacitor - 2\
⚙️ 104pF ceramic capacitor - 1\
⚙️ Wires - lots of them :)

## Interesting electrical connections

To play game sounds I use a buzzer. I placed a potentiometer between the arduino output and the buzzer to obtain variable sound volume. I also placed a 100Ω resistor because I thought it was too loud to minimize it's output volume.

For controlling the LCD contrast digitally I used the `pin 10` on the arduino which is a PWM one. Initially the display was filtering. To solve this issue I've added a Low-pass filter (using a 10μF electrolytic capacitor and 1kΩ resistor).

The Led matrix (i.e. the central component of the project) is operated using the Matrix driver.

# 🧑‍💻 Software

The code is split into multiple header files ('.h'). I wanted to split the code in header and source files but I encountered some compile & deploy issues and I didn't have the time to fix them.

For each individual hardware component I've created a singleton class that exposes their necessary functionalities (LCD, Led Matrix, Joystick, Buzzer).

I've also added a Config file `config.h` where I've placed all the constants used in the project (pins configuration, components constants, game constants, menu constants). This way I can easily change the game settings without having to go through the entire code.

For functions that weren't exactly related to a specific hardware or logic component I've created a `utils.h` file.

## EEPROM Initialization

When starting the program, we load the settings and highscores from the EEPROM. For the first deploy of the code, to prevent garbage info (whatever bits values saved at that addresses on the EEPROM) I've created a function called `initDefaultDataInStorage` in the `utils.h` that will save to storage default settings and highscores. We call this function in the main `setup()` function, deploy the code, remove the calling of the function and then redeploy the code, and we're good to go.

## Main snake file

The code here acts as the main master and based on the state loads either the game class logic or the menu class logic.

## Game class

The `Game class` contains all the logic to play the snake game. It's defined as a singleton class and exposes only the `play` method which is expected to be called in a loop. The game class acts as a sub-master class when playing the game, having access to instances of all the other classes to update the game state based on time or user input and display info to the user.

## Menu class

The `Menu class` contains all the logic to game's menu. It's defined as a singleton class and exposes functions to show the start intro message, a method to reset to the initial state of the menu and one to load the menu, which is expected to be called in a loop. The menu class act as a sub-master class when not playing the game, having access to instances of all the other classes to update the menu content and settings.

## Highscores class

The `Highscores class` is defined as a singleton class that exposes methods to allow getting the scores board, updating values, obtain new place for a score, resetting the highscores, reading and writing to storage (in our case the EEPROM).

## Settings class

The `Settings class` is defined as a singleton class that exposes methods to allow getting and updating the settings data values. It also exposes methods to read and write the settings data to storage (in our case the EEPROM).

## Joystick class

The `Joystick class` is defined as a singleton class that exposes methods to obtain information about the joystick hardware component. It provides methods for reading the state of the joystick on the x and y axis, as well as detecting single movement on these axis. It also provides a method for getting single switch presses.

## LCD class

The `LCD class` is defined as a singleton class that hides the instance of the LiquidCrystal library and exposes some methods to allow change of brightness and contrast as well as cursor position and printing text. It allows static and scrolling prints methods for multiple types of messages (from custom chars, char, char* and strings saved in flash using __FlashStringHelper).

## Matrix class

The `Matrix class` is defined as a singleton class that hides the instance of the LedControl library and exposes methods to allow change of brightness on the 8x8 matrix. It exposes functionalities to control each individual led or display custom configuration on the matrix.

## SoundDevice class

The `SoundDevice class` is defined as a singleton class that exposes functionalities to play a sound on the buzzer, given the note frequency and duration and the ability to remove the sound. The other main functionality that it exposes is the method for playing a song in a loop.

The song details are defined in a separate file `song.h`. The main idea here was taken from the [Arduino Songs project](https://github.com/robsoncouto/arduino-songs/blob/master/nokia/nokia.ino)

If you want to see more details on the methods created and used you can check the source code, I've created documentation for almost each function :)

## ⚔️ Challenges encountered

The main challenge was to fit all the code in the restrictive hardware. The Arduino UNO has 2KB Ram, 1KB EEPROM & 32KB Flash Memory. The fact that I needed to use multiple strings for the messages was quite difficult to achieve since I was using the rest of the memory for the game logic. I achieved to use lots of message strings when I learned how to save them in the Flash and print them on the LCD. This also permitted me to do more logic splitting in their respective functions (although not really the at the maximum level of logic splitting I wanted, but right know the code looks quite good).

Another difficulty was setting up the LCD contrast digitally. Since the PWM send pulses of electric values, the contrast on the LCD looked really bad, it was flickering and didn't make any sense. After some research and multiples tries I've added a Low-pass filter between the arduino `PWM pin 10` and the lcd contrast (no idea why this isn't more popular when searching).
