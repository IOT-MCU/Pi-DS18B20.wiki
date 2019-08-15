Welcome to the Pi-DS18B20 wiki!
# DESCRIPTION
The DS18B20 temperature sensor provides 9 to 12-bit (configurable) temperature readings over a 1-Wire interface, so that only one wire (and ground) needs to be connected from a central microprocessor.<br>
The Pi DS18B20 module we add a 4.7k resistor and a 2*5 female header, so it is very easy to work with your pi. <br>
Works perfectly with any Raspberry Pi including the Pi 1, Pi 2, Pi 3, Pi Zero, A+, B+ etc.<br>

Working voltage:3.3v<br>
±0.5°C Accuracy from -10°C to +85°C<br>
Usable temperature range: -55 to 125°C (-67°F to +257°F)<br>
9 to 12 bit selectable resolution<br>
Uses 1-Wire interface- requires only one digital pin for communication<br>
Unique 64 bit ID burned into chip<br>
Temperature-limit alarm system<br>
Query time is less than 750ms<br>
# Hardware
1.Any Raspberry pi you have<br>
2.Pi DS18B20<br>

# Hardware connection
Just plug your IIC Pi OLED on your pi will ok. <br>
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_1.JPG)
# Usage
Enable 1-Wire
`sudo raspi-config`
Select Interfacing Options
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_3.png)

Select 1-Wire
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_4.png)
Select Yes
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_5.png)
Exit out of raspi-config and reboot your Pi so the 1-wire kernel modules load up.
`sudo reboot`
Verify that the 1-Wire kernel modules have loaded on the next boot. You should see something like the below output when running the `lsmod` command.
`lsmod | grep -i w1_`
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_6.png)
# Software
The Python program deals with any failed messages and reports the temperature in degrees C and F every second.

`import glob`
`import time`

`base_dir = '/sys/bus/w1/devices/'`
`device_folder = glob.glob(base_dir + '28*')[0]`
`device_file = device_folder + '/w1_slave'`

`def read_temp_raw():`
    `f = open(device_file, 'r')`
    `lines = f.readlines()`
    `f.close()`
    `return lines`

`def read_temp():`
    `lines = read_temp_raw()`
    `while lines[0].strip()[-3:] != 'YES':`
        `time.sleep(0.2)`
        `lines = read_temp_raw()`
    `equals_pos = lines[1].find('t=')`
    `if equals_pos != -1:`
        `temp_string = lines[1][equals_pos+2:]`
        `temp_c = float(temp_string) / 1000.0`
        `temp_f = temp_c * 9.0 / 5.0 + 32.0`
        `return temp_c, temp_f`

`while True:`
    `print(read_temp())`
    `time.sleep(1)`

SENSORS / TEMPERATURE & HUMIDITY  RASPBERRY PI / LEARN RASPBERRY PI  RASPBERRY PI / PI A+, B+, 2, 3  LEARN RASPBERRY PI (11 of 13)  
Software
by Simon Monk
The Python program deals with any failed messages and reports the temperature in degrees C and F every second.

 Download: Project Zip or thermometer.py Copied!
import glob
import time
 
base_dir = '/sys/bus/w1/devices/'
device_folder = glob.glob(base_dir + '28*')[0]
device_file = device_folder + '/w1_slave'
 
def read_temp_raw():
    f = open(device_file, 'r')
    lines = f.readlines()
    f.close()
    return lines
 
def read_temp():
    lines = read_temp_raw()
    while lines[0].strip()[-3:] != 'YES':
        time.sleep(0.2)
        lines = read_temp_raw()
    equals_pos = lines[1].find('t=')
    if equals_pos != -1:
        temp_string = lines[1][equals_pos+2:]
        temp_c = float(temp_string) / 1000.0
        temp_f = temp_c * 9.0 / 5.0 + 32.0
        return temp_c, temp_f
 
while True:
    print(read_temp())
    time.sleep(1)
The next three lines, find the file from which the messages can be read.

 Download: file Copy Code
def read_temp_raw():
	catdata = subprocess.Popen(['cat',device_file], stdout=subprocess.PIPE, stderr=subprocess.PIPE)
	out,err = catdata.communicate()
	out_decode = out.decode('utf-8')
	lines = out_decode.split('\n')
	return lines
Reading the temperature takes place in two functions, read_temp_raw just fetches the two lines of the message from the interface. The read_temp function wraps this up checking for bad messages and retrying until it gets a message with 'YES' on end of the first line. The function returns two values, the first being the temperature in degrees C and the second in degree F.

You could if you wished separate these two as shown in the example below:

 Download: file Copy Code
deg_c, deg_f = read_temp()
The main loop of the program simply loops, reading the temperature and printing it, before sleeping for a second.

To upload the program onto your Raspberry Pi, you can use SSH to connect to the Pi, start an editor window using the line:
`nano thermometer.py`
and then paste the code above, before saving the file with CTRL-x and Y.
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_7.png)

# Test
`sudo python thermometer.py`
If all is well, you will see a series of readings like this:
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_2.png)