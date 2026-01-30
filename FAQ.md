## How do I install Gnosis VPN on macOS?

- download latest `GnosisVPN-Installer.pkg` from [releases](https://github.com/gnosis/gnosis_vpn/releases/latest)
- double click to run the installer

## How do I install Gnosis VPN on Debian?

- download latest `gnosisvpn_<version>_amd64.deb` package from [releases](https://github.com/gnosis/gnosis_vpn/releases/latest)
- in a terminal follow these steps

```bash
# assuming download to default location
$ cd ~/Downloads
# replace <version> with actual version
$ sudo apt install ./gnosisvpn_<version>_amd64.deb
```

## How do I uninstall Gnosis VPN?

- in a terminal run `sudo bash -c /var/lib/gnosisvpn/uninstall.sh`

## How do I restart Gnosis VPN client service on macOS?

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

## How do I restart Gnosis VPN client service on Debian?

- in a terminal run `sudo systemctl restart gnosisvpn.service`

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


## How do I upload log files for bug reports?

- inside UI application go to *Settings* -> *Logs* -> *Extract logs* to save a compressed log file
- visit https://log-uploader.gnosisvpn.io/ and upload the compressed log file