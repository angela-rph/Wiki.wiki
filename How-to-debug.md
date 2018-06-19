# How to debug with Eclipse and Sloeber
## 1 - Software requirements
### 1.1 - Install Eclipse C/C++ IDE
+	**If you do not have any Eclipse package installed** <br>
Download Eclipse installer from http://eclipse.org/downloads , choose Eclipse IDE for C/C++ Developers and follow the installer instructions . 

![Tips](https://github.com/angela-rph/Wiki/blob/master/img/Tips-icon.png)  Be aware of your Eclipse directory path name, in order to avoid potential issues with Sloeber installation. See troubleshooting section for more information.

![EclipseInstaller](https://github.com/angela-rph/Wiki/blob/master/img/eclipse-installer.png)

+	**If you already have an Eclipse packages (Java, Java EE, …) on your system** <br>
You can install the CDT (C/C++ Development Tooling ) plugin as follow : <br>

  1.   Launch **Eclipse > Help > Install New Soft.**<br>
  2.   In the “**Work with**” section, choose: Oxygen - http://download.eclipse.org/releases/oxygen (depending on your Eclipse packages ven).<br>
  3.   In the “**Name**” box, expand “**Programming Language**” and choose **“C/C+ Development Tools > Next > Fin”**.<br>

**1.1.1.	Install the OpenOCD debugging Eclipse plug-in - GNU MCU Eclipse** 


The GNU MCU Eclipse plug-in provides multiple tools based on the GNU toolchains to ease project development. To use the debug features, we need to download OpenOCD, an open source software that provides debugging and in-system programming for embedded device.

Launch Eclipse, go to **“Help > Eclipse Marketplace”** and search for the **GNU MCU**. <br>

![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/eclipse-MP.png)

In the tree view, expand **“GNU MCU Eclipse {version}”** and uncheck all items expect **“GNU MCU C/C++ OpenOCD Debugging”**, confirm and follow the recommended instructions. Then restart Eclipse.<br>

![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/eclipse-MPGNU.png)

To finish the OpenOCD plug in configuration, and for a simpler integration, install OpenOCD binaries. 
Follow the **“How to install the OpenOCD binaries”** instructions from: https://gnu-mcu-eclipse.github.io/openocd/install/ 

###  1.2 - Install Sloeber (The Arduino Eclipse Plugin) 
From the Eclipse main tab, go to **“Help > Eclipse Marketplace”** and search for **Sloeber**.

![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/eclipse-MPSloeber.png)

Download the Sloeber plugin , follow the recommended instructions and restart Eclipse. 

By now, the main tab should look like the following:
![EclipseMP](https://github.com/angela-rph/Wiki/blob/master/img/Sloeber-menu.png)

### 1.3 Install STM32 Cores
Open **“Arduino > Preferences”**.<br>
![SloeberPref](https://github.com/angela-rph/Wiki/blob/master/img/preferences-Sloeber.png)

In the tree view that pops up, go to **“Arduino > Third party index url’s”** and add the URL for the STM32 support package index file:
https://raw.githubusercontent.com/fpistm/BoardManagerFiles/splittools/STM32/package_stm_index.json .

![IndexUrl](https://github.com/angela-rph/Wiki/blob/master/img/urlindex-sloeber.png)

Hit **“Apply and Close”** then re-open the **“Arduino > Preferences”** menu. The STM32 Core is now available in the **“Platforms and Boards”** menu.

![IndexUrl](https://github.com/angela-rph/Wiki/blob/master/img/core-install.png)

Select the latest version and hit **“Apply and Close”**.

## 2 - Programming the boards
Arduino build hooks are currently not supported by Sloeber (See GitHub issue #927), leading to some build issues. In order to avoid this, and before starting a new project, some configurations needs to be done. Open your STM32 core package folder; it might be in your Eclipse installation folder. The path should look like this one: <br>

_<Eclipse installation path>\eclipse\arduinoPlugin\packages\STM32\hardware\stm32\1.2.0. _

In this folder, open the platform.txt file and follow carefully these steps   : <br>
-	Find the: “compiler.extra_flags=-mcpu={build.mcu} -mthumb @{build.opt.path}” line. <br>
-	Delete the “ @{build.opt.path} “ part.<br>
-	Save your modification.<br>
-	Relaunch Eclipse. <br>

Now, we are ready to create our first project . There is multiple options to start a new project. 

--> **Option A:** From the **“Arduino“** menu, click on **“New Sketch”**. <br>
![NP1](https://github.com/angela-rph/Wiki/blob/master/img/NP1.png)

--> **Option B:** Click on the “XXXXXXXXXXXXXXXXXXXXXXX ” icon directly from the toolbar.<br>
--> **Option C:** From the **“File > New > Project…”** click on **“Arduino New Sketch”** and **“Next”**.

![NP2](https://github.com/angela-rph/Wiki/blob/master/img/NP2.png)

Regardless of the chosen method, set your **“Project name”** and the **“Location”** of your project. Then, push the **“Next”** button.
![ArduinoProject](https://github.com/angela-rph/Wiki/blob/master/img/ArduinoProject.png)
Complete the Arduino required information (board type, port number …) form and click **“Next”**. Do not forget to select the **“Platform folder”** that corresponding to the STM32 Core version previously installed.

![ProjectConfig](https://github.com/angela-rph/Wiki/blob/master/img/ProjectConfig.png)

From there, you can create your own sketch or use pre-configured examples. <br>
To evaluate the Eclipse IDE and Sloeber, we will try the **“Blink”** example.<br>
From the **“select code”** bar, apply **“Sample sketch”** and then choose **“Examples > 01.Basics > Blink”** and **“Finish”**.

![Arduinoexemple](https://github.com/angela-rph/Wiki/blob/master/img/ArduinoExemple.png)

The STM32 Core provide the GCC ARM Toolchain, so you do not have to download it in order to program your board. 

Use the **“Arduino” **menu or the "XXXXXXXXXXXXXX" button on the toolbar to upload your sketch. If the setup is correct, the LED should blink on your board.
