# How do I install Gnosis VPN on macOS?

- download latest `GnosisVPN-Installer.pkg` from [releases](https://github.com/gnosis/gnosis_vpn/releases/latest)
- double click to run the installer

# How do I uninstall Gnosis VPN on macOS?

This step is mandatory when installing a newer version of Gnosis VPN. 
The older version should be first uninstalled.

- in a terminal run `sudo bash -c "/Library/Application\ Support/GnosisVPN/uninstall.sh"`

# How do I restart Gnosis VPN client service on macOS?

- in a terminal execute the following command

```bash
sudo launchctl kickstart -k system/com.gnosisvpn.gnosisvpnclient
```