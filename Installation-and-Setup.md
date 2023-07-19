1. Navigate to your local Projects directory.

2. Clone WhiskeyCMS from remote.

3. Navigate inside cloned WhiskeyCMS directory.

4. *(Skip to 5 if you've already done this step prior)* Run batch/bash script to configure Hosts file to point whiskeybox.local domain to 192.168.33.10.

5. Bring the whiskeybox virtual machine up.

6. SSH into whiskeybox virtual machine.

7. Open `/etc/php/8.1/mods-available/xdebug.ini` file for editing.

8. Replace all contents with attached [XDebug Configuration](https://github.com/DefectiveSoftworks/WhiskeyDock/wiki/Installation-and-Setup#configurations) below. (dGp)

9. Exit and save changes. Shift + Z + Z (or :wq).

### Windows
```cmd script
chdir Z:\Projects
git clone git@distillery.local:Projects/WhiskeyCMS.git
chdir WhiskeyCMS
start .\scripts\whiskeybox_vm_install.cmd
vagrant up
vagrant ssh
sudo vi /etc/php/8.1/mods-available/xdebug.ini
sudo service apache2 restart
sudo service php8.1-fpm restart
```

### Unix *(Untested/Unknown)*
```shell script
cd ~/Projects
git clone git@distillery.local:Projects/WhiskeyCMS.git
cd WhiskeyCMS
chmod +x ./scripts/whiskeybox_vm_install.sh
./scripts/whiskeybox_vm_install
vagrant up
vagrant ssh
sudo vi /etc/php/8.1/mods-available/xdebug.ini
sudo service apache2 restart
sudo service php8.1-fpm restart
```

### XDebug Configuration
```ini
zend_extension=xdebug.so
xdebug.mode=debug
xdebug.client_host=10.0.2.2
xdebug.client_port=9003
```
File: `/etc/php/8.1/mods-available/xdebug.ini`


