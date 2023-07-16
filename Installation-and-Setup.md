1. Navigate inside your local Projects directory.

2. Clone WhiskeyCMS.

3. Navigate inside cloned WhiskeyCMS directory.

4. Bring the whiskeybox virtual machine up.

### Windows
```cmd script
chdir Z:\Projects
git clone git@distillery.local:Projects/WhiskeyCMS.git
chdir WhiskeyCMS
start .\scripts\whiskeybox_vm_install.cmd
vagrant up
vagrant ssh
vi /etc/php/8.1/mods-available/xdebug.ini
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
vi /etc/php/8.1/mods-available/xdebug.ini
```

### Configurations
```ini
zend_extension=xdebug.so
xdebug.mode=debug
xdebug.client_host=10.0.2.2
xdebug.client_port=9003
```
File: `/etc/php/8.1/mods-available/xdebug.ini`


