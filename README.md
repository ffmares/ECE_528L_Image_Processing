# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab

### Overview

The Image Processing lab introduces important concepts of the Serial Peripheral Interface (SPI) communication protocol and image processing on a microcontroller, using the MSP432 LaunchPad and a 1.8” TFT LCD (ST7735R) that uses SPI. 

In this lab, we also learn how a color image is stored in the flash memory of the LaunchPad as an array of 16-bit pixels, where it's then displayed onto the TFT LCD screen. 

In this lab, we were also exposed to the Sobel edge detection algorithm, using the buttons located on the MSP432 to alternate between an original image to the same image with the Sobel filter applied.

By the completion of this lab, we were able to:
* Utilize the fundamental components of SPI, with it's applications on the MSP432 and LCD.
* Configure the EUSCI's SPI Communication capabilities.
* Represent color images on the SPI using the 16-bit RGB565, and then storing those results in flash memory.
* Incorporate the Sobel edge detection algorithm to an image on the microcontroller. 

### Components Used
| Description | Quantity | Manufacturer |
| ----------- | -------- | ------------ |
| MSP432 Launch Pad | 1 | Texas Instruments |
| USB-A to Micro-USB Cable | 1 | N/A |
| TI-RSLK MAX Chassis  | 1 | Pololu |
| 1.8" Color TFT LCD Display (ST7735R)| 1 | Adafruit |
| Jumper Wires | 8 | N/A |
| Breadboard | 1 | N/A |
The Image Processing lab interfaces with the following:

### Analysis and Results 

This is the output of Task 6.1:

When the S1 button on the MSP432 LaunchPad is pressed, it switches between the Pikachu and the cat, and the on-board LED is OFF. Once S2 is pressed, it displays the edge-detected version of the image that is currently being shown, and the on-board LED is ON. Both the pikachu and the cat have the same format and size (128 x 142), where the main function was modified so that S1 can cycle between both of the photos, and S2 can create a Sobel image out of both the pikachu and the cat. 

Because the SRAM on the LaunchPad is not large enough to store an edge-detected copy of both the cat and pikachu, *cat_edges* array was renamed to *edge_image*, where the *Edge_Detection_Sobel* function works on the selected image once S2 is pressed. 

Procedure for Task 6.1:
- The cat image is shown after the LCD tests → Pressing S2 shows the edges of the cat image → Pressing S1 shows the Pikachu image → Pressing S2 show

Results of Task 6.1:
| | |
|:-------------------------:|:-------------------------:|
|<img width="1604" alt="screen shot" src="img/original_cat.jpeg"> S1: Original Cat |<img width="235" alt="screen shot" src="img/original_pikachu.jpeg"> S1: Original Pikachu|   
| <img width="1604" alt="screen shot" src="img/sobel_cat.jpeg"> S2: Sobel Cat|<img width="1350" alt="screen shot" src="img/sobel_pikachu.jpeg"> S2: Sobel Pikachu|

This is the output of Task 6.2:
When the S1 button of the LaunchPad is pressed, it displays the next original image, and the LED stays OFF. When S2 is pressed, it then displays the sobel version of the current image, and the LED is ON. After a second button press of the S2 button, it will display my name, "Feranmi Falodun," as well as my favorite color, which is Navy Blue, and the LED stays OFF. 

Results of Task 6.2:

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
|<img width="1604" alt="screen shot" src="img/original_cat.jpeg"> S1: Original Cat|<img width="160" alt="screen shot" src="img/original_pikachu.jpeg"> S1: Original Pikachu| <img width="1350" alt="screen shot" src="img/name_favcolor.jpeg">  Name and Color|  
| <img width="1604" alt="screen shot" src="img/sobel_cat.jpeg"> S2: Sobel Cat|<img width="1350" alt="screen shot" src="img/sobel_pikachu.jpeg"> S2: Sobel Pikachu|




### Known Issues and Limitations
As far as the lab is concerned, it was a trivial process of programming the MSP432 LaunchPad to include the SPI Interface, and implementing the Tasks.

An issue was attempting to store an edge detected copy of both the cat and pikachu images. The MSP432 doesn't have enough SRAM to store both of them, as it only has up to 64KB. This issue was quickly resolves once the *Edge_Detection_Sobel* function was to create a sobel image when S2 is pressed instead of calling it once before the while loop.

### Author Contribution
                   
| Lab Report Contributions| Group Member | Implementation Contributions | Group Member |
| ---- | ------------ | ------- | ------- |
|Overview | Feranmi | Source Code | Brandon & Feranmi |
| Components Used | Feranmi | Robot Demonstration | Brandon & Feranmi |
| Analysis and Results | Brandon | Oscilliscope Testing | Brandon |
| Known Issues and Limitations | Brandon | bug fixes to code |
| Author Contribution | Brandon & Feranmi |
| References | Feranmi |

### References
[1] Texas Instruments, MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit (MSP-EXP432P401R) User’s Guide, SLAU597F, rev. F, Mar. 2018. Accessed: Oct. 9, 2026. [Online]. Available: LaunchPad user’s guide.

[2] Texas Instruments, Texas Instruments Robotics System Learning Kit User Guide, SEKP166, 2019. Accessed: Oct. 9, 2026. [Online]. Available: TI-RSLK MAX user guide.

[3] Adafruit, Color TFT LCD display with MicroSD Card Breakout - ST7735R, Dec. 2022. Accessed: Dec. 17, 2026. [Online]. Available: 1.8 " Color TFT LCD - ST7735R.

[4] Texas Instruments, Code Composer Studio User’s Guide, ver. 20.2.0. Accessed: Oct. 9, 2026. [Online]. Available: Code Composer Studio documentation.

[5] Microsoft, “Documentation for Visual Studio Code.” Accessed: Oct. 9, 2026. [Online]. Available: Visual Studio Code documentation.

(Previous README notes vv)
* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.
