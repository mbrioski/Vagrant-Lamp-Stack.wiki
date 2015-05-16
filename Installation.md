##Prerequisites
- Install Virtualbox
- Install [Vagrant](https://www.vagrantup.com)
- Install git,**this is mandatory for Windows users that haven't ssh client**

##Install
Fork and clone, if you want to change some configuration, or just clone this repo:
```
git clone git@github.com:ridesoft/Vagrant-Lamp-Stack.git yourprojectname
```
or if you have not a github account:
```
git clone https://github.com/ridesoft/Vagrant-Lamp-Stack
```
Enter in the folder of your project and run the script:
```
./vlamp.sh
```

It takes some time.

At the end Your virtual machine environment is working

**See apache2 working on port 8080 in your browser at url http://localhost:8080 or at http://myapp.dev:8080**

###Configure XDebug to Run on remote virtual machine
Xdebug is already configured to work on your machine: just start your IDE in Debug mode and enjoy

For particular configuration have a look at [Xdebug Doc](http://xdebug.org/docs/remote)

###Mysql configuration
Mysql root access from virtual machine:
```
mysql -uroot -ppassword
```
If you want to change the root password just open file */home/vagrant/resetmysqlpwd.sh*, type the new password and execute the script from terminal.