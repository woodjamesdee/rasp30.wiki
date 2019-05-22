# Important Links
* Original (Dr. Hasler's) rasp30 repository: https://github.com/jhasler/rasp30
* Our public rasp30 repository (contains the latest release of RASP tools): https://github.com/woodjamesdee/rasp30/tree/master
* Sub-team Google Slides (started Spring 2019): https://docs.google.com/presentation/d/18erOtnRpZaGndRFmO1g-nTfOHMmtY27fODMKH9BeRFw/edit?usp=sharing
* Rasp30 Explanation and Digestion: https://docs.google.com/document/d/1uA287dpRwnpFgl-Ayi2gJSDC9--Ki_cMUlbsUdkwz5w/edit?usp=sharing

# SSH Information
Login is performed using your Georgia Tech username and password. Note that when entering in passwords they do not appear as you are typing, but your keystrokes are being recorded. We use PuTTY (https://www.putty.org/).
* Login to the Rogues Gallery gateway machine: rg-login.<crnch domain name> 
* Raspberry Pi gateway to FPAA: rg-fpaa-host.<crnch domain name>
To run GUI applications remotely, instructions can be found here (uses X11 forwarding): https://uisapp2.iu.edu/confluence-prd/pages/viewpage.action?pageId=280461906

# Process to create a new Ubuntu 18.04 VM and u


#Process to update to Ubuntu 18.04 and Scilab v6.0.2
1. Installed 18.04 LTS and used `sudo apt install ubuntu-gnome-desktop` in order to get a GUI
2. Installed the following packages with `sudo apt install build-essential, default-jdk, libcanberra-gtk-module, libcanberra-gtk3-module`
4. Install Python 3 and pip3 (if not included) with `sudo apt install python3-pip`. Once complete install Python modules: paramiko and scp using `pip3 install paramiko` and `pip3 install scp`
5. Installed Scilab v6.0.2 by downloading it directly from the Scilab website (https://www.scilab.org/download/6.0.2) and installed like other tar.gz files in the home folder.
6. Clone the woodjamesdee/rasp30 repository into the home folder.
7. Launch the RASP Tools by navigating to /rasp30/scilab_config and launching startup (./startup).

# Process to create a new Ubuntu 18.04 VM and install dependencies
1. Create a new VDI image with VirtualBox. 10 GB disk size is recommended (with dynamic resizing) and 2 GB are recommended to run the VM.
2. Install Ubuntu 18.04 from a server instance.
3. Install the ubuntu GUI desktop `sudo apt install ubuntu-gnome-desktop`
4. Install dependencies for Scilab and RASP `sudo apt install build-essential default-jdk libcanberra-gtk-module libcanberra-gtk3-module`


# Changes made to the rasp30 repository
0. Create a clone of the original rasp30 repo and linked the RASP tools to the new one (woodjamesdee/rasp30).
1. Moved the external RASP_workspace folder into the repository.
2. Updated all hard-coded links to the workspace to now link to the new location inside the rasp30 folder.
3. Updated the version of scilab in the startup file from 5.4.1 to 6.0.2
4. Within the files called common_source.sce and common_drain.sce (located in rasp30/sci2blif/rasp_design_added_blocks) added lines to put the respective block into the variable pal1.
5. In the rasp_design.sce file, aside from changing the hard-coded paths as mentioned before, also changed the xcosPalAdd calls for pal1_1 and pal1_2, changed the category input to just ["FPAA"].
6. Changed path directories from being hard coded as '/home/ubuntu' to '~' (user's home directory) by cd'ing into rasp30 folder and running in terminal: `sudo find . -type f -exec sed -i 's/\/home\/ubuntu/~/g' {} +`
7. PARAMIKO and SCP PYTHON PACKAGE REQUIRED. Added "Export to FPAA" button. Pressing button opens terminal which asks for FPAA-PI login credentials. Entering valid credentials places zipped xcos file in "compressed_files" folder in directory of the pi. MUST BE ON GATECH VPN. Also altered GUI button positioning to make more flexible. Also changed color of Rasp Tools to make more visually-pleasing.
8. Update from Scilab 5.5.2 to 6.0.2 changes syntax of some items. io_info_rasp30.sce file was changed to access cells correctly. sci2blif.sce file altered to find length of blocks using `sum(size(fieldnames(scs_m.objs(i))))` instead of `length(scs_m.objs(i))`. Believed to be equivalent, but should be double checked.