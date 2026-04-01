# How do I install Gnosis VPN on Debian?

- download latest `gnosisvpn_<version>_amd64.deb` package from [releases](https://github.com/gnosis/gnosis_vpn/releases/latest)
- move the debian package to `/tmp` folder to follow ease apt access
- then run the installation procedure
- in a terminal these steps look as follows:

```bash
# assuming download to default location, move to tmp, replace <version> and <arch> placeholders
$ cp ~/Downloads/gnosisvpn_<version>_<arch>.deb /tmp/
# run installation procedure including dependency resolution
$ sudo apt install /tmp/gnosisvpn_<version>_<arch>.deb
```

# How do I uninstall Gnosis VPN on Debian?

This step is mandatory when installing a newer version of Gnosis VPN. 
The older version should be first uninstalled.

- in a terminal run `sudo apt remove gnosisvpn`

# How do I restart Gnosis VPN client service on Debian?

- in a terminal run `sudo systemctl restart gnosisvpn.service`