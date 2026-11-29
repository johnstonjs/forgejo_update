# forgejo_update_script

A script to automatically update [forgejo](https://forgejo.org) installed on local
host to the latest release.

## Installation

Place in an appropriate location on local host and execute on schedule via cron.

### systemd times

systemd timers have adventages over cron like run even when the server wenth temperarely down
for the timer add 
```systemd
    [service]
    ExecStart="path to forgejo update script"
    Type=oneshot
```
to `/etc/systemd/system/update_forgejo.service` and
```systemd
    [timer]
    OnCalendar="time to run updatescript"
    Persistant=true

    [install]
    WantedBy=timers.target
```
to `/etc/systemd/system/update_forgeje.timer`
to start run `sudo systemctl enable --now update_forgeje.timer`

## Dependencies

Requires some basic shell commands (curl, cut, find, grep, sed, jq) listed in the script, and assumes that `systemd` is used to start/stop forgejo.

Assumes that forgejo is executed from $DIR.  The actual forgejo binaries are placed by default in $DIR/bin.  This script will automatically update forgejo when a new verson is downloaded.
