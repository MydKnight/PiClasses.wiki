# Info Beamer
To prepare the PI for info-beamer, you will first want to set the GPU memory to 192. On a current build of raspbian, this can be done from the pi configuration utility in xwindows. Just increase it from 64 to 192

After that, download the tarball for info-beamer. Often easiest done in xwin so you dont have to wget the long-ass name, but whatever spins your nipples.

After installing the app, go to the command line and do apt-get update to get up to date. 

Then get the dependencies:

    apt-get install libevent-2.0-5 libavformat56 libpng12-0 libfreetype6 libavresample2

# MySQL for Python
    sudo apt-get install python-mysqldb

# MP3 Player
    sudo apt-get install alsa-utils
    sudo apt-get install mpg321
    sudo apt-get install lame
If there is an error about Unknown PCM cards.pcm.front then do the following:

Edit the file /usr/share/alsa/alsa.conf:

    sudo nano /usr/share/alsa/alsa.conf
    change the line “pcm.front cards.pcm.front” to “pcm.front cards.pcm.default”

# Other Modules needed
USB Auto Mount

    sudo apt-get install usbmount
    sudo apt-get install python-yaml