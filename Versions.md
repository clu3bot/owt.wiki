**Version 1.0.0**
* 1.0.0 is version beta
* **Initial Release Date February 15th 2021**

**Version 1.0.1**
* Wrapped echo and sleep in wrapper "ewr" this cut down roughly 50 lines of code. 
* **Release Date February 16th 2021** 

**Version 1.2.0**
* owt now prompts the user on startup if root permission are not detected. This was put in place to prevent issues with tools that require root permissions. 
* Major changes to functionality on how owt detects network interfaces. owt now supports use of any currently used interface (USB WiFi adapters are now supported).
* Minimal U.I. changes. [Permission Status] now added to script intro.
* All changes concluded 285 lines of code were added and 239 lines of code were deleted.
* **Release Date February 23rd 2021** 
 
**Version 1.2.1**
* owt now prompts the user to update the script on startup. by pressing enter the script will automatically update. If owt is already up to date the script continues & when updates are applied the script exits and prompts the user to start the script again.
* **Release Date February 23rd 2021**

**Version 1.2.2**
* bug fixes
* fixed issue where script wouldn't start properly in monitor mode. fixed issue where script started in update loop due to lack of internet connectivity. 
* **Release Date February 26th 2021**

**Version 1.2.3**
* minimal U.I. changes. added ecmonm and ecmanm wrapper functions.
* **Release Date February 26th 2021**

**Version 1.2.4**
* fixed many syntax errors
* added mode_vars function to define the mode and interface variable. this is used opposed to check_mode because check_mode is specifically for main menu.
* **Release Date February 27th** 