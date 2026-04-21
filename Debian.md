# How do I install Gnosis VPN on Debian?

- download latest `gnosisvpn_amd64.deb` package from [releases](https://github.com/gnosis/gnosis_vpn/releases/latest)
- then run the installation procedure
- in a terminal these steps look as follows:

```bash
# assuming download to default location, replace <arch> placeholder. Run installation procedure.
$ sudo apt install ~/Downloads/gnosisvpn_<arch>.deb
```

# How do I uninstall Gnosis VPN on Debian?

This step is mandatory when installing a newer version of Gnosis VPN. 
The older version should be first uninstalled.

- in a terminal run `sudo apt remove gnosisvpn`

# How do I restart Gnosis VPN client service on Debian?

- in a terminal run `sudo systemctl restart gnosisvpn.service`