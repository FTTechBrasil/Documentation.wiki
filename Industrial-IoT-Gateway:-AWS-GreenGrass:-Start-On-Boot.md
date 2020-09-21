# Enable GreenGrass to start on boot
To enable the [GreenGrass](https://aws.amazon.com/pt/greengrass/) to star on boot follow these steps.

1. Create a file `greengrass.service` with the content [here](https://docs.aws.amazon.com/greengrass/latest/developerguide/gg-core.html#start-on-boot).
```
[Unit]
Description=Greengrass Daemon

[Service]
Type=forking
PIDFile=/var/run/greengrassd.pid
Restart=on-failure
ExecStart=/greengrass/ggc/core/greengrassd start
ExecReload=/greengrass/ggc/core/greengrassd restart
ExecStop=/greengrass/ggc/core/greengrassd stop

[Install]
WantedBy=multi-user.target
```

2. Copy your file to `/etc/systemd/system` as root.
```
sudo cp greengrass.service /etc/systemd/system/greengrass.service
```

3. Once this has been copied, you can attempt to start/stop the service using the following commands:
```
sudo systemctl start greengrass.service
sudo systemctl stop greengrass.service
```

4. When you are happy that this starts and stops your app, you can have it **start automatically on reboot** by using this command:
```
sudo systemctl enable greengrass.service
```

5. Using your device terminal, ensure that the `useSystemd` is set to yes on the `config.json` file.
```
cat /greengrass-root/config/config.json
```

6. After rebooting your device, check if greengrass is running as root.
```
ps aux | grep -E 'greengrass.*daemon'
```
If the output contains a root entry for `/greengrass/ggc/packages/1.10.1/bin/daemon`, then the daemon is running.

# References
* [Configure the init system to start the Greengrass daemon](https://docs.aws.amazon.com/greengrass/latest/developerguide/gg-core.html#start-on-boot)
* [AWS IoT Greengrass core configuration file](https://docs.aws.amazon.com/greengrass/latest/developerguide/gg-core.html)
* [Raspberry systemd](https://www.raspberrypi.org/documentation/linux/usage/systemd.md)