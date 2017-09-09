This will be the landing page for the Magic Castle Code Bases. The Pi Classes Code base should be the baseline group of code that drives all specific gags. Additionally [[extra modules | Modules-Libraries-needed]] needed to enable gags will be documented here for future image creation

# Setup Tasks
1. Rename the hostname of the PI
2. Install Dataplicity
3. Make program auto start
4. Setup Initial State
    4.1. Configure Monitor Process.py to have the right key and config for the PI
    4.2. Set up bash script to find out process id and run Monitor Process.py (https://github.com/initialstate/pi-process-dashboard/wiki/Part-3.-Launch-a-Monitored-Process)
    4.3. Set up bash script to monitor for reboot and update Initial State and restart app/monitor


Setting Wifi up via command line: https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

If the volume on the pi is too low, run alsamixer from a command line and increase the volume fully. 

To see what python programs are running:
    
    pgrep -lf python

To add a cronjob to ensure the program is restarted if it crashes:

    sudo crontab -e
    */5 * * * * pgrep -f testing.py || nohup python /home/you/scripts/testing.py