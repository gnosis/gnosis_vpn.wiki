# How do I install Gnosis VPN on macOS?

- download latest `GnosisVPN-Installer.pkg` from [releases](https://github.com/gnosis/gnosis_vpn/releases/latest)
- double click to run the installer

# How do I uninstall Gnosis VPN on macOS?

This step is mandatory when installing a newer version of Gnosis VPN. 
The older version should be first uninstalled.

- in a terminal run `sudo bash -c "/Library/Application\ Support/GnosisVPN/uninstall.sh"`

# How do I restart Gnosis VPN client service on macOS?

- in a terminal follow these steps

```bash
# become root
$ sudo su -
# navigate to service file
$ cd /Library/LaunchDaemons/
# disable service
$ launchctl unload com.gnosisvpn.gnosisvpnclient.plist
# enable service
$ launchctl load com.gnosisvpn.gnosisvpnclient.plist
```