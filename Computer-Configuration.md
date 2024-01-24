# Reset Computer
- IT resets the computer, adds it back to the domain, enables administrator priviledges for `svc_aind_behavior`, updates drivers
- Some of the computers have a second hard drive. If the computer has a second hard drive it should be enabled

# Behavior Boxes

## Install `openssh Server`
- This allows SSH access to grab logs from the computers
- [Installation Instructions](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
   - Either go to Settings/System/Optional features, or go to Settings/Apps/Optional features
   - If you see an installation error: 
      - Instructions from [here](https://www.hashmat00.com/1809-rsat-installation-error0x8024500c/)
      - Open the registry editor
      - Navigated to this entry: HKLM/Software/Policies/Microsoft/Windows/WindowsUpdate/AU/
      - In the right pane locate the UseWUServer key and change the value from 1 to 0.
      - Open `Services` then restart `Windows Update`
      - Now try to install OpenSSH client/server
      - Now change the UseWUServer value from back to 1.
      - Open `Services` then restart `Windows Update`
   - Be sure to configure it to automatically start
      - Open `Services` then go to `Open Ssh Server`, `properties` set to start automatic

## Install Github Desktop
- This creates a GUI for easy updates of repositories
- [Installation instructions](https://desktop.github.com/)
   - hit "skip this step"
   - Hit "finish", don't log in
- Install git for windows
   - [installation instructions](https://github.com/git-guides/install-git#install-git-on-windows)

## install the Spinnaker SDK
- We need this driver [Spinnaker SDK version 1.29.0.5](https://www.flir.com/products/spinnaker-sdk/) (driver for FLIR cameras), but it requires a log in. So we copied the driver to two locations
   - [download the driver here](https://alleninstitute-my.sharepoint.com/:u:/g/personal/xinxin_yin_alleninstitute_org/Ef8zZAeZymFFjuz_5T70xs8BV8Qmdd3zVCZ6gvdYAismYQ?e=9WvLlQ)
   - Or access from the aind network drive (\\allen\aind\scratch\behavior\essential softwares)
- Install FULL, x64
- Accept all default options

## Install the NI-DAQ max driver
- [NI-DAQmax version 19.0 for Windows](https://www.ni.com/en/support/downloads/drivers/download.ni-daq-mx.html#484356) (for optogenetic stimulation via NI-DAQ cards)
   - accept all defaults and path locations

## install the FTDI driver (for Harp devices)
   - [FTDI driver](https://ftdichip.com/drivers/) (for Harp devices)
   - Install the version marked: "Click here to download the Windows 7 to Windows 11 and Windows Server driver installer"
   - accept all defaults and path locations

## install the USBXpress driver (for Newscale stages)
   - [driver](https://www.silabs.com/documents/public/software/install_USBXpress_SDK.exe)
   - accept all defaults and path locations

## Install `dynamic-foraging-task` repository
   - [installation instructions](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/wiki/Installation-Instructions)

## Set up the Camera workflows
  - Create a folder `C:\Users\svc_aind_behavior\Documents\camera_workflows`
  - Copy the contents of `C:\Users\svc_aind_behavior\Documents\GitHub\dynamic-foraging-task\src\workflows\Cameras` to the new folder
  - Create a shortcut to the camera workflow, for each box 
    - Right click on the desktop, new, shortcut
    - `C:\Users\svc_aind_behavior\Documents\camera_workflows\Camera_boxA.bonsai`
    - rename the shortcut `Configure Camera BoxA`
  - Configure the workflow based on the Camera USB port [instructions here](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/COM-Port-USB-Camera-Table)  
  - Right click on the shortcut, and click "open with", navigate to the bonsai.exe in dynamic-foraging-task
  - Copy `dynamic-foraging-task\src\desktop_shortcuts\Camera<box num>.bat` to the Desktop
  - Copy `<box num>` A-D depending on the computer

## Configure the waterlog workflow launcher
   - [Documentation needed](https://github.com/AllenNeuralDynamics/aind-behavior-blog/issues/161)
   - Looks like this is an MPE request

## Configure the windows power saving settings
   - Settings/System/Power
      - Sleep: Never
      - Screen off: Never
   - Long term, we should configure wake-on-lan, such that we can let the computer go to sleep and wake it up remotely, and schedule wake up times

## Configure Input Director
   - Download input director [here](https://www.inputdirector.com/downloads.html)
   - Install, and run
   - On the client computers, click "security", then "Allow only these computer to take control"
      - Add the hostname (for example "W10DT714033") of all the director computers. 
      - The director computers are the computers with the USB keyboard plugged into it.
   - On the director computers, click "client systems", then "add", and enter the hostname of each client computer
   - Each director computer should be the client to the other director computers
   - organize the monitor layout on the director computers
   - If input director is giving notifications about clients being available, click the three dots in the upper right, and turn off all notifications from input director

## Look and feel
 - Set a desktop background that is gray, but identifies the computers/rigs (https://github.com/AllenNeuralDynamics/aind-behavior-blog/issues/117)
 - Right click on the toolbar, and turn off News, and other things
 - Organize the desktop such that the shortcuts and the cameras and GUI are organized by box
 - [example](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Desktop-Organization)

## Data Transfer
 - Acquired Data will be daily transferred from experimental PCs to VAST server (\\allen\aind\scratch\svc_aind_behavior_transfer\).
 - This function is done by a robocopy .cmd file located `Documents\DataTransferRobocopy`
 - Windows Task Scheduler is set to execute the above .cmd file at 23:59

## Fiber Photometry 
 - Not for every rig, for now 447-1(Green)-D, 447-2(Blue)-D, and 447-3(Red)-D; not tested by Alex
 - Install `FIP_DAQ_Control` [repository](https://github.com/AllenNeuralDynamics/FIP_DAQ_Control) 
   - Git clone the repo.
   - [ ] [Arduino IDE (1.8x)](https://www.arduino.cc/en/software)
        Access the webpage and navigate to "Legacy IDE (1.8.X)", and download the [installer for Win](https://downloads.arduino.cc/arduino-1.8.19-windows.exe?_gl=1*nmopw8*_ga*MTEzNjUxMTExMy4xNzAxMjA0OTQ5*_ga_NEXN8H46L5*MTcwMjUwNTE3MC4yLjAuMTcwMjUwNTE3MC4wLjAuMA..*_fplc*JTJGY0dFNW9lc3BpVlpGdHdyQ2xUeW5uTWV4bmdDZjNqclZHSVVKcXZ3TzJHY2p5bHkyRUxIJTJCNzlhOHJwaVZrUGEzSktpVmdTYTVTZ1d3eFh3UVE0NUJweXI0R1VxWU56cSUyQldPTDZkT1FEMyUyRlgxRVRVa290Q013VVJ6NmVhUEElM0QlM0Q.). Execute downloaded installer and follow the self-explanatory instructions. No need to change the save folder location from default (C/Program Files).

   - [ ] [TeensyDuino](https://www.pjrc.com/teensy/td_download.html) (Add-on for ArduinoIDE)
        Once Arduino IDE is installed, go to the Teensy webpage and download [Windows XP / 7 / 8 / 10 / 11 Installer](https://www.pjrc.com/teensy/td_158/TeensyduinoInstall.exe) under **Arduino 1.8.x Software Development** category.
        Execute downloaded installer and follow the self-explanatory instructions. The installer will automatically find the location where ArduinoIDE was installed (C/Program Files).

   - [ ] Once both are installed, open the ArduinoIDE software, go to Tools>Board and select Teensy4.1
   - [ ] go to Tools>Port and select the COMport(Teensy Ports) corresponding to the Teenst4.1. This COMport# should be added to the ForagingSettings file.
   - [ ] close the ArduinoIDE software, which will not be use for daily operation.

# Notes below here
- Create a windows image or docker file with the computer configurations
- discussion here: https://github.com/AllenNeuralDynamics/aind-behavior-blog/issues/115

