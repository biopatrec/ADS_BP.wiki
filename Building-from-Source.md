# ALC Firmware

The ALC firmware is part of an open-source project designed to help provide an extensible, low cost solution for bioelectric signal acquisition. It is designed to run on a [Texas Instruments Tiva C-series Launchpad](http://www.ti.com/tool/ek-tm4c123gxl) board in conjunction with a [Texas Instruments ADS1299 analog front-end](http://www.ti.com/product/ADS1299) and the [BioPatRec](https://github.com/biopatrec/biopatrec/wiki) software suite.

### Building from Source

**Before you begin:**

The following packages are needed to build the firmware:

 - [Code Compositor Studio (CCS)](http://www.ti.com/tool/ccstudio)
 - [TivaWare for C Series](http://www.ti.com/tool/sw-tm4c)

If you are unfamiliar with CCS, firmware development, or the capabilities of the Tiva Launchpad, you may want to review some of the tutorial projects provided by Texas Instruments [here](http://software-dl.ti.com/trainingTTO/trainingTTO_public_sw/GSW-TM4C123G-LaunchPad/TM4C123G_LaunchPad_Workshop_Workbook.pdf). The tutorial also provides instructions on how to install CCS with the correct toolchain for the ARM processor and set up any necessary dependancies.

**Download the Source:**

Download the project source code through the web or using the following git command to clone the repository to a folder called ADS_BP:
```sh
$ git clone https://github.com/biopatrec/ADS_BP.git ADS_BP
```

**Compiling the Project:**

Import the project into CCS using the File->Import dialog and select the folder downloaded above. Once the project is loaded, selecting the `Build` option should compile the appropriate firmware.

**Note:** Make sure all the linked resources are resolved correctly. If any are not found, have changed version, or were installed to a non-standard path, correct the links (namely, the `TIVAWARE_INSTALL` path variable) before proceeding. Linked resource paths can be changed under the following sections of the project properties dialog:
- "Path Variables" tab under `Resource->Linked Resources`
- "Variables" tab under `Build`
- `Build->ARM Linker->File Search Path`