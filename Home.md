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
## Enable 1-Wire<br>
`sudo raspi-config`<br>
Select Interfacing Options<br>
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_3.png)<br>

Select 1-Wire<br>
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_4.png)<br>
Select Yes<br>
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_5.png)<br>
Exit out of raspi-config and reboot your Pi so the 1-wire kernel modules load up.<br>
`sudo reboot`<br>
Verify that the 1-Wire kernel modules have loaded on the next boot. You should see something like the below output when running the `lsmod` command.<br>
`lsmod | grep -i w1_`<br>
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_6.png)<br>
# Software<br>
The Python program deals with any failed messages and reports the temperature in degrees C and F every second.<br>

`import glob`<br>
`import time`<br>

`base_dir = '/sys/bus/w1/devices/'`<br>
`device_folder = glob.glob(base_dir + '28*')[0]`<br>
`device_file = device_folder + '/w1_slave'`<br>

`def read_temp_raw():`<br>
    `f = open(device_file, 'r')`<br>
    `lines = f.readlines()`<br>
    `f.close()`<br>
    `return lines`<br>

`def read_temp():`<br>
    `lines = read_temp_raw()`<br>
    `while lines[0].strip()[-3:] != 'YES':`<br>
        `time.sleep(0.2)`<br>
        `lines = read_temp_raw()`<br>
    `equals_pos = lines[1].find('t=')`<br>
    `if equals_pos != -1:`<br>
        `temp_string = lines[1][equals_pos+2:]`<br>
        `temp_c = float(temp_string) / 1000.0`<br>
        `temp_f = temp_c * 9.0 / 5.0 + 32.0`<br>
        `return temp_c, temp_f`<br>

`while True:`<br>
    `print(read_temp())`<br>
    `time.sleep(1)`<br>

The main loop of the program simply loops, reading the temperature and printing it, before sleeping for a second.<br>

To upload the program onto your Raspberry Pi, you can use SSH to connect to the Pi, start an editor window using the line:<br>
`nano thermometer.py`<br>
and then paste the code above, before saving the file with CTRL-x and Y.<br>
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_7.png)<br>

# Test
`sudo python thermometer.py`<br>
If all is well, you will see a series of readings like this:<br>
![](https://github.com/IOT-MCU/Pi-DS18B20/blob/master/picture/Pi%20DS18B20%20v1.0_2.png)