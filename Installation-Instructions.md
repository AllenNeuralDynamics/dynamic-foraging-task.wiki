# this information has been moved [here](https://github.com/AllenNeuralDynamics/aind-behavior-blog/blob/main/docs/dynamic-foraging/software.md#install-dynamic-foraging-task-repository), please make updates to that documentation.
## Clone repository onto your computer
  - Open GitHub Desktop, click clone from URL
  - URL: `https://github.com/AllenNeuralDynamics/dynamic-foraging-task.git`
  - installation directory should be `C:\Users\svc_aind_behavior\Documents\GitHub\`

## Configure Automatic Updates

  - Follow the steps to [Configure Automatic Updates](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Configure-Automatic-Updates).

## Install Bonsai on your computer
  - In a file window, open `C:\Users\svc_aind_behavior\Documents\GitHub\dynamic-foraging-task\bonsai`
  - Click on `setup.cmd`

## Update Harp board firmware:
- Skip this step unless you know what you are doing
### Update the firmware of the Harp Behavior Board
  - following the instructions [here](https://harp-tech.org/articles/firmware.html).

### Setting up the Harp Soundcard and uploading the GoCue soundwaveform
  - follow the instruction [here](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Setting-up-Harp-sound%E2%80%90card-(replacing-the-GUI))

### Update the firmware of the Harp Sound Board
  - following the instructions [here](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/files/15241153/Update.sound.card.firmware.v1.1.pdf).
  - firmware is stored in \\allen\aind\scratch\Xinxin\SoundcardFirmware.

## Create a `conda` environment, with python version 3.11
  - install `conda` [instructions here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/windows.html)
  - Add conda to the path variable
    - [instructions from here](https://stackoverflow.com/questions/44515769/conda-is-not-recognized-as-internal-or-external-command)
    - Open Advanced System Settings
    - Click on "Environment Variables", then "Edit Path" (user not system), then add the following paths:
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3\Scripts
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3\Library\bin
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3\condabin
    - If you see an entry for `AppData\Local\Microsoft\WindowsApps` move this path entry to the bottom
  - Open `miniconda3 prompt` (`Anaconda Prompt`), and type `conda init`. Close, and reopen the prompt
  - Create an environment: `conda create -n Foraging python=3.11`

## Use pip to install
  - Open `miniconda3 prompt`
  - Activate the environment: `conda activate Foraging`
  - change to the directory: `C:\Users\svc_aind_behavior\Documents\GitHub\dynamic-foraging-task` 
  - run `pip install -e .`
  - This should install all the required python packages. 
  - If you encounter errors in dependency or finding repositories, see [here](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/wiki/Installation-Instructions#conda-installation-of-the-repository-fails-eg-errors-about-incompatible-packages) 

## Set up the desktop shortcuts
- Copy `dynamic-foraging-task\src\desktop_shortcuts\Box<box num>.bat` to the Desktop
- Copy `<box num>` A-D depending on the computer
- Repeat for `Box<box num> with console.bat`

## Configure `ForagingSettings.json`
- Make a folder `C:\Users\svc_aind_behavior\Documents\ForagingSettings\`
- Make a second folder `C:\behavior_data\`
- Copy the template from `dynamic-foraging-task\src\setting_templates\ForagingSettings.json` to `Users\svc_aind_behavior\Documents\ForagingSettings\ForagingSettings.json`
  - You should not have to modify these settings:
    - "bonsai_path":"C:\\Users\\svc_aind_behavior\\Documents\\Github\\dynamic-foraging-task\\bonsai\\Bonsai.exe",
    - "bonsaiworkflow_path":"C:\\Users\\svc_aind_behavior\\Documents\\Github\\dynamic-foraging-task\\src\\workflows\\foraging.bonsai"
    - "default_saveFolder": "C:\\behavior_data\\"
    - "temporary_video_folder":"C:\\Users\\svc_aind_behavior\\Documents\\temporaryvideo\\",
    - "show_log_info_in_console":false (only used for debugging)
  - This field is mandatory and must be configured for each computer:
    - "current_box": For example "447-1". For computers in 446/447, use "447-<tower_number>", for example: , "447-1"
  - These settings need to be configured for each computer:
    - "Teensy_COM": For example "COM10",
        - This is only for fiber-photometry  
        - Follow instructions on the [wiki](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Computer-Configuration) to install Arduino IDE (1.8x) and TeensyDuino
        - Once both are installed open ArduinoIDE, go to Tools>Port, select COMport cooresponding to Teensy4.1, and this value to the ForagingSettings.json
    - "FIP_workflow_path":
        - This is only for fiber-photometry
        - A string path to the `ThorFIP.bonsai` workflow in the `FIP_DAQ_control` repo
    - "newscale_serial_num_box1": For example 46103
    - "newscale_serial_num_box2": For example 46104
    - "newscale_serial_num_box3": For example 46105
    - "newscale_serial_num_box4": For example 46106
        - Determine the serial numbers of the Newscale Stages
            - Unplug the stages for one of the two boxes
            - Open Miniconda Prompt
            - type `conda activate Foraging`
            - navigate to `dynamic-foraging-task/src/foraging)gui`
            - `python`
            - `from MyFunctions import NewScaleSerialY `
            - `serial_num = NewScaleSerialY.get_instances()[0]`
        - Edit `ForagingSettings.json` to add a line `"newscale_serial_num_box1":<serial number for rig 1>`
            - (A,B,C,D maps to 1,2,3,4)

## Copy the Settings for each box
- Copy `dynamic-foraging-task/src/setting_templates/Settings_box<box num>.csv` to `Users\svc_aind_behavior\Documents\ForagingSettings`
  - Copy `<box num>` 1-4 depending on the computer (A,B,C,D maps to 1,2,3,4)
  - Configure the Behavior/Soundcard COM ports for each computer ([instruction to find COM ports](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/wiki/Find-the-COM-port-and-camera-serial-number)). 
     - Note: if your computer is running multiple behavior boxes (447), then you can unplug the USB cables for the Behavior and Soundcard boards for one of the two behavior boxes connected to each computer. 
     - In a file browser, navigate to `C:\Users\svc_aind_behavior\Documents\GitHub\dynamic-foraging-task\bonsai`
     - Click on `Bonsai`, then `New Project`
     - In the Toolbox window type `Device (Harp)`
     - Select the Node, then in the side tab in the main editor, iterate through the COM Ports and look in the console window, which will tell you which board is connected to which COM port. 



  - The BonsaiOsc ports are determined by the box number, and should not be modified. 
  - `AINDLickDetector`: use `1` if using the AIND Lickity Split detector, `0` otherwise
    - If using the AIND lick detector, then you need to set the following fields:
    - `LeftLickDetector`: COM port for the left lick detector
    - `RightLickDetector`: COM port for the right lick detector
  - `HighSpeedCamera`: use `0` if not using high speed cameras, `1` otherwise
    - The following settings are only relevant if `HighSpeedCamera` is enabled:
    - `HasSideCameraLeft`: use `0` if not using a high speed left camera, `1` otherwise
    - `HasSideCameraRight`: use `0` if not using high speed right camera, `1` otherwise
    - `HasBodyCamera`: use `0` if not using high speed body camera, `1` otherwise
    - `HasBottomCamera`: use `0` if not using high speed bottom camera, `1` otherwise
    - `SideCameraLeft`: serial number for high speed left side camera ([instruction to find serial number](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/wiki/Find-the-COM-port-and-camera-serial-number))
    - `SideCameraRight`: serial number for high speed right side camera
    - `BodyCamera`: serial number for high speed body camera
    - `BottomCamera`: serial number for high speed bottom camera
    - `codec` The codec for high speed camera encoding

## Create the log file folder
- Create a log file folder at `Users\svc_aind_behavior\Documents\foraging_gui_logs`

## AIND Stage widget
- SIPE will install the AIND stage controller if that is being used
- The following environment variables need to be configured:
    - STAGE_UI_VERSION=widget
    - PIP_EXTRA_INDEX_URL=http://eng-tools:3141/aibs/packages
    - PIP_TRUSTED_HOST=eng-tools

## Add desktop links for switching branches
- Create two desktop shortcuts that switch git branches and rebuild the conda environment
- Right click on the desktop, create new shortcut
- `Users\<username>\Documents\Github\dynamic-foraging-task\src\update_scripts\update_from_github_to_main.bat`, name it "Switch to main"
- `Users\<username>\Documents\Github\dynamic-foraging-task\src\update_scripts\update_from_github_to_production_testing.bat`, name it "Switch to testing"

## Copy AWS Credentials
 - Copy AWS credentials file from an existing rig, stored in `C:\\Users\svc_aind_behavior\.aws\`
 - Edit [rig_mapper.json](https://github.com/AllenNeuralDynamics/aind-foraging-behavior-bonsai-trigger-pipeline/blob/4293c41fbbad31f9953bca7f86f685a681267abf/code/util_upload_nwb_to_s3/rig_mapper.json)

## Attempt to run the GUI
- Click on the "BoxX.bat" you added to the desktop. The gui should initialize. If it does not, see the trouble shooting steps below.
- Press the start button to start the task. There should be audible 'beeps' as the sound cue plays for each trial. Confirm that the task runs for several trials. 

## Set up the AutoTrain system
As of 11/27/2024, the AutoTrain system relies on Han's temporary pipeline. See [instructions here](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Computer-Configuration#data-transfer-hans-temporary-pipeline).

# Trouble shooting

### Errors about pydantic 
- Pydantic 2.11 created issues during one install. You may need to run `pip install pydantic==2.10.6` within an active Foraging conda environment. This seems to appear on most new builds as of 11/26/2025. 

### "Instance property BufferSize is not defined for type Bonsai.DAQmx.TriggeredAnalogOutput"
Make sure the NIDaq software is installed

### conda installation of the repository fails (e.g. errors about incompatible packages.)
- Open Advanced System Settings
- Click on "Environment Variables"
- Under `System Variables`, delete any entries for `PIP_INDEX_URL` and `PIP_TRUSTED_HOST`

### Errors about git
- Note: Git errors can be sneaky, because they sometimes masquerade as python errors. For example: 
![image](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/assets/4682638/c25fbc42-4739-4c76-ad3b-1a628f4d8866)

    is just a git error, NOT problem with the Foraging python code.
- Ensure git is up to date and that you are using a standalone git install, not something installed by another program (usually 'cmder').
    -to check the git version, type `git --version` in the command prompt
        - if its less than `2.30`, install a new version of git (see below).
    - type `where git` into a command line to see where git is installed. If there is more than one version of git and/or the git path includes cmder, then uninstall cmder:
        - if needed uninstall `cmder`. 'cmder' is not registered by "Add/remove programs." To remove, you will need to delete it from 'C:/Program Files/' AND THEN THE RECYCLING BIN. It is going to ask you for admin privileges to do this, and it's easier if you select "Do this for all current files."  Once it is gone, install a new version of git.

    ![image](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/assets/4682638/171126c2-2c93-4d00-869c-26330b742efa)

- TO INSTALL GIT: (re) install git:
    - If you have not already installed the Github Desktop gui, a "good" version of git will install automatically when you do. See: https://github.com/git-guides/install-git#install-git-on-windows
    - If you already did the above step, reinstalling the Desktop gui WILL NOT install git. You need to do this yourself. A link to download is here. Accept all defaults, excepting the note in the next bullet.: https://gitforwindows.org/, with more detailed instructions here if you have problems: https://github.com/git-guides/install-git#install-git-on-windows. 
    - NOTE: all of the default settings work here, EXCEPT that you likely [already went to the trouble of installing OpenSSH](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Computer-Configuration#install-openssh-server). You can therefore select the "external OpenSSH" option.
![image](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/assets/4682638/a28b1036-e54e-40d5-9317-a10cf4136ac9)

- I think I got everything under control, how do I check if it is right?
    - typing `where git` into a command prompt should now point you to one and only one version of git in a stand alone program folder, e.g.:
 
    ![image](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/assets/4682638/7bada6fe-8107-497c-b71f-d62bd6f99963)

### Errors about missing python packages.
- Try repeating the `pip install -e .` step in the dynamic-foraging-gui. This can happen if, for example, someone has changed pushed changes that change dependencies since you last ran this command.

### PowerShell has a warning about scripts
- redo the "Allow scripts to run in PowerShell" step. Remember to run as admin, and to respond to the prompts.

### Bonsai and/or the GUI complain about cameras or COM ports not existing or having the wrong ID.
- Check the Settings for the box .json in the Foraging Settings folder. Something here is probably set wrong for this computer.

### Trials stall after the first trial
Make sure the firmware on the harp boards is up to date, and that you have the [and that you have the driver installed for the computer](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Setting-up-Harp-sound%E2%80%90card-(replacing-the-GUI))