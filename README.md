# Scanning-Photonic-Imager (SPI)

<p align="center">
    <img
        src="Images/SPI_Banner_Image.png"
        alt="Scanning Photonic Imager - Project Banner"
        title="Scanning Photonic Imager - Project Banner"
        width="600"
    >
</p>

(An Experimental Arduino-based Project i am currently in the process of Making...)

**STATUS: In-Progress**

## Initial Overview
**SPI (Scanning Photonic Imager)** is an experimental Arduino-based imaging Project that constructs images by scanning a scene with a mechanically moving light sensor.
The (Initial) goal is to explore how an image can be constructed using a Single Set of Light sensors.


## The Planned SPI Circuit and 3D Model

**Planned 3D Model for SPI**
![SPI 3D CAD Model (How SPI is supposed to look)](Images/SPI-InitialDesign.png)
![SPI Assembly Drawings](Images/SPI-InitialDesignDrawings.png)

### The Designed 3D Model Document on Onshape is available [here](https://cad.onshape.com/documents/50b3dd44246b0e932340e750/w/681e244e609d39fa4499b8a3/e/9a3e131606b6e690ea84dbf4?renderMode=0&uiState=6b1c659b32b4e31b17e7244a)


**Planned SPI Circuit Diagram**
[![Planned SPI Circuit (With LDR's and Servos)](CircuitDiagrams/SPI%20Planned%20Circuit%20Diagram.png)](https://cdn.hackclub.com/01a24eff-1045-7f1d-8395-f971169bc9dd/SPI%20Planned%20Circuit%20Diagram.svg)

**(Note: There is some issue with GitHub rendering the .svg file for the Circuit Diagram, So I have attached a .png for the Diagram instead. If you want to view the .svg file under the `CircuitDiagrams` Folder, You can download the raw file and view it that way)**



## Backstory
Around a year ago, I was opening up my Android phone to fix some issue with it, When i happened to remove one of its cameras and was kinda amazed at how small the thing that gives "Eyesight" to my phone was.

I already had a crude idea about how Modern Screens show stuff using Millions of Sets of RGB LEDs, So i tried to follow the same logic backwards and figured that it should also be possible to use Millions of Sets of RGB Light Sensors to construct images (A Crude Camera, so to speak). And surprise surprise, that's (mostly) how modern cameras work too!

So, I jotted down the idea in my "Ideas list" and basically forgot about it for a while, When just some weeks later, I found myself scrolling that same list and saw the idea for this project again.

Now, Me being an amateur hobbyist, I cannot work with Millions or even Thousands of Light Sensors in arrays (Money and skill issue, I know) + I didn't wanna use an actual Camera sensor, as that would defeat the entire point of testing this idea...

Then i thought of using just a Single Set/Array of Light sensors and physically move it in a way to scan the required Field of View (FOV) of the scene, Cause a Single Set of Light sensors would be incredibly cheap to work with.
The only downside was that constructing an image this way would take much more time than a Normal Sensor would, But as a proof of concept, Time taken per image is no constraint at all! (It could take years to make one and i wouldn't care less! Ok, not that long...)
So Servos also became a part of the project this way (Forcing me to study a bit of Inverse Kinematics :/)

I eventually committed to making the project a reality (And had to make way too many visits to the hardware store to buy the components for it)

**And hence SPI was born!**

Fun fact: I came up with the name Scanning Photonic Imager by basically combining the use case of this project with the name of the Scanning Electron Microscope :D


(I apologize for the long yap of a Backstory i just unleashed here btw)

----
## How SPI Works
- The main Light sensing is done by an Array of LDR's. There will be (Current Plan) 7 LDRs. 2 Red, 2 Green, 2 Blue and 1 Luminance (Colour Neutral LDRs to judge overall Exposure)

- The Computer and Nano will be talking continuously. The computer will send a defined set of Co-ordinates/Servo Angles calculated by user defined Parameters like Image Resolution (For ex. 16x16/32x32).
The computer further will send Servo Motor angles (According to the Resolution and some other Pre-Defined Parameters) to the Nano
The Nano will then move the Servos according to the Specific angles

- Once the Servos have reached the defined Position, The Nano will take 200 Voltage ADC Readings from each LDR and then Average them out into 1 Reading per LDR.
The Nano will send all the 7 Readings of the LDRs to the Computer (From the Averaged 7 LDRs).

- The Computer then will write the received data into a CSV file
The Computer will then command the Nano to move the Servos to the Next position to "Paint" the next Pixel in the image

- This process will loop until all the Pixels of the defined image are Painted

- After the "Painting" process is complete, The Nano will send the 'Image Complete' signal to the Computer.
The Computer will then use Python and Pillow (A Python Library) to "Paint" an image pixel-by-pixel using the data in the CSV file and then will output a .jpg/.png file.


And we will (Hopefully) have an Image of the Scene using just LDRs as the Light Sensors!! :D


## Repo Index
- **You can get more info on the project from the `Docs` folder**
- **All the code files used in this Project are available in the `Code (Firmware)` folder**
- **Experiment Notes, Experiment Results, Circut Diagrams, etc from the completed "Tests" are available in the `Experiments` folder**
- **New .Step files and 3D Designs for SPI have been added to the `3D Designs (CAD)` folder**
- **The Circuit Diagrams for the Project can be found in the `CircuitDiagrams` Folder**
- **The Images for the Project (And the banner) can be found in the `Images` Folder**


## Currently Working on
**4. Calibrating the Light sensors for the Colour Filters**

## Current Roadmap
1. [x] Get the Necessary Components
2. [x] Perform a PreLiminary Light Sensor Sensitivity Test
3. [x] Test Filtering response of the Colour Filters
4. [ ] Calibrate the Light sensors for RGB Colour Detection
5. [ ] Write the Python program to construct an image
6. [ ] Capture the first Pixel
7. [ ] Implement X-Axis movement
8. [ ] Scan a 1-D Array of Pixels
9. [ ] Implement Y-Axis movement
10. [ ] Scan a 2-D Array of Pixels
11. [ ] Produce the First Grayscale Image
12. [ ] Produce the First Coloured Image
13. [ ] Implement Depth Scanning
14. [ ] Implement UV and IR Scanning

More to come soon...


## Bill of Materials (BOM) for the Project as of now


| Part | Type | Qty. | Unit price (INR) | Line total (INR) | Vendor | Funding | Notes |
|---|---|---:|---:|---:|---|---|---|
| [MG90 Servo Motor](https://robocraze.com/products/mg90s-servo-motor?_pos=1&_sid=32c8a2bdf&_ss=r) | Part | 3 | 159 | 477 | Robocraze | Grant | Y-Axis and X-Rotation Movement |
| [Arduino Nano R3](https://robocraze.com/products/nano-development-board-compatible-with-arduino?_pos=14&_sid=9fd428341&_ss=r) | Part | 1 | 229 | 229 | Robocraze | Already own | Main Microcontroller |
| [SMPS 12v 10A Powersupply](https://robocraze.com/products/12v-10a-smps-power-supply?_pos=5&_sid=53cb19bf8&_ss=r) | Part | 1 | 685 | 685 | Robocraze | Grant | Primary Powersupply |
| [Colour Filter Set](https://www.amazon.in/SHOPEE-Filter-Accessory-Yellow-Orange/dp/B078NGTJZ4) | Part | 1 | 899 | 899 | Amazon | Grant | Better Colour Filters for the Project than Gelatin Sheets |
| [MG90 Servo Motor](https://robocraze.com/products/mg90s-servo-motor?_pos=1&_sid=32c8a2bdf&_ss=r) | Part | 1 | 159 | 159 | Robocraze | Already own | Y-Axis and X-Rotation Movement |
| [12A DC-DC Buck Converter](https://robocraze.com/products/12a-300w-dc-dc-buck-converter-step-down-power-module-7-32v-to-0-8-28v?_pos=1&_sid=d64e1d3f3&_ss=r) | Part | 1 | 259 | 259 | Robocraze | Grant | SMPS to Other Circutry Power Delivery |
| [Linear Guide Rods](https://robocraze.com/products/6mm-smooth-rod-300mm-stainless-steel-linear-shaft?_pos=1&_sid=bdcfc6bc9&_ss=r) | Part | 2 | 149 | 298 | Robocraze | Grant | Guide Rods for the Linear Servo |
| [Light Dependent Resistors](https://robocraze.com/products/light-sensitive-photoresistor-ldr-small?_pos=2&_sid=465a049b7&_ss=r) | Part | 10 | 36 | 360 | Robocraze | Already own | Current Main Light Sensors that the Design is Built Around |
| [3D Printed Parts for the Project](https://robu.in/product/3d-printing-service1/) | 3D printed | 1 | 448 | 448 | Robu.in | Grant | The Main Structural Parts of the Project |
| Jumper Wires | Part | — | — | — | Local Store | Already own | The Wires for the Project |
| [Breadboard](https://robocraze.com/products/half-breadboard?_pos=1&_sid=089c80162&_ss=r) | Part | 1 | 39 | 39 | Robocraze | Already own | The "PCB" Equivalent for my Project |
| [LM2596 DC-DC Buck Converter](https://robocraze.com/products/lm2596-dc-dc-step-down-buck-module-with-display?_pos=2&_psq=DC-DC+Buck&_psid=40f60f8ba&_ss=e) | Part | 1 | 126 | 126 | Robocraze | Already own | The Buck Converter i own, That isn't sufficient for the Project anymore |
| Gelatin Sheets | Part | 4 | 10 | 40 | Local Store | Already own | My old (Inefficient) Colour Filters |

**Total BOM cost:** ₹4019  
**Grant-funded total:** ₹3066



## License
This project is licensed under the MIT License. 
Suggestions, Ideas, and Feedback are always Welcome! :)


**_Thanks a ton for your time! :D_**