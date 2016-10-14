This allows us to have background processes for things like heartbeat logging run on bootup and restart if they somehow fail Here are the steps.

1 Create a python script you want to daemonize

2 Create  your daemon

    cd /lib/systemd/system/
    sudo nano <name>.service

3 Define the service

    [Unit]
    Description=Hello World
    After=multi-user.target
 
    [Service]
    Type=simple
    ExecStart=/usr/bin/python /home/pi/Python/<script name>.py
    Restart=on-abort
 
    [Install]
    WantedBy=multi-user.target

4 Add it to the services and activate it

    sudo chmod 644 /lib/systemd/system/<name>.service
    chmod +x /home/pi/<script name>.py 
    sudo systemctl daemon-reload
    sudo systemctl enable hello.service
    sudo systemctl start hello.service

Reference: http://www.diegoacuna.me/how-to-run-a-script-as-a-service-in-raspberry-pi-raspbian-jessie/