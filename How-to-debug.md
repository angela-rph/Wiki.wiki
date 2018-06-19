# How to debug with Eclipse and Sloeber
## 1 - Software requirements
### 1.1 - Install Eclipse C/C++ IDE
+	**If you do not have any Eclipse package installed** <br>
Download Eclipse installer from http://eclipse.org/downloads , choose _**Eclipse IDE for C/C++ Developers**_ and follow the installer instructions . 

![Tips](https://github.com/angela-rph/Wiki/blob/master/img/Tips-icon.png)  Be aware of your Eclipse directory path name, in order to avoid potential issues with Sloeber installation. See troubleshooting section for more information.

+	**If you already have an Eclipse packages (Java, Java EE, …) on your system** <br>
You can install the CDT (C/C++ Development Tooling ) plugin as follow : 
  1.   Launch _**Eclipse > Help > Install New Soft.**_<br>
  2.   In the _“**Work with**”_ section, choose: Oxygen - http://download.eclipse.org/releases/oxygen (depending on your Eclipse packages ven).<br>
  3.   In the _“**Name**”_ box, expand _“**Programming Language**”_ and choose _**“C/C+ Development Tools > Next > Fin”**_.<br>

**1.1.1.	Install the OpenOCD debugging Eclipse plug-in - GNU MCU Eclipse** 


The GNU MCU Eclipse plug-in provides multiple tools based on the GNU toolchains to ease project development. To use the debug features, we need to download OpenOCD, an open source software that provides debugging and in-system programming for embedded device.

Launch Eclipse, go to _**“Help > Eclipse Marketplace”**_ and search for the _**GNU MCU**_. <br>

![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/eclipse-MP.png)

In the tree view, expand _**“GNU MCU Eclipse {version}”**_ and uncheck all items expect _**“GNU MCU C/C++ OpenOCD Debugging”**_, confirm and follow the recommended instructions. Then restart Eclipse.<br>

![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/eclipse-MPGNU.png)

To finish the OpenOCD plug in configuration, and for a simpler integration, install OpenOCD binaries. 
Follow the _**“How to install the OpenOCD binaries”**_ instructions from: https://gnu-mcu-eclipse.github.io/openocd/install/ 

###  1.2 - Install Sloeber (The Arduino Eclipse Plugin) 
From the Eclipse main tab, go to _**“Help > Eclipse Marketplace”**_ and search for _**Sloeber**_.

![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/eclipse-MPSloeber.png)

Download the Sloeber plugin , follow the recommended instructions and restart Eclipse. By now, the main tab should look like the following:
![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/Sloeber-menu.png)

### 1.3 Install STM32 Cores
Open _**“Arduino > Preferences”**_.<br>
In the tree view that pops up, go to _**“Arduino > Third party index url’s”**_ and add the URL for the STM32 support package index file:
https://raw.githubusercontent.com/fpistm/BoardManagerFiles/splittools/STM32/package_stm_index.json .

![IndexUrl](https://github.com/angela-rph/Wiki/blob/master/img/urlindex-sloeber.png)

Hit _**“Apply and Close”**_ then re-open the _**“Arduino > Preferences”**_ menu. The STM32 Core is now available in the _**“Platforms and Boards”**_ menu.

![IndexUrl](https://github.com/angela-rph/Wiki/blob/master/img/core-install.png)

Select the latest version and hit _**“Apply and Close”**_.

## 2 - Programming the boards
Arduino build hooks are currently not supported by Sloeber (See GitHub issue #927), leading to some build issues. In order to avoid this, and before starting a new project, some configurations needs to be done. Open your STM32 core package folder; it might be in your Eclipse installation folder. The path should look like this one: <br>

_<Eclipse installation path>\eclipse\arduinoPlugin\packages\STM32\hardware\stm32\1.2.0. _

In this folder, open the platform.txt file and follow carefully these steps   : <br>
-	Find the: “compiler.extra_flags=-mcpu={build.mcu} -mthumb @{build.opt.path}” line. <br>
-	Delete the “ @{build.opt.path} “ part.<br>
-	Save your modification.<br>
-	Relaunch Eclipse. <br>

Now, we are ready to create our first project . There is multiple options to start a new project. 

--> _**Option A:**_ From the _**“Arduino“**_ menu, click on _**“New Sketch”**_. <br>
![NP1](https://github.com/angela-rph/Wiki/blob/master/img/NP1.png)

--> _**Option B:**_ Click on the “XXXXXXXXXXXXXXXXXXXXXXX ” icon directly from the toolbar.<br>
--> _**Option C:**_ From the _**“File > New > Project…”**_ click on _**“Arduino New Sketch”**_ and _**“Next”**_.

![NP2](https://github.com/angela-rph/Wiki/blob/master/img/NP2.png)

Regardless of the chosen method, set your _**“Project name”**_ and the _**“Location”**_ of your project. Then, push the _**“Next”**_ button.
Complete the Arduino required information (board type, port number …) form and click _**“Next”**_. Do not forget to select the _**“Platform folder”**_ that corresponding to the STM32 Core version previously installed.

![ProjectConfig](https://github.com/angela-rph/Wiki/blob/master/img/ProjectConfig.png)

From there, you can create your own sketch or use pre-configured examples. <br>
To evaluate the Eclipse IDE and Sloeber, we will try the _**“Blink”**_ example.<br>
From the _**“select code”**_ bar, apply _**“Sample sketch”**_ and then choose _**“Examples > 01.Basics > Blink”**_ and _**“Finish”**_.

![Arduinoexemple](https://github.com/angela-rph/Wiki/blob/master/img/ArduinoExemple.png)

The STM32 Core provide the GCC ARM Toolchain, so you do not have to download it in order to program your board. 

Use the _**“Arduino”**_ menu or the upload button on the toolbar to upload your sketch. If the setup is correct, the LED should blink on your board.
