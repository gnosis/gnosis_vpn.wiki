# How do I install Gnosis VPN on Debian?

- download latest `gnosisvpn_<version>_amd64.deb` package from [releases](https://github.com/gnosis/gnosis_vpn/releases/latest)
- in a terminal follow these steps

```bash
# assuming download to default location
$ cd ~/Downloads
# replace <version> with actual version
$ sudo apt install ./gnosisvpn_<version>_amd64.deb
```

# How do I uninstall Gnosis VPN on Debian?

This step is mandatory when installing a newer version of Gnosis VPN. 
The older version should be first uninstalled.

- in a terminal run `sudo bash -c /var/lib/gnosisvpn/uninstall.sh`

# How do I restart Gnosis VPN client service on Debian?

- in a terminal run `sudo systemctl restart gnosisvpn.service`