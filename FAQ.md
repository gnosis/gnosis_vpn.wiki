## How do I uninstall Gnosis VPN?

Run `sudo bash -c /var/lib/gnosis_vpn/uninstall.sh`

## How do I restart Gnosis VPN client service?

```bash
# become root
$ sudo su -
# navigate to service file
$ cd /Library/LaunchDaemons/
# disable service
$ launchctl unload org.gnosis.vpn.plist
# enable service
$ launchctl load org.gnosis.vpn.plist
```

## How do I upload log files for bug reports?

Goto Settings -> Logs -> Extract logs to compress and save the log file.
Visit https://log-uploader.gnosisvpn.io/ and upload the compressed log file.