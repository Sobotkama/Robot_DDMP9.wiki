#Build Script
This page describes *RobotDDMP9/HW/Raspberry/build.sh* , a script that builds (what is buildable) and (optionally) installs all the software onto the Raspberry and the Arduino.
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
First of all, it gets all the parameters the script was executed with.
```bash
instl="0"
bld="0"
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
required=(python3 arduino arduino-core)
echo "Checking for prerequisites"
for i in "${required[@]}"
do
echo "Checking for $i"
if [ $(dpkg-query -W -f='${Status}' $i 2>/dev/null | grep -c "ok installed") -eq 0 ]; then
    echo "$i is not installed, attempting to install it now"
	if [ "$(id -u)" != "0" ]; then
	    echo "You are not root. Please run this script with "sudo" in front of it"
	    exit 1
    fi
    apt-get update && apt-get -y install $i
fi
done
```
All the prerequisites are stored in the `required` array, and these are:
+ python3
+ arduino
+ arduino-core