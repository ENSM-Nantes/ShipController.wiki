# Generic console
## Prepare the box

You can cut a box using a laser cutting machine. You can find the files in "laser cuting" folder.

Also, you can take a regular box and cut all the holes.

## Connect the electronics

Connect all the buttons and potentiometers following the schema provided in "electronics" folder. You need to use Fritzing software to open it. Or you can follow this image:

![Connections](https://github.com/ENSM-Nantes/ShipController/blob/main/wiki-images/electronics/connections.png)

## Transfer the code to your Arduino

1. Install Arduino IDE if needed (you can found it [here](https://www.arduino.cc/en/software/)
2. Open the code in ship-controller-v0 folder
3. Select your Arduino card
4. Click on Upload button

# Adaptations

You can chose the number of buttons you want in your console and the potentiometers.
For this, you need to modify the number of buttons in the code and activating the potentiometers changing false to true.

`// Creating the Joystick
Joystick_ Joystick(
  JOYSTICK_DEFAULT_REPORT_ID,
  JOYSTICK_TYPE_JOYSTICK, // Type of joystick
  4, // number of boutons
  0, // hat switches
  true, // X
  true, // Y
  false, // Z
  false, // Rx
  false, // Ry
  false, // Rz
  true, // rudder
  false, // throttle
  false, // accelerator
  false, // brake
  false  // steering
);`

Afterwards, you need to attach a digital input of the drone to a button or an analogic input to a potentiometer. For this, you need to declare the input in the begining of the code:
`
int new_potentiometer = A3;
int new_button = D4;
`

Then, to map this input to the defined joystick:

`  Joystick.setRudder(analogRead(new_potentiometer)); // For a potentiometer
  Joystick.setButton(0, digitalRead(new_button)); // For a button
`
