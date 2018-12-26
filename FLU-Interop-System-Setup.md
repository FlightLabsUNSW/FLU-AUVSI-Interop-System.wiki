This page will detail the requirements to set up the router network, judging system, and team system for a full-scale test. There will be some slight changes when setting up at the competition - that will be detailed in another section.

## Setup of Routers/Network
For a full system test, two routers are required (at the competition you only need one). The judging computer is connected to the judges' router (using an IP address of 192.168.1.xxx). This router is connected to the team's router (using an IP address of 10.0.0.xxx), which then allows the team's computers to access the judging system.

To allow for the two routers to interact, and allow the sending and receiving of information, the team's router must be configured appropriately. 
1. Using the provided ethernet cable, connect one LAN port on the judges' router to the WAN/Internet port on the team's router. 
1. Connect to the team's router and log in using the admin username and password. Under the internet setup menu (or similar), ensure that there is no login required, and the IP addresses and DNS settings are obtained automatically. This will ensure the routers are connected.
1. The settings can be tested easily by connecting the judges' router to the internet. If a computer connected to the team's computer can also connect to the internet, then the system is set up correctly.

On a second Windows computer (judging computer), install Docker as per the instructions on the previous pages, and run the _InteropServer_dec18.ps1_ file in a PowerShell terminal. Take note of the local IP address (e.g. 192.168.1.17) and the chosen port in the script (8000).

Once this is up and running, attempt to connect from both the team and judging computers to the judging server (192.168.1.17:8000). If a login page is presented, then everything is working correctly. Now, the rest of the code can be run to allow for full interaction with the judging system.

## Setup of Code & Telemetry
Now that all of the appropriate software has been installed, it is time to start up everything to allow a full system test. 
1. Power up your Windows machine, and go into Hyper-V Manager and start the Ubuntu VM (there should also be a second VM which is Docker for Windows). 
1. Connect the MAVLink Radio through one of the USB ports on the Windows machine, and check the COM Port being used (generally COM3).
1. Open a Command Window (as an Administrator), and run the _InteropMAVProxy_dec18.ps1_ code, ensuring the COM port is correctly defined. The two IP addresses should be one local (i.e. of the computer), and one of the VM (check the wifi settings in the VM), both with a port of 14550. DO NOT CLOSE THIS WINDOW UNTIL THE MISSION IS COMPLETED.
1. Open a Powershell terminal, and run the _InteropClient_dec18.ps1_ file. Double check the folder directories, URLs, username/password, and the loop time period (this may change in future revisions). DO NOT CLOSE THIS WINDOW UNTIL THE MISSION IS COMPLETED.
1. In the VM, open up a Terminal, and run in the first two lines of code in the _InteropTelem_dec18.ps1_ file. Type in the third line and run it, being sure that the IP addresses and usernames are changed for the system being used. DO NOT CLOSE THIS WINDOW UNTIL THE MISSION IS COMPLETED.

With all of these terminals running, if any .jpg or .json files are added to the folder, they will be uploaded - one every few seconds. With the UAV powered on, telemetry will be sent continuously to the Interop System (have to check frequency that is being uploaded). Finally, telemetry will be sent to the Mission Planner, and missions can be uploaded through Mission Planner/MAVProxy.