# **Service**

***

This is just a convenience method for dumping out the amdfan.service that would get installed if you used a package manager to install amdfan. Useful if you installed the module via pip, pipenv or poetry.

Running `amdfan --service` will output the following block to STDOUT.

```
[Unit]
Description=amdfan controller

[Service]
ExecStart=/usr/bin/amdfan --daemon
Restart=always

[Install]
WantedBy=multi-user.target
```

***
##  **Installing the systemd service from aur**

_**If you installed via the AUR**_, the service is already installed, and you just need to start/enable it. If you installed via pip/pipenv or poetry, you can generate your systemd service file with the following command.

`amdfan --service > amdfan.service && sudo mv amdfan.service /usr/lib/systemd/system/`

## Starting the systemd service

To run the service, you can run the following commands to start/enable the service.

```
sudo systemctl start amdfan
sudo systemctl enable amdfan
```

After you've started it, you may want to edit the settings found in /etc/amdfan.yml. Once your happy with those, you can restart amdfan with the following command.

`sudo systemctl restart amdfan`