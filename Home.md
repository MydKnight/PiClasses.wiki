This will be the landing page for the Magic Castle Code Bases. The Pi Classes Code base should be the baseline group of code that drives all specific gags. Additionally [[extra modules | Modules-Libraries-needed]] needed to enable gags will be documented here for future image creation

# Setup Tasks
1. Rename the hostname of the PI
2. Install Dataplicity
3. Make program auto start

Setting Wifi up via command line: https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

If the volume on the pi is too low, run alsamixer from a command line and increase the volume fully. 

To see what python programs are running:
    
    pgrep -lf python

To add a cronjob to ensure the program is restarted if it crashes:

    sudo crontab -e
    */5 * * * * pgrep -f testing.py || nohup python /home/you/scripts/testing.py