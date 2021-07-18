### Enable One-Wire interface
- `sudo raspi-config`
- select "Interface Options"
- enable One-Wire
- reboot
- `ls /sys/bus/w1/devices/` to confirm

### Install Redis
- `apt-get install redis-server`

### Add .ENV File
- `FLASK_APP=jarvis`
- `FLASK_DEBUG=1`
- `FLASK_ENV=production`
- `MTA_API_KEY=(key)`
- `MUSIC_DIRECTORY="../music"`
- `X_TRAIN_WALK_TIME=(time in seconds)`

### Create Database
- `flask db upgrade`

### Populate Database with Music Files
- `flask shell`
  - `Album.create_db()`

### Screen Resolution
This app is designed to be used with a 1366 x 768 resolution.

### Disable Mouse Cursor
- `sudo vi /etc/lightdm/lightdm.conf`
  - find line with `xserver-command` option in `[Seat*]` section (there are two lines with this option, so be careful)
  - change line to `xserver-command = X -nocursor`