# Learn about ProCoDA

The ProCoDA manual and tutorial is part of an [Environmental Engineering Laboratory Manual](https://monroews.github.io/EnvEngLabTextbook/ProCoDA/ProCoDA.html) developed at Cornell University.

# Install directions
In order to use ProCoDA software you need to install 5 components. The 5th component is for connecting with Modbus devices. ProCoDA is currently a 64 bit application.

1.  [LabVIEW Run time engine 2019](http://www.ni.com/en-us/support/downloads/software-products/download.labview.html#301740)
1.  [National Instruments Data Acquisition 19.1 for acquiring voltage data from sensors](https://www.ni.com/en-us/support/downloads/drivers/download.ni-daqmx.html#311818) 
1.  [National Instruments VISA (for serial communication with instruments)](http://www.ni.com/download/ni-visa-15.0.1/5693/en/)
1.  [ProCoDA zipped installer](https://github.com/monroews/LabVIEW/raw/master/ProCoDA%20Installer.zip)
1.  [Modbus driver using advantech-bb 485usb9f-2w](http://www.bb-elec.com/getattachment/d21dc7d2-d20b-4a70-9011-5fa405c842a8/USB_Drivers_PKG_v2-12-26-(Win-10).zip.aspx)

The first 3 items only need to be installed on your computer once. If there are updates to ProCoDA, all you need to do is reinstall the 4th item. The 5th item is the RS232 - RS485 converter driver.

## todo
Golander Pump: write the registers one by one, and the delay time between the write command should be at least 50ms
Change the error code 999 so that it doesn't round the number before substituting the code so that it doesn't cause a cumulative shift in the value with multiple errors.
## Update log

|Date	|update| Version |
| - | - | - |
| 8/30/2022 | new HF MTOL+ for current HF turbidimeters  | 3.0.0.15 |
| 11/9/2020 | shift 999  to x.xxxxx999, pump state 0 means always, - means not. | 3.0.0.12 |
| 9/17/2020 | Replace -999 error code with x.xxxx999 so it doesn't mess up graphs and PID | 3.0.1.0 |
| 7/22/2020 | Fixed Golander firmware bug that doesn't update both on/off and cw/ccw with a single write | 3.0.0.9 |
| 7/22/2020 | Fixed two wiring issues so that chemtrac read all and modbus read all both work | 3.0.0.8 |
| 7/17/2020 | Increased Modbus timeout from 1 s to 2 s to see if that will enable chemtrac communication (not an improvement)| 3.0.0.6 |
| 3/24/2020 | PID change I and D terms to have units of seconds. Eliminate multiply by 100 for output. Use PID VI that is part of LabVIEW package.|3.0.0.5|
| 3/24/2020 | Abort of open calibration file in Photometer doesn't erase calibration data | 3.0.0.3|
| 3/19/2020 | Completely rebuilt modbus interface. Created modbus buffer and a separate loop for modbus director | 3.0.0.2 |
| 3/1/2020 | Set smart modbus delay to 1 s for chemtrac. Confirmed that terminal 120 ohm resistor is needed| 2.0.0.22 |
| 2/29/2020 | Created 1 s offset to modbus meter reads so they don't all read at the same time. Smart modbus delay that only delays if needed| 2.0.0.19 |
| 2/28/2020 | Added 5 ms delay inside Modbus read so that the read function shares processor time. This doesn't seem to have been an improvement.| 2.0.0.17 |
| 2/21/2020 | Increased Modbus timeout for reading registers from 100 ms to 140 ms so that HFAccUView works| 2.0.0.16 |
| 2/21/2020 | Increased Modbus delay between devices from 120 ms to 200 ms so that old rs232 to rs485 adapters work| 2.0.0.14 |
| 2/19/2020 | Added version number and fixed logic in Chemtrac read | 2.0.0.13 |
|12/10/2019|HF and Chemtrac external code won't try to read from modbus until they have the correct number of setpoint inputs. In addition, the chemtrac read all code will only attempt to read after there has been a modbus communication error after the 3rd call to the code. This will share processor time in ProCoDA so that hopefully ProCoDA will remain more responsive when there are communication errors.| |
|12/7/2019| split chemtrac external code into a read all and store in a buffer, and a read register from the buffer.| |
|11/5/2019| changed state log to .tsv and replace " " with "_" in filenames.| |
|10/27/2019| added Golander pump code that uses two different flows for two different sets of states| |
|9/3/2019| modbus com with multiple types of devices now has few errors. ALL MODBUS DEVICES MUST HAVE EVEN PARITY| |
|8/23/2019| serial port for modbus communication is initialized once on first call| |
|8/13/2019|**upgrade to LabVIEW 2019. **Includes upgrade to Golander pump controller| |
|7/31/2019|added clock on data acquisition and logic loops to run at data acquisition rate. HF turbidimeter now requires data rate.| |
|7/25/2019|eliminated "add before" options in rule editor, changed chemtrac to no parity, Golander pump turns off on Off state, impossible to delete on off setpoints| |
| 7/23/2019|Added modbus devices Golander and Chemtrac HydroACT| |
| 2/21/2019|Slowed default data acquisition to read 25 scans each time (net rate of 100 Hz with 25 point averaging). Added read all scans in buffer to handle computer bottlenecks. New graph with multiple plots and two axis.| |
|9/29/2018| added modbus rtu for HF meters. Deleted other com protocols. Optional com port info. HF meters must all be connected through a single com port. USB com ports may work better than old serial ports. I adjusted the Modbus RTU timeout to 500 ms.| |
|9/26/2018| added modbus ASCII com for HF turbidimeters | |
|1/30/2017|	added new external code for PID water depth/temperature control| |
|12/3/2016|	added temperature/depth control based on water temperature target| |
|11/30/2016|	added shared variables to state exit logic so that variables would have the correct index values.| |
|11/22/2016|	send time in current state to external code| |
|10/28/2016|	revised directions for calibration of peristaltic pumps, fixed gran plot error that caused dialog box to lock up.| |
|9/23/2016|	removed rule and sensor configure file types, disabled zero and set options for photometer, eliminated bogus sensor input for setpoint controlled PID.| |
|9/16/2016| Added auto zero for volt offset and physical offset for photometer.| |
|9/8/2016|	Fixed HF scientific code so it loads correctly (deleted clear error VI that wasn't included in the compiled code) Also learned not to run the source ProCoDA with external code connected unless the external code is the source code. Otherwise the project will switch to the installed code rather than the source code when it builds the next install.| |
|9/2/2016|	fixed PID code that hadn't been compiled to version 2015| |
|9/1/2016|	fixed peristaltic pump code that hadn't been compiled to version 2015| |
|8/19/2016|	added zeroing capability to Dissolved Oxygen calibrator (allows the use of Vernier DO probes).| |
