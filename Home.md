Welcome to the I2C-Pi-OLED wiki!
# DESCRIPTION
In this tutorial I’ll explain how I setup my 0.91″ OLED display module using the Pi’s I2C interface. Once setup it is easy to use Python to place text, draw shapes or even display simple images and animations.
# Hardware
1.any pi you have

2.I2C Pi OLED
# Hardware connection
Just plug your IIC Pi OLED on your pi will ok.
![](https://github.com/IOT-MCU/IIC-Pi-OLED/blob/master/picture/0.9%20128x32%20OLED%20v1.0_1.JPG)
# usage
## Update Your Pi and Python
_sudo apt-get update_

_sudo apt-get upgrade_

and

_sudo pip3 install --upgrade setuptools_

If above doesn't work try

_sudo apt-get install python3-pip_

## Enable I2C Interface
You can refer [here](https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/).
_git clone https://github.com/adafruit/Adafruit_Python_SSD1306.git_

_cd Adafruit_Python_SSD1306_

_sudo python setup.py install_

