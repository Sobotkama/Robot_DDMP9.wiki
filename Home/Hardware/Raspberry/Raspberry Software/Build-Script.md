#Build Script
This page describes *RobotDDMP9/HW/Raspberry/build.sh* , a script that builds (what is buildable) and (optionally) installs all the software onto the Raspberry and the Arduino.

##Syntax
```
build.sh [-i] / [-b]
    -i			Builds and installs all the scripts. Currently the only option that works
    --install
    -b			Builds all the scripts. Currently not working, only installs dependencies and exits.
    --build
```
This script makes sure that all the prerequisites are installed before proceeding. If they aren't it attempts to install them.
It also makes sure everything that should be running on boot is set up correctly, so it does run on boot.
This file will be placed in */home/pi/RobotDDMP9/HW/Raspberry/* on the Pi.

##What does it build, install and why?
This script builds all the python scripts to make their start time lower, and their size when installed smaller.

So far, all the python scripts being built and installed are (their location is relative to the build.sh script) :
+ *status/status_check.py*

----

Also built (and flashed to the Arduino) is the Arduino's .ino file and all the files included in it (again, location is relative to the build script) located at:
+ *../Arduino/main.ino*

##How does it do that?
###Let's go through the important variables first.
```bash
instl=False
bld=False
```
These can equal True or False, and tell us if the scripts are to be installed or only built, respectively (note: build only functionallity not yet available)

```bash
pithonBuildList=("status/status_check.py")
```
This array contains all the python3 scripts that are to be built

```bash
piBootList=("status/status_check.py")
```
This array contains all the python3 scripts that are to be installed (=be run on boot)

```bash
arduinoFlash=("")
```
This variable contains the main arduino .ino file that is to be built and (optionally) flashed to the arduino (functionallity not yet existing, comming soon)

```bash
required=(python3 arduino arduino-core build-essential manpages-dev python-setuptools python-pip python3-rpi.gpio)
```
This array contains all the dependencies that are to be installed.

###Now to the part where stuff happens
First of all, it gets all the parameters the script was executed with.
```bash
instl=False
bld=False
arguments=( "$@" )
containsArgument () {
    local arg="$1"
    if [[ " ${arguments[@]} " =~ " $arg " ]]; then
        return 0
    else
        return 1
    fi
}
if containsArgument "--install" || containsArgument "-i" ; then
    inst="1"
elif containsArgument "--build" || containsArgument "-b" ; then
    bld="1"
else if ...

else
    echo "Incorrect syntax, correct syntax is ..."
    exit 1	
fi

```

Then it checks for all the required software and if it isn't installed, it checks if it has root privileges and if it does, it tries to install the software:

```bash
required=(python3 arduino arduino-core build-essential manpages-dev python-setuptools python-pip python3-rpi.gpio)
echo "Checking for prerequisites"
for i in "${required[@]}"
do
echo "Checking for $i"
if [ $(dpkg-query -W -f='${Status}' $i 2>/dev/null | grep -c "ok installed") -eq 0 ]; then
    echo "$i is not installed, attempting to install it now"
	checkRoot
    apt-get update && apt-get -y install $i
fi
done
pip install pyinstaller
```
All the prerequisites are stored in the `required` array, and these are:
+ python3
+ arduino
+ arduino-core
+ build-essential
+ manpages-dev
+ python-setuptools
+ python-pip
+ python3-rpi.gpio
+ pyinstaller
It checks for root privilegies using the checkRoot function:
```bash
checkRoot () {                         
    if [ "$(id -u)" != "0" ]; then
            echo "You are not root. Please run this script with "sudo" in front of it"
            exit 1
    fi
}
```

```bash
if [ $instl = True ] ; then
    echo "now installing scripts"
    mkdir /home/pi/robesek
        installAll

fi
```
If the script was run wiith -i or --install parameters, it then builds and installs all the scripts.

###The functions used for this are

```bash
bootListContains () {
    local script="$1"
    if [[ " ${piBootList[@]} " =~ " $script " ]]; then
        return 0
    else
        return 1
    fi
}
```
Checks if the piBootList contains the script being installed

```bash
installAll () {
        preDir="$(pwd)"
        for script in "${pithonBuildList[@]}"
                do
                                        local scriptLoc="/home/pi/robesek/${script}"
                                        local initdFile="/etc/init.d/$(basename $script)"
                                        local scriptDir="$(dirname $scriptLoc)"
                                        local dir="$(dirname $script)"
                                        cp -R $dir /home/pi/robesek/
                                        echo "Building $script"
                                        cd $scriptDir
                                        pyinstaller -F $scriptLoc
                                        ls | grep -v dist | xargs rm -rf
                                        cp dist/* .
                                        rm -rf dist
                                        cd $preDir
                                        if bootListContains $script  ; then
                                                echo "Installing $script now"
                                                checkRoot

                                                if ! [ -f $initdFile ] ; then
```
It executes a bunch of `echo "something" >> $initdFile` , but I'm not gonna include it here, because it's too ugly (bad formatting, so the output file can be formatted correctly). Basically it creates a file in /etc/init.d/ called after the script being installed that looks something like this:
```bash
#! /bin/sh
# /etc/init.d/noip
### BEGIN INIT INFO
# Provides: status
#Required-Start: $remote_fs $syslog
# Required-Stop: $remote_fs $syslog
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
#Short-Description: A script that runs status/status_check.py at boot
# Description: A script that runs status/status_check.py at boot and stop it at shutdown
### END INIT INFO
case "$1" in
  start)

    ;;
  stop)
    killall status
    ;;
  *)
    echo "Usage: /etc/init.d/whatever {start|stop}"
    exit 1
    ;; esac
exit 0
```
This function then goes on:
```bash
                                                        chmod 755 $initdFile
                                                        update-rc.d $initdFile defaults
                                                        echo "$script now starts at boot!"
                                                fi
                                        fi
                                done
}
```
This function builds and installs all the scripts

And that's it so far. In the future, more functions should come, such as the ability to build and flash arduino sketches