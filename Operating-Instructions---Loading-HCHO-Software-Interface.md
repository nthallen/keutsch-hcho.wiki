The QNX algorithms that control all aspects of Harvard FILIF can be accessed via VMware Workstation Pro installed on the group's formaldehyde laptop (Lenovo Legion Y520-15IKBN; Model Name: 80WK; S/N PF0VWCM0; Manufactured on August 22, 2017 in China). Learning some basic UNIX commands is highly recommended, though you will likely pick them up as you use the instrument more often.

(1) Open up VMware Workstation Pro and open the virtual machine (VM) located in Documents >> Virtual Machines called **QNX**.

(2) Power up the VM and login with your QNX credentials provided by Norton Allen

(3) Right-click with your mouse on the Desktop and select **Terminal** from the drop-down menu.

(4) The default directory with a new terminal open is your home directory on the network (i.e., /home/USERNAME/). Navigate to the **hcho** directory by typing `cd /home/hcho/`

(5) Type `./doit` in order to start the HCHO instrument algorithms. They will only load if the electronics box is powered on and you're connected to the same network as the instrument.