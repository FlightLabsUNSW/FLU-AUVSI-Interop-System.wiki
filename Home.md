Welcome to the FLU AUVSI Interop System 2019 guide. This guide will step through the software installation, explanation of the provided code, and how the system will be set up for the competition. To begin, **read the following sections**, and then proceed to the [Ground Station Software Setup](https://github.com/FlightLabsUNSW/FLU-AUVSI-Interop-System/wiki/Ground-Station-Software-Setup) page.

## AUVSI SUAS Interoperability System
The AUVSI SUAS Interoperability (Interop) System consists of two main parts: 
1. The user-side client, which allows for the sending and receiving of information from the Interop System
1. The admin dashboard, which plans the competition mission, receives and reviews the objects and images, as well as the telemetry data sent from the team.

For the competition, we will not have access to the admin dashboard, and so any testing we do should be done using that premise. The competition also provides a github and docker repository, the latter of which is predominately used (both are identical). The github repository can be accessed at the following link [https://github.com/auvsi-suas/interop](https://github.com/auvsi-suas/interop).

## FLU Interop System Summary
* Computer/Laptop running Windows with a Virtual Machine (VM) running Ubuntu to access some functions that are harder/messy to do on Windows
* The computer will be connected to the team's router (using a static IP)
* The 3DR Radio will also be connected to the compter, allowing for easy connection to the UAV/Antenna Tracker
* The VM will split the telemetry stream and send it to multiple locations (judges, local Mission Planner, external laptop, etc.) while the UAV is powered
* The Windows OS will have multiple functions:
  * Receive the mission details from the server, and use these details to plan the most efficient mission
  * Send the mission plan to the UAV through Mission Planner
  * Receive images and object files (already processed) from the UAV and forward them to the judges, a local folder (extra backup), and a USB
  * Receive non-processed, geotagged images of the 'person in need of rescue', and allow someone to locally process those images (these files then need to be copied into the upload folder on the local HD)
  * Display all the required mission details and flight parameters as required by the judges
* Once running, no aspects of the system will need to be touched until shutting down the system at the end of the mission time