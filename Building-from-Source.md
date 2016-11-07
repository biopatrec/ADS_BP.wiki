# ADS_BP Firmware

The ADS_BP firmware is part of an open-source project designed to help provide an extensible, low cost solution for bioelectric signal acquisition. It is designed to run on a [Texas Instruments Tiva C-series Launchpad](http://www.ti.com/tool/ek-tm4c123gxl) board in conjunction with a [Texas Instruments ADS1299 analog front-end](http://www.ti.com/product/ADS1299) and the [BioPatRec](https://github.com/biopatrec/biopatrec/wiki) software suite.

Documentation about the project can be found [here](http://biopatrec.github.io/ADS_BP/)

### Building from Source

**Before you begin:**

You will need to install [Code Compositor Studio (CCS)](http://www.ti.com/tool/ccstudio) to compile the firmware.

If you are unfamiliar with CCS, firmware development, or the capabilities of the Tiva Launchpad, you may want to review some of the tutorial projects provided by Texas Instruments [here](http://software-dl.ti.com/trainingTTO/trainingTTO_public_sw/GSW-TM4C123G-LaunchPad/TM4C123G_LaunchPad_Workshop_Workbook.pdf). The tutorial also provides instructions on how to install CCS with the correct toolchain for the ARM processor and set up any necessary dependancies.

Note that, for this project, it is not necessary to install the TivaWare library suite.

**Download the Source:**

Download the project source code through the web or using the following git command to clone the repository to a folder called ADS_BP:
```sh
$ git clone https://github.com/biopatrec/ADS_BP.git ADS_BP
```

**Compiling the Project:**

Import the project into CCS using the File->Import dialog and select the folder downloaded above. Once the project is loaded, selecting the `Build` option should compile the appropriate firmware.

**Troubleshooting**

Depending on which options were selected during Code Composer Studio, importing the project into CCS may fail with a warning about not having the correct compiler installed. If this happens, open the CCS App Center, and install the ```TI ARM Compiler```. Then, try importing the project again.