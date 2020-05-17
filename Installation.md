### Enable One-Wire interface
- `sudo raspi-config`
- select "Interface Options"
- enable One-Wire
- reboot
- `ls /sys/bus/w1/devices/` to confirm

### Install Redis
- `apt-get install redis-server`

### Create Database
- `flask db upgrade`

### Populate Database with Music Files
- `flask shell`
  - `Album.create_db()`