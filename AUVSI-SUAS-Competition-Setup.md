This page details the setup of FLU's Interoperability System Setup at the AUVSI SUAS Competition and the checklists that should be completed prior to starting the mission. The checklists can be accessed at the following link:
[FLU Interop/GS Checklists](https://docs.google.com/document/d/1LDcemANtu9jkv6c03Dhw38yviZuSDLDrhT1IcyoNi-s/edit?usp=sharing)

## Pre-Setup
Before the competition, once arrived in the US, a full system test should be carried out to ensure that all features are working and nothing has been broken during the flight. It is recommended that two routers are taken with the team, to allow for any unexpected breakages as well as making the full test much easier.

Prior to the mission time (or testing), the following actions should be undertaken:
* Verify that all mission parameters are being displayed on Mission Planner
* Upload the geofence coordinates in Mission Planner
* Check that the interop judging server is running (except at competition, where it will always be running)
* Open a Command Window and type in the code in the InteropMAVProxy_dec18.ps1 script
* Open a PowerShell Terminal and type in the code for the InteropClient_dec18.ps1 script
* Open and run the Ubuntu VM
* Open a Terminal Window in the VM and run the first two lines of the InteropTelem_dec18.ps1 script

Do not run any lines of code as nothing will be connected/on prior to the setup time!!!

Before the competition flights, the judges will make the interop router/system available for connectivity testing. This should be done as soon as possible, with as little equipment as possible to be able to verify the system is sending and receiving information. Before competition flight/testing, be sure to:
1. Empty all archive/mission data files and folders.
1. Put a dummy json and jpg file in the Plane Data folder (**only for non-competition flights**).
1. Bring a copy of the checklist to run during the setup time.

The routers can then be connected and the system tested by running the appropriate scripts as mentioned above. The judging system should be pinged to ensure connectivity, and then files sent to verify the code is sending and receiving information correctly. This should only take 5-10 minutes if everything is set up prior to attending the station.

## Setup-Time
Once the setup time has begun, it is important to have the Interop System connected as quickly as possible. This will allow for enough time for mission planning activities, as well as any calibrations and briefings. The following tasks should be completed in the order as shown below:
1. Connect the routers and verify a stable connection (ping judging pc from team pc)
1. Verify that the UAV & UGV is on and radio is connected to the PC
1. Run the InteropMAVProxy_dec18.ps1 code
1. Run the InteropClient_dec18.ps1 code
1. Run the InteropTelem_dec18.ps1 code

Now that telemetry is being sent, and mission details have been received, all other tasks can be completed:
* Connect Mission Planner to the UAV through the given IP address
* Verify connection with the on-board computer
* Send the mission details to the planning software, which will plan the most efficient mission
* Verify the mission is correctly planned and does not go beyond the geofence
* Send the mission to the UAV through Mission Planner

## Flight
Throughout the flight, several different folders and parameters should be constantly monitored for activity to ensure all files are being sent correctly. These are outlined below:
* Plane data folder (where images and json files come in)
* PowerShell terminal (which is sending the files to the server)
* Mission Planner

There will also be one person who is responsible for the identification of the person in need of help, and the associated json file. Once completed, these files will be added into the Plane Data folder to be uploaded (this may change if we can accurately identify the person). 

## Post-Flight
After landing, all three terminals/windows open can be shut down (using Ctrl+C, and/or the exit command), and Mission Planner disconnected from MAVProxy and closed. The radio can now be disconnected from the PC, and the ethernet cable connecting the two routers disconnected also. This signifies the end of the mission.