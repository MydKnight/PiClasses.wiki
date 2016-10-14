We need this to allow the HID to be avaialable for RFID readers. This is different than rc.local which runs programs before the keyboard system becomes available, and can cause problems with reading input. To get around this, we log in as a specific user and then run the program AFTER that user logs in.

#Create the user to run the program
First, create a new user to be the one that "runs" the app

    sudo adduser magiccastle

#SUDOERS
The default pi user on Raspbian is a sudoer. This gives the ability to run commands as root when preceded by sudo, and to switch to the root user with sudo su.

To add a new user to sudoers, type sudo visudo (from a sudoer user) and find the line root    ALL=(ALL:ALL) ALL, under the commented header # User privilege specification. Copy this line and switch from root to the username. To allow passwordless root access, change to NOPASSWD: ALL. The example below gives the user bob passwordless sudo access:

    # User privilege specification
    root  ALL=(ALL:ALL) ALL
    bob   ALL = NOPASSWD: ALL

Save and exit to apply the changes. Be careful, as it's possible to remove your own sudo rights by accident.

#Set that user to auto login
    sudo mkdir -pv /etc/systemd/system/getty@tty1.service.d
    sudo nano /etc/systemd/system/getty@tty1.service.d/autologin.conf

Edit the file autologin as follows:

    [Service]
    ExecStart=
    ExecStart=-/sbin/agetty --autologin magiccastle --noclear %I 38400 linux

#Run the Python Program
    sudo nano ~/.profile

    sudo python /home/pi/Python/<script>.py