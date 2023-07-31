# Mechanical/Optical Setup

(1) The FILIF Laser Plate

The Laser Plate is packed separately within a Pelican Storm Case. 

> NOTE: The Pelican Case and Laser Plate should always remain in a flat/horizontal position!

The Laser Plate includes the (1) Eagleyard DFB laser mounted in the (2) Thorlabs laser driver. It is fiber coupled to the (3) Innolume SOA, which is driven by output from the (4) Boston Electronics pulser. The pulsed output is then fiber coupled for input to the Thorlabs Fiber amplifier.

[Picture of Laser Plate]

It should carefully unpacked and mounted on the black tray on the FILIF instrument rack. The necessary hardware is on the tray.

> NOTE: The tray may be secured for transit with cable ties. These will need to be removed before the tray can be extended.

(2) The Fiber Amplifier

Once the Laser Plate is secure, the Thorlabs Fiber Amp should be placed in the rear of the tray. The black foam has cutouts to guide positioning.

At this point the thick blue fiber from the Laser Plate can be connected to the input of the Fiber Amp.

The tray can now be pushed in.

(3) Power for the Thorlabs Laser Driver

Plug in the Power cable from the 12 V PS to the Thorlabs Laser Driver

When connecting FILIF to power:
1. Ensure that the pump and UPS (uninterruptible power supply) are on separate circuits
2. Check that the red LED on the back of the UPS is **not** lit

# Loading HCHO Interface

The QNX algorithms that control all aspects of Harvard FILIF can be accessed via VMware Workstation Pro installed on the group's formaldehyde laptop (Lenovo Legion Y520-15IKBN; Model Name: 80WK; S/N PF0VWCM0; Manufactured on August 22, 2017 in China). Learning some basic UNIX commands is highly recommended, though you will likely pick them up as you use the instrument more often.

(1) Open up VMware Workstation Pro and open the virtual machine (VM) located in Documents >> Virtual Machines called **QNX**.

(2) Power up the VM and login with your QNX credentials provided by Norton Allen

(3) Right-click with your mouse on the Desktop and select **Terminal** from the drop-down menu.

(4) The default directory with a new terminal open is your home directory on the network (i.e., /home/USERNAME/). You will need to back up two directory levels (`cd ../..`) and navigate to the **hcho** directory by typing `cd /home/hcho/`

(5) Type `./doit` in order to start the HCHO instrument algorithms and display graphical elements (type `./doit -sa` if you don't want graphics and for the interface to load in one terminal window; see below Pro Tip). The interface only loads if the electronics box is powered on and you're connected to the same network as the instrument.

> Pro Tip: Since moving the mouse cursor around the screen is sketchy when accessing QNX over TeamViewer or Chrome Remote Desktop, you are encouraged to type `./doit -sa` since it doesn't require a mouse cursor to move the windows around (since only one window loads). If you are troubleshooting FILIF or setting FILIF up in a new location, then having the graphics load is great for troubleshooting purposes. In that case, simply type `./doit`. 

> Navigating between windows with `./doit -sa`: The keystroke to use when wishing to navigate between windows in non-graphical mode is 'CTRL-A-n' to go forward and 'CTRL-A-p' to go back.

# Quick Start: Data Collection

Assuming that all electronics and the laser are powered up and the pump is running, the following commands should be issued to start data collection. This command sequence also assumes that the scan range is already defined (such as scan start, scan stop, and step size) as well as the offline position relative to online (offline delta), the dither step, and the number of points collected at the online and offline position.

`> swStat Pressure Control Activate` starts a PID algorithm that adjusts the setpoint on the bypass MFC in order to get a pressure reading of 115 Torr inside the detection cell. If the bypass MFC setpoint goes to zero or full scale without reaching a pressure of 115 Torr, then the needle valve adjacent to the inlet of FILIF should be opened or closed accordingly.

`> swStat Chop Dither Enable` ensures that the dithering functionality is enabled. Dithering is helpful to stay on the online position between full scans and helps to minimize the number of times a full scan needs to take place during data collection. 

`> swStat chop start 30 Minute Scan Interval` (also available in intervals of 1, 5, and 10 minutes; values can also be adjusted in algo). This command formally starts data collection by first performing a full spectral scan and using the reference cell signal to identify the online position. After a full spectral scan is performed, the algo automatically starts tuning the laser between the online and offline positions based on the settings defined under Laser Control. After 30 minutes (or whatever interval is used) another full spectral scan will be performed before going back to the online and offline positions.

> A note about data collection: The algorithm runs on the onboard computer on the HCHO instrument. Raw data is also saved onboard the HCHO instrument. This is immensely helpful since it means the Lenovo laptop can be disconnected from the network (or turned off) and the HCHO instrument will still be collecting data with the settings that you last applied. True story from a study at MIT: Since the Lenovo laptop randomly turns off or updates itself, this feature has meant we were still collecting data in the background!

# Stopping Data Collection and Saving Data

To stop data collection and process the data, please issue the following commands:

`> swStat chop stop` should be issued first and should not be issued while a full spectral scan is being run (rather wait for the algorithm to do one complete cycle of online and offline sampling before issuing the command as the workup script doesn't like it when the file ends on a scan).

> If necessary, remember to turn off any flows from the calibration box, and turn Valve 1 off. You don't want to accidentally waste your calibrated HCHO gas cylinder standard if it's connected!

`> quit` will quit out of the interface, stop data from being saved, and return you back to the terminal screen.

> If you want to return to the terminal screen WITHOUT stopping data collection, then you should type `> exit` in the command window.

`$ reduce` should be issued at the command prompt to start the save process between the onboard instrument computer and the laptop. 

After typing reduce, you then select which folder you wish to save the data by typing one of the options mentioned. The two most popular options I've used have been **data** and **junk**, but you can also be fancy and save data in flight, preflight, and calibration. After pressing enter, the reduce algorithm will then ask you to enter a description of the run. Type in whatever text will help you remember what the file contains! Since you will likely collect many data runs, skipping over this step is ill-advised! After you have typed in a description, press enter and then add a period before pressing enter again. The data is now being copied from the FILIF onboard computer and hard drive to the virtual machine on your laptop. This process can take several tens of minutes if you have a large file!

Now you need to move data from the QNX virtual machine to the Windows partition so that we can process the data with our Matlab script! To do this, open a Cygwin terminal on the Windows partition and navigate to the Data/HCHO directory on the D drive (`cd d:/Data/HCHO`). Next type in the following command:

`$ ./getrun data RUN_DATE` where RUN_DATE corresponds to the folder name assigned to your data from the reduce algo on QNX (in the form YYMMDD.n where n is an integer starting at 1). Replace data with junk (or other directory name) if you told the reduce algo to save the data in another directory. Finally, you need to type:

`$ matlab startup.m` which is a Matlab script that will convert the downloaded CSV files containing raw data into .mat files that will be processed by our [Matlab workup script](https://github.com/nthallen/keutsch-hcho/wiki/Matlab-Workup-Script).  





