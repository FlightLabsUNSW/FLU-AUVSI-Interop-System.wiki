The Ground Station that will be used to communicate with the Interop System at the AUVSI SUAS competition in 2019 will use a predominately Windows based OS. A Virtual Machine will be used to run Ubuntu, which has some easy to access functionality that Windows makes more difficult. The following will outline all of the software requirements for the Windows OS and the VM.

# Windows 10 OS
This section outlines the required software on the base Windows OS, and how to set these programs up for use. Ideally, Windows PowerShell (and ISE) would be already installed, as well as Hyper-V. The Windows OS will be responsible for receiving the mission information from the Interop Server, receiving the objects and images from the UAV, sending the objects and images to the Interop Server, and sending the mission plan to the UAV.

### Mission Planner
Navigate to the following website, and click on the link to download the latest Mission Planner version:
[http://ardupilot.org/planner/docs/mission-planner-installation.html](http://ardupilot.org/planner/docs/mission-planner-installation.html) 

Run the .msi and ensure that all of the drivers have been correctly installed (if not, then run the installation again).
To test whether Mission Planner is working correctly, get a pair of 3DR radios (one connected to PC via USB and one to a powered PX4) or a PX4 (connected directly to the PC via USB) and connect using the buttons in the top right corner.

### Docker for Windows
Installing programs on Windows is extremely easy, just head to the link below, download the Stable version, and run the executable:
[https://hub.docker.com/editions/community/docker-ce-desktop-windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows)

I’d recommend using Windows PowerShell, and run the suggested code to get the version and send a ‘hello world’ string to verify that Docker is working properly. If you encounter any problems, there is a whole lot of documentation at the following link, or if all else fails, google the error!
[https://docs.docker.com/docker-for-windows/](https://docs.docker.com/docker-for-windows/)

### MAVProxy for Windows
Follow the setup instructions for Windows systems at the following link:
[http://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html](http://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html)

If not already installed, Python 2.7 will also be required for MAVProxy to function properly, and as such, the download link can be found at the following link:
[https://www.python.org/downloads/release/python-2715/](https://www.python.org/downloads/release/python-2715/)

Once running, enter the following couple of lines of code:

`cd C:\Program Files (x86)\MAVProxy`

`mavproxy.exe --console --map`


This will open up a console and map of MAVProxy, which will verify that the installation is running correctly. If there is no telemetry connected, it will still run, however nothing will show up.

# Ubuntu 18.04 Virtual Machine (VM)
This section outlines the software required for running a Virtual Machine on a Windows OS. This will allow for the flexibility of running Ubuntu and Windows functions simultaneously on a single device. Be aware that running both will be slower than using two separate devices, but will save significant space. At least 8GB of RAM and 256GB HDD are required - the more the better.

The Ubuntu VM will be responsible for transmitting the telemetry data from the UAV to the Ground Station software (i.e. Mission Planner), using Docker.

### Virtual Machine Setup (for Ubuntu 18.04) using Hyper-V
Follow the steps outlined in the following link:
[https://www.windowscentral.com/how-run-linux-distros-windows-10-using-hyper-v](https://www.windowscentral.com/how-run-linux-distros-windows-10-using-hyper-v)

It is recommended to use the minimum required RAM and HDD, to ensure the Windows system is not slowed too much. The Ubuntu Desktop Image can be downloaded at the following link (around 1.8 GB):
[http://releases.ubuntu.com/18.04/](http://releases.ubuntu.com/18.04/)

Once everything is installed and the VM has restarted, install any other apps (like Chromium) that may be useful before continuing onto the following steps.
### Docker for Linux
Open a terminal in the Ubuntu VM, and follow the steps outlined in the link below: (Follow the steps to install from the Ubuntu Repository!)
[https://linuxconfig.org/how-to-install-docker-on-ubuntu-18-04-bionic-beaver](https://linuxconfig.org/how-to-install-docker-on-ubuntu-18-04-bionic-beaver)

You may need to use ‘sudo docker’ and not just ‘docker’ to run docker commands - it is always easier to use sudo (basically runs it as an admin).
Use the ‘sudo docker --version’ command to verify that Docker has been installed correctly. After doing so, Docker can be used within any terminal.