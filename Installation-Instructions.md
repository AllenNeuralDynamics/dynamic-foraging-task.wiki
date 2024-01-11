### Clone repository onto your computer
  - Open GitHub Desktop, click clone from URL
  - URL: `https://github.com/AllenNeuralDynamics/dynamic-foraging-task.git`
  - installation directory should be `C:\Users\svc_aind_behavior\Documents\GitHub\`
  - NOTE: Temporary instructions, switch to branch `production_testing`

### Install Bonsai on your computer
  - In a file window, open `C:\Users\svc_aind_behavior\Documents\GitHub\dynamic-foraging-task\bonsai`
  - Click on `setup.cmd`

### Update the firmware of the Harp Behavior Board
  - following the instructions [here](https://harp-tech.org/articles/firmware.html).
  - This step is only needed for new Harp Boards

### Create a `conda` environment, with python version 3.8
  - install `conda` [instructions here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/windows.html)
  - Add conda to the path variable
    - [instructions from here](https://stackoverflow.com/questions/44515769/conda-is-not-recognized-as-internal-or-external-command)
    - Open Advanced System Settings
    - Click on "Environment Variables", then "Edit Path", then add the following paths:
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3\Scripts
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3\Library\bin
      - C:\Users\svc_aind_behavior\AppData\Local\miniconda3\condabin
  - Restart the computer
  - Open `miniconda3 prompt`, and type `conda init`. Close, and reopen the prompt
  - Create an environment: `conda create -n Foraging python=3.8`

### Use pip to install
  - Open `miniconda3 prompt`
  - Activate the environment: `conda activate Foraging`
  - change to the directory: `C:\Users\svc_aind_behavior\Documents\GitHub\dynamic-foraging-task` 
  - run `pip install -e .`
  - This should install all the required python packages. 

### Copy the Settings for each box
- NOTE: There is an outstanding [issue](https://github.com/AllenNeuralDynamics/dynamic-foraging-task/issues/147), so just copy 1 and 2 for every computer
- NOTE: Double check you are on branch `production_testing` on Github Desktop
- Copy `dynamic-foraging-task/src/setting_templates/Settings_box<box num>.csv` to `Users\svc_aind_behavior\Documents\ForagingSettings`
  - Copy `<box num>` 1-4 depending on the computer
  - Configure the Behavior/Soundcard COM ports for each computer
     - Unplug the USB cables for the Behavior and Soundcard boards for one of the two behavior boxes connected to each computer.
     - In a file browser, navigate to `C:\Users\svc_aind_behavior\Documents\GitHub\dynamic-foraging-task\bonsai`
     - Click on `Bonsai`, then `New Project`
     - In the Toolbox window type `Device (Harp)`
     - Select the Node, then in the properties window, iterate through the COM Ports and look in the console window, which will tell you which board is connected to which COM port.
     - Plug in the other behavior box's boards and repeat the steps. 
  - The BonsaiOsc ports are determined by the box number, and should not be modified. 

### Set up the desktop shortcuts
- Copy `dynamic-foraging-task\src\desktop_shortcuts\Foraging<box num>.bat` to the Desktop
- Copy `<box num>` 1-4 depending on the computer

### Configure `ForagingSettings.json`
- Make a folder `Users\svc_aind_behavior\Documents\ForagingSettings`
- Copy the template from `dynamic-foraging-task\src\setting_templates\ForagingSettings.json` to `Users\svc_aind_behavior\Documents\ForagingSettings\ForagingSettings.json`
  - You should not have to modify these settings:
    - "bonsai_path":"C:\\Users\\svc_aind_behavior\\Documents\\Github\\dynamic-foraging-task\\bonsai\\Bonsai.exe",
    - "bonsaiworkflow_path":"C:\\Users\\svc_aind_behavior\\Documents\\Github\\dynamic-foraging-task\\src\\workflows\\foraging.bonsai"
    - "default_saveFolder": "C:\\Documents\\"
    - "temporary_video_folder":"C:\\Users\\svc_aind_behavior\\Documents\\temporaryvideo\\",
    - "show_log_info_in_console":false (only used for debugging)
  - This field is mandatory and must be configured for each computer:
    - "current_box": For example "Tower_EphysRig3", "Blue"
  - These settings need to be configured for each computer:
    - "Teensy_COM": For example "COM10",
        - This is only for fiber-photometry  
        - Follow instructions on the [wiki](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Computer-Configuration) to install Arduino IDE (1.8x) and TeensyDuino
        - Once both are installed open ArduinoIDE, go to Tools>Port, select COMport cooresponding to Teensy4.1, and this value to the ForagingSettings.json
    - "newscale_serial_num_tower1": For example 46103
    - "newscale_serial_num_tower2": For example 46104
    - "newscale_serial_num_tower3": For example 46105
    - "newscale_serial_num_tower4": For example 46106
        - Determine the serial numbers of the Newscale Stages
            - Unplug the stages for one of the two boxes
            - Open Miniconda Prompt
            - type `conda activate Foraging`
            - navigate to `dynamic-foraging-task/src/foraging)gui`
            - `python`
            - `from MyFunctions import NewScaleSerialY `
            - `serial_num = NewScaleSerialY.get_instances()[0]`
        - Edit `ForagingSettings.json` to add a line `"newscale_port_tower1":<serial number for rig 1>`
   - Create shortcut to the camera workflows 
- Create a log file folder at `~\Documents\foraging_gui_logs`

#### To launch the software:
- Run `foraging.bonsai` in `dynamic-foraging-task\src\workflows` to start Bonsai.
- Activate the `conda` environment created above
- Run `python dynamic-foraging-task\src\foraging_gui\Foraging.py` to start the GUI.
- The GUI will leave a log file at `~\Documents\foraging_gui_logs\` named by the tower and date/time. 

#### Automatic Updates
To configure automatic updates consistent with the [update protocol](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Software-Update-Procedures),please use TaskScheduler to automatically run three batch files at specified times of the week ([instructions](https://github.com/AllenNeuralDynamics/aind-behavior-blog/wiki/Configure-Automatic-Updates))
- On every computer:
   - `\src\foraging_gui\update_from_github_to_main.bat` everyday at 6am
- On the testing computer:
   - `\src\foraging_gui\update_from_github_to_production_testing.bat` every monday at 6am
   - `\src\foraging_gui\check_github_status.bat` every tuesday at 6am
   - `\src\foraging_gui\update_from_github_to_main.bat` every W,Th,F,S,Su at 6am
- These batch files will leave a log file at `~\Documents\foraging_gui_logs\github_log.txt`
