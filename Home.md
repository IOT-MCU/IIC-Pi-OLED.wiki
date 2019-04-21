Welcome to the I2C-Pi-OLED wiki!
# DESCRIPTION
In this tutorial I’ll explain how I setup my 0.91″ OLED display module using the Pi’s I2C interface. Once setup it is easy to use Python to place text, draw shapes or even display simple images and animations.
# Hardware
1.Any Raspberry pi you have<br>
2.I2C Pi OLED
# Hardware connection
Just plug your IIC Pi OLED on your pi will ok.
![](https://github.com/IOT-MCU/IIC-Pi-OLED/blob/master/picture/0.9%20128x32%20OLED%20v1.0_1.JPG)
# usage
## Update Your Pi and Python
`sudo apt-get update`<br>
`sudo apt-get upgrade`<br>
and<br>
`sudo pip3 install --upgrade setuptools`<br>
If above doesn't work try<br>
`sudo apt-get install python3-pip`
## Enable I2C Interface
You can refer [here](https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/).
## Install OLED Python Library
`git clone https://github.com/adafruit/Adafruit_Python_SSD1306.git`<br>
`cd Adafruit_Python_SSD1306`<br>
`sudo python setup.py install`
## Example Python Scripts
`cd examples`<br>
In there you should find a number of example scripts such as :
* animate.py
* buttons.py
* image.py
* shapes.py
* stats.py<br>
These examples can be run using:<br>
`python shapes.py`<br>
![](https://github.com/IOT-MCU/IIC-Pi-OLED/blob/master/picture/0.9%20128x32%20OLED%20v1.0_2.JPG)
![](https://github.com/IOT-MCU/IIC-Pi-OLED/blob/master/picture/0.9%20128x32%20OLED%20v1.0_3.JPG)