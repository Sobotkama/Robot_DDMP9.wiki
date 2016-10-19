#Status Check

On the Raspberry, there is a script placed in */home/pi/RobotDDMP9/HW/Raspberry/status/* called *status_check.py*. This file is there in order to check if everything that should be connected to the Pi is connected and working. If it is, it lights up an LED
##What should be connected and working

+ 4 ds18b20 temperature sensors #TODO: Edit number of ds18b20
+ A MySql Server
+ more to come later


##How does it work?
###First, let's talk about some important variables.
```python3
ok = False
``` 
This variable equals True or False, and tells us if anything went wrong duringg the checking process
```python3
ledPin = 11
``` 
This defines the pin to which the LED is hooked up. The number will probably need to be replaced.
```python3
dirList = ['/sys/bus/w1/devices/28-xxxx', '/sys/bus/w1/devices/28-xxxx', '/sys/bus/w1/devices/28-xxxx', '/sys/bus/w1/devices/28-xxxx']
```
This list contains the folders of the thermometers. those "xxxx"'s will need to be replaced with the serial numbers of the actually used thermometers.

Why are those folders, and not something else?

Raspbian, with all the onewire stuff enabled, is nice enough to store all the data about connected onewire modules each in its own folder in *"/sys/bus/w1/devices/"*. **Thanks, Raspbian!**

###Onto the actual checking
There is a `while True` loop that first sets `ok` to `True`, since nothing is wrong yet (hopefully), and than calls the
```python3
def checkTempSensors():
    for dir in dirList:
        if not os.path.isdir(dir):
            return False
    return True
```
`checkTempSensors` function by `if checkTempSensors() == False:`.This function checks if all the temperature sensors' folders exist. If they don't, ok is set to False: `ok = False`

```python3
tmp = os.popen("ps -Af").read()
    if "msql" not in tmp[:]:
        ok = False
```
This then checks if mySql server is running by the help of `ps`, and if it isn't, sets ok to false.

```python3
if ok == True:
        GPIO.output(ledPin,GPIO.HIGH)
    else:
        GPIO.output(ledPin,GPIO.LOW)
```
After all that, the LED gets turned on or of, based on ok's status, and after a 10 seconds of sleep: `time.sleep(10)`, the cycle of life repeats.