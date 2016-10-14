We need this to allow the HID to be avaialable for RFID readers. This is different than rc.local which runs programs before the keyboard system becomes available, and can cause problems with reading input. To get around this, we log in as a specific user and then run the program AFTER that user logs in. Reference is here:

https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=7192

Steps are:

if you want to start a script off when your RPi boots up there are various ways but here is one that is very useful.
1) make sure your script runs [this is always useful  ;) ]
2) edit /etc/inittab with your favourite root mode editor [I use sudo vi /etc/inittab YMMV]
2a) find the line 
CODE: SELECT ALL
    1:2345:respawn:/sbin/getty 115200 tty1

and replace it with 

    1:2345:respawn:/bin/login -f USERNAME tty1 </dev/tty1 >/dev/tty1 2>&1

where USERNAME is the name of your login user

...what this does is an autologin on tty1 [the 1st terminal]

then edit .bashrc on that user
and right at the end put something like :-

    if [ $(tty) == /dev/tty1 ]; then
       ./script
    fi

where script is the script you want to run.

so what happens is when the RPi is booted the 1st terminal will run your script - other terminals will want a login and if you login with your normal user will not auto run your script
if your script exits then you will be left at a command prompt, if you exit it will run again