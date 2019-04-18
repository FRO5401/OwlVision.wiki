Welcome to the OwlVision wiki!

# Install Guide

### Prerequisites
1. [Latest version of the OwlVision image]()
2. [GStreamer Launcher]()
3. [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/files/latest/download)
4. [GStreamer 64bit](https://gstreamer.freedesktop.org/data/pkg/windows/1.10.4/gstreamer-1.0-x86_64-1.10.4.msi) or [32bit](https://gstreamer.freedesktop.org/data/pkg/windows/1.10.4/gstreamer-1.0-x86-1.10.4.msi)

### Flashing the Image
1. Install Win32DiskImager
2. Select the OwlVision Image
3. Ensure the correct drive letter is chosen for your SD card **THIS WILL FORMAT THE DRIVE. MAKE SURE THIS IS CORRECT**
4. Write the image

### Preparing the Driver Station
1. Download the GStreamer Launcher to the desktop
2. Install GStreamer and ensure all features will be installed. Install it to the C:\gstreamer folder

![GStreamer Installation](https://i.ibb.co/YtJp7cH/msiexec-2019-04-17-19-36-25.png)

3. [Following this guide](https://pureinfotech.com/set-static-ip-address-windows-10/), set a Static IP address on the Driver Station. The IP convection is 10.TE.AM.X, Replacing TEAM with your team number. We recommend using a .5 address for the Driver Station. For our team, this results in an IP of 10.54.01.5. The subnet mask is 255.0.0.0, and the Default Gateway and DNS servers are empty.

### Configuring the Image
1. Find the IP address of the Pi. You can either use a program like [Advanced IP Scanner](https://www.advanced-ip-scanner.com), or connect the Pi to a display, it will print the IP to the screen
2. Browse to the IP of the Pi in your browser. Togggle the Pi to Writable by clicking the button at the top of the page.
3. Configure the Pi with a static IP in the "Network Settings" section of the Web Interface. The IP convection is 10.TE.AM.X, Replacing TEAM with your team number. We recommend using a .10 address for the Pi. For our team, this results in an IP of 10.54.01.10. The subnet mask is 255.255.255.0, the Default Gateway is 10.54.1.1, and the DNs server is 10.54.1.1.
4. On the Application section of the Web interface, change the Application to GStreamer. Four new options will appear:
* Driver Station IP Address: Set this to the Static IP of the Driver Station set earlier
* Video Width: Width of the Video Stream. We recommend 1920.
* Video Height: Height of the Video Stream. We recommend 1080.
* Video Framerate: Framerate of the Video Stream. We recommend 30.
5. Save the settings and click the "Read-Only" button at the top of the page.

The setup and installation process is now complete. To view the video stream, launch the GStreamer launcher batch file.