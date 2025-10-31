wol.service
================

Prompt
-----

Write a single file and a readme.md for it.

I need the file to be able to use as a systemd startup file which will run this command as root

sudo ethtool -s enp33s0 wol g
name of the service wol.service
description Wake on Lan for this Machine

No parameters for the service

in the readme add instructions about how to place this file in the right location and then enabling it using systemctl to make it to work

---

This repository contains a simple systemd service unit that enables Wake-on-LAN (WOL) on this machine's network interface by running ethtool as root.

Files
-----
- `wol.service` — systemd unit file that runs `ethtool -s enp33s0 wol g` once at boot (and when manually started).

Notes about the unit
--------------------
- Description: "Wake on Lan for this Machine"
- The unit is a oneshot service (runs the command and exits) and is left in an active state via `RemainAfterExit=yes` so `systemctl status` shows it as enabled.
- It depends on `network-online.target` to ensure the interface is up before running.
- The unit runs as root by default (systemd services run as root unless `User=` is set).
- The command uses the absolute path `/usr/sbin/ethtool`. If `ethtool` is in a different location on your system, update the `ExecStart=` line accordingly. You can find the path with `which ethtool`.

Installation and enable instructions
-----------------------------------
Copy the unit file to the systemd system unit directory, reload systemd, enable the unit so it runs at boot, and start it now:

```bash
# as your regular user with sudo privileges (zsh / bash)
sudo cp wol.service /etc/systemd/system/wol.service
sudo systemctl daemon-reload
sudo systemctl enable wol.service
sudo systemctl start wol.service

# check that the service ran and is active/loaded
sudo systemctl status wol.service
```

Verify WOL setting
------------------
You can verify that Wake-on-LAN is enabled for the interface with:

```bash
sudo ethtool enp33s0
```

The output should include a line like:

```
Wake-on: g
```

If the interface name on your machine is not `enp33s0`, update `wol.service` to use the correct interface name (find interfaces with `ip link` or `ip addr`).

Security and permissions
------------------------
- The service runs the `ethtool` command as root so no `sudo` is required inside the unit file.
- Keep the unit file owned by root and readable by root only if you require stricter permissions:

```bash
sudo chown root:root /etc/systemd/system/wol.service
sudo chmod 644 /etc/systemd/system/wol.service
```

Troubleshooting
---------------
- If the service fails because the interface isn't present at the time the unit runs, consider using `After=network.target` or adding a small ExecStartPre script to wait for the interface to appear.
- If `ethtool` is not installed, install it using your distribution package manager, e.g. `sudo apt install ethtool` on Debian/Ubuntu.

That's it — once the unit is installed and enabled the machine will set Wake-on-LAN on boot.
