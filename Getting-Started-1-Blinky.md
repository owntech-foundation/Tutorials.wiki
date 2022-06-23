# Objective

The goal of this tutorial is to learn how to compile a code and load it into the O2 power converter.

<details>
<summary>

## Required hardware

</summary>

* O2 v_1_1_2
* STLinkV3
* PC 64-bits (windows or linux)

</details>

<details>
<summary>

## Required software

</summary>

:warning: Make sure that you have git installed on your machine.

</details>

<details>
<summary>

## Setup the work environment

</summary>

To use OwnTech's system, we will use:

* Visual Studio Code - The platform we will use to write code.
* PlatformIO - A Visual Studio Code plugin that is a toolbox for microcontrollers :warning: Make sure that you have more than 2GB on your hard drive so that PlatformIO can download all the required files without issues.

Here is how to setup the work environment:

1. Create an empty folder in which you will work throughout the tutorials. :warning: Make sure that you have administrator privileges on the folder where you clone your repository.
2. Installation of Visual Studio Code: Download Visual Studio Code, either from <https://code.visualstudio.com/> or from the repository manager of your OS. Install it.

![Blinky step1 - Download VSCode](uploads/e3aa910b23fa9acadc6eebadecc0be9c/image.png)

3. Installation of PlatformIO: Launch Visual Studio Code. On the left side menu, click on the extension icon ![extension_icon](uploads/89a3939f76d6fa6afbfcce33e5df72f1/image.png). In the search engine, type "PlatformIO IDE", and click install. Finally, restart Visual Studio Code when you are prompted to do so.

![Blinky step 2 - PlatformIO installation](uploads/e708c0c01b7213bac38925ddc64292f9/image.png)


Now we will download the “Blinky” code from Git to Visual Studio, and compile it.

4. In Visual Studio code, on the left side menu, click on PlatformIO icon ![platformio_icon](uploads/36e8f436ff07d405604188cfe2fef4d6/image.png)! Pro tip: if the alien icon does not show up spontaneously, wait for a few more seconds, then press F1 key and type platformio home.
5. In Platform.io, select "Clone Git Project ". PlatformIO will automatically open a field in which you can type `https://gitlab.laas.fr/owntech/tutorials.git` and press enter. PlatformIO will ask you in which folder to clone the project. Choose the folder you have created previously. A pop up will appear asking if you trust the authors. You can trust us. :smile:\
   :warning: Make sure that the name of the cloned project has no space in its path as it would create issues.

![Blinky step4 - clone the git repository](uploads/0c45b57436ef6436232d8d7372bde24a/image.png)


6. Make sure you are on the main branch of the Git project. You should see the following file tree.

![Blinky step 5 - File tree and main branch](uploads/42a3d3ff07966040cbc717cab6c49a68/image.png)

## Setup the hardware

7. Now we will connect OwnTech’s O2 to the PC.

* Connect the USB power supply cable as shown in the picture below. Pay special attention to the connection of USB power supply cable to avoid inversion. Ground = black cable and Positive = red cable. The LED2 of the O2 should be ON.
* Connect the micro-JTAG connector of the O2 to the PC thanks to the STLinkV3. The leds PWR and COM of the STLinkV3 should be ON.

![connection_wires](uploads/dab12329cd330480d6184be05e033028/connection_wires.png)

## Build and Upload

8. In the bottom menu, click on the Build icon ![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png). This will launch the compilation of the code. If this is the first time that you compile, Visual Studio Code will download several extensions that are required to write the code onto OwnTech’s microprocessor. When the compilation is completed, you should see \[SUCCESS\] in the terminal.
9. In the bottom menu, click on the Upload icon ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png). This will flash the compiled code on the microcontroller of the O2. When the process is completed, you should see \[SUCCESS\] in the terminal.

:warning: For Linux users, you may have the LIBUSB_ERROR_ACCESS error when uploading to the board, check your udev permissions: <https://community.platformio.org/t/stm32-vs-code-mbed-upload-issue-error-libusb-open-failed-with-libusb-error-access-error-open-failed/10650>

10. The LED1 of the O2 should blink. You can change the blinking frequency by modifying the input of the k_msleep() function in the file src/main.cpp.
11. In the bottom toolbar, click on the Serial Monitor icon ![serial_icon](uploads/69891c89ab7339ebfe09d1d94cfca49e/image.png). The O2 is printing “Hello world!” in the terminal.

\
That’s it!

</details>

<details>
<summary>

## To go a little further

</summary>

- :hot_pepper: How would you change the frequency of the blink?
- :hot_pepper: :hot_pepper: How would you change the pattern of the blink?
- :question: Have you any other interesting ideas for the blink?

</details>

**Contributors**

- Owntech team in 2021
- 2021.11.04: Loïc Quéval, Romain Delpoux, Adrien Prévost
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Adrien Prevost, Loïc Quéval
- 2022.03.13: Luiz Villa
- 2022.05.06: Luiz Villa
- 2022.06.23: Loïc Quéval