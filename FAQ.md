## How do I uninstall Gnosis VPN?

- in a terminal run `sudo bash -c /var/lib/gnosis_vpn/uninstall.sh`

## How do I restart Gnosis VPN client service?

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

## How do I upload log files for bug reports?

- inside UI application go to *Settings* -> *Logs* -> *Extract logs* to save a compressed log file
- visit https://log-uploader.gnosisvpn.io/ and upload the compressed log file