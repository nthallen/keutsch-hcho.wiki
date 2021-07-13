# Connecting to Power

When connecting FILIF to power:
1. Ensure that the pump and UPS (uninterruptible power supply) are on separate circuits
2. Check that the red LED on the back of the UPS is **not** lit

# Loading HCHO Software Interface

The QNX algorithms that control all aspects of Harvard FILIF can be accessed via VMware Workstation Pro installed on the group's formaldehyde laptop (Lenovo Legion Y520-15IKBN; Model Name: 80WK; S/N PF0VWCM0; Manufactured on August 22, 2017 in China). Learning some basic UNIX commands is highly recommended, though you will likely pick them up as you use the instrument more often.

(1) Open up VMware Workstation Pro and open the virtual machine (VM) located in Documents >> Virtual Machines called **QNX**.

(2) Power up the VM and login with your QNX credentials provided by Norton Allen

(3) Right-click with your mouse on the Desktop and select **Terminal** from the drop-down menu.

(4) The default directory with a new terminal open is your home directory on the network (i.e., /home/USERNAME/). You will need to back up two directory levels (`cd ../..`) and navigate to the **hcho** directory by typing `cd /home/hcho/`

(5) Type `./doit` in order to start the HCHO instrument algorithms and display graphical elements (type `./doit -sa` if you don't want graphics and for the interface to load in one terminal window). The interface only loads if the electronics box is powered on and you're connected to the same network as the instrument.

> Pro Tip: Since moving the mouse cursor around the screen is sketchy when accessing QNX over TeamViewer or Chrome Remote Desktop, you are encouraged to type `./doit -sa` since it doesn't require a mouse cursor to move the windows around (since only one window loads). If you are troubleshooting FILIF or setting FILIF up in a new location, then having the graphics load is great for troubleshooting purposes. In that case, simply type `./doit`. 