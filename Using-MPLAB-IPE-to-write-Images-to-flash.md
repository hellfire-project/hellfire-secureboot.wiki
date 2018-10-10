This page describes how to write bootloader and firmware image to the board flash using MPLAB IPE.

## Connect to board

Select the appropriate Device (e.g., PIC32MZ2048EFM144) and click on "Connect" button.

![Step 1](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe01.jpg)

Configure tool to enter in Advanced Mode.

![Step 2](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe02.jpg)

Log on using default password "microchip". Check option "Keep me looged in".

![Step 3](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe03.jpg)
 
## Write the secure bootloader

Check the "Erase All before Program" option.

![Step 4](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe04.jpg)

Load bootloader image (Microchip_Eth_Starter_Kit_prplSecureBoot.hex) and click on "Program" button.

![Step 5](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe05.jpg)

## Write the hypervisor

Go to Settings > Advanced Mode > Memory.

![Step 6](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe06.jpg)

Uncheck the "Allow Tool to select memories and ranges" option.
In the Manual select area, check "Programa Memory" and "Configuration Memory.
Change the "Program Memory Range" to 0x1D000000 - 0x1D01FFFF.

![Step 7](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe07.jpg)

Uncheck the "Erase All before Program" option.

![Step 8](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe08.jpg)

Load the hypervisor image (firmware.hex) and click on "Program" button.

![Step 9](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe09.jpg)

Done!

![Step 10](https://github.com/hellfire-project/hellfire-secureboot/blob/master/docs/images/mplab_ipe10.jpg)
