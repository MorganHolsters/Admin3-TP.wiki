**`Sole contributor : Morgan Holsters`**

# Installation
## Pre-requisites 
* A physical server or a cloud-based server
* A VMware account to log in, activate products, and download the ISO
> * Can also be downloaded as a [trial version](https://my.vmware.com/en/group/vmware/evalcenter?p=free-esxi7)
* An image of the latest ESXI, we are currently on [7.0](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.esxi.install.doc/GUID-016E39C1-E8DB-486A-A235-55CAB242C351.html)
* A program to turn the ISO into a bootable USB version
> * I recommend using [rufus.exe](https://github.com/pbatard/rufus/releases/download/v3.20/rufus-3.20.exe)

## Create a Bootable USB (Only applies to Physical server)

## Physical server
### Checklist
* Physical server checklist  
- [ x ]Prepare monitor and keyboard/mouse with appropriate cables
- [ ] - Plug in the bootable USB from the previous step
- [ ] - Power up the server  
![Image from physical server booting](https://user-images.githubusercontent.com/64076952/197779415-fed5dbd2-917b-4afd-8248-5a6178ba2e87.png)  
- [ ] - Write down the ILO IPV4 address
1. Date and time BIOS
- [ ] - When the system displays the "Splash Screen" you must press F9 rapidly to configure the BIOS
![HP Splash Screen](https://user-images.githubusercontent.com/64076952/197780068-443e7ac8-4fdc-449d-87a9-d1517e1e6e05.png)   
- [ ] - When you are on the system utilities you simply select the Date Time Boot Menu
![Date and TIME BIOS](https://user-images.githubusercontent.com/64076952/197784558-f5135978-98ef-482a-8501-b229d4028b78.png)  
  
2. Configuring RAID array
- [ ] - When the system displays the "Splash Screen" you must press F9 rapidly
![HP Splash Screen](https://user-images.githubusercontent.com/64076952/197780068-443e7ac8-4fdc-449d-87a9-d1517e1e6e05.png)  
- [ ] - Upon entering the **system utilities** go to System configuration and press enter (navigation is done with the **arrow keys** and selection is made using the **enter** key > You may then select **smart array** 
![Selecting Smart array](https://user-images.githubusercontent.com/64076952/197783749-b369e909-821c-428f-9775-2c74e6f0887e.png)

3. Configure ILO (HP servers only) 
This allows you to remotely configure and monitor your physical server and change BIOS settings.  
- [ ] - Plugin RJ45 cable to the corresponding ILO ethernet port
![HPE ILO port](https://user-images.githubusercontent.com/64076952/197785518-2a4d9a75-a623-4d0d-9743-1d4e651c5e83.png)  
- [ ] - When the system displays the "Splash Screen" you must press F9 rapidly
![HP Splash Screen](https://user-images.githubusercontent.com/64076952/197780068-443e7ac8-4fdc-449d-87a9-d1517e1e6e05.png)  
- [ ] - Upon entering the **system utilities** go to System configuration and press enter (navigation is done with the **arrow keys** and selection is made using the **enter** key > You may then select **smart array** 
![Selecting Smart array](https://user-images.githubusercontent.com/64076952/197783749-b369e909-821c-428f-9775-2c74e6f0887e.png)  
- [ ] - Select the **iLO 4 Configuration Utility**
- [ ] - Set DHCP to OFF and assign an IP (this includes IP, Subnet, Gateway)
- [ ] - Reboot server
- [ ] - You can now login to the corresponding IP address and enter the username and password **located on the label attached to the device**
![iLO 4](https://user-images.githubusercontent.com/64076952/197788506-b15ce65e-eda4-4b4c-b47a-a74af8050bda.png)  

4. Installing ESXI from a bootable USB
- [ ] - Enter the Boot menu from the "splash screen" using the **F11** function key  
![Boot menu Spash Screen](https://user-images.githubusercontent.com/64076952/197786685-924c8826-3048-4f2a-b14b-c3a7466cad3a.png)   
- [ ] - Select the bootable USB containing the ISO for ESXI V7.0
- [ ] - Reboot server and let it boot automatically on the USB
- [ ] - Press enter on the ESXI 7 installation prompt 
![image](https://user-images.githubusercontent.com/64076952/197788974-4c166170-8077-4d7c-abc2-0b698449999b.png)  
- [ ] - Select the **drive from which you wish to `install` the ESXI** (If you have configured raid as indicated previously you will see all your raid configurations instead) 
![image](https://user-images.githubusercontent.com/64076952/197789093-8e37dd90-ac02-4faf-95d2-08100c1a3af9.png)   
- [ ] - Select the keyboard layout you wish to use (default is QWERTY)   
![image](https://user-images.githubusercontent.com/64076952/197789467-6c16c134-7346-4bc0-b39d-aa5d71ec261b.png)  
- [ ] -  Input a root password **You will not be able to visualize it**
![image](https://user-images.githubusercontent.com/64076952/197789777-3b9069bd-3cef-4524-a894-bd95e724672a.png)    
- [ ] - When the installation is complete please remove the USB and reboot the server
![image](https://user-images.githubusercontent.com/64076952/197790180-54eca5e2-bca1-4a49-82a4-1694ba143dcf.png)  
- [ ] - When the server has rebooted it will then go into the ESXI boot and you will receive the following prompt (It gives you the **management IP for the server ** )
![image](https://user-images.githubusercontent.com/64076952/197790768-7ac71bcf-5451-4f44-aed9-d318081e8be3.png)  
- [ ] - Go to any browser and type in the IP address that is displayed and you will land on the page that allows you to configure and monitor 


## Configuration ESXI 7
### Create a VM
### Create and manage storage

- [ ] - 
- [ ] - 

## Usefull links 
* https://linuxhint.com/setup-synology-nas-vmware-datastore/ 
* http://woshub.com/shrinking-vmdk-virtual-disk-vmware-esxi/
