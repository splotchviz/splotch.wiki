### 1. Setup and build process
Before building please ensure you have the OpenGL development libraries and the X11 development libraries installed, plus necessary compilers. Particular packages will vary depending on OS, on Ubuntu you can use xorg-dev and libgl1-mesa-dev, plus build- essential. For Mac install Xcode development tools.
The previewer can be activated by uncommenting the appropriate option at the top of the makefile ( Makefile_pv ) , the rendering method can then be chosen further down. In the current build the previewer is already enabled, with the highest quality renderer chosen.
There are various different renderers to choose from, depending on your hardware capabilities, further instructions as to renderer choice and capabilities are in the makefile as well as described in the renderer section of this document.
To run Splotch with the previewer, run Splotch as usual but add the switch -pv to the command line. 
Example: “_./Splotch5-mac myparameters.par -pv_”

### 2. Command System
The command console for the application can be activated/deactivated using the hash key (#). An angle bracket prompt will appear near the bottom of the screen.
To move around the scene use the WASDQE key's to move forward, left, back, right, up and down respectively. To rotate (or orbit) around the centre point of the data using the IJKL keys, the centre point in this case is the centre of a computational box composed of the maximum and minimum particle locations on each axis. Holding right click and dragging the mouse will rotate the camera, allowing a 360 degree field of rotation.
A number of commands can be input using the command line interface, bring up the console and enter the command using the keyboard. Once a command has been entered, it can be executed using the enter or return keys, if the command is valid a confirmation will appear in the prompt. Command input is not case-sensitive. A list of commands and their resulting actions is provided on the next page.

### 3. Parameters
Some parameters can be provided in the splotch parameter file that apply only to the previewer. This parameters are listed below with information on usage and default values.