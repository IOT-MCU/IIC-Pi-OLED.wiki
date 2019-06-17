# 描述
下面我们将一步一步展示如何使用 0.91″ OLED 通过IIC 接口显示文本，绘制形状等应用。

# 硬件
1.树莓派（任意版本）<br>
2.I2C Pi OLED

# 硬件链接
将IIC Pi OLED 插到树莓派上. 如下图所示：
![](https://github.com/IOT-MCU/IIC-Pi-OLED/raw/master/picture/0.9%20128x32%20OLED%20v1.0_1.JPG) 

# 用法
更新你的 Pi and Python
sudo apt-get update
sudo apt-get upgrade
and
sudo pip3 install --upgrade setuptools
如果上述命令不运行，请尝试下面的命令
sudo apt-get install python3-pip

使能 I2C 接口
你可以参考这里.

安装 OLED Python 库
git clone https://github.com/adafruit/Adafruit_Python_SSD1306.git
cd Adafruit_Python_SSD1306
sudo python setup.py install

Python 脚本例程
cd examples
在examples文件夹里你可以看到以下例子脚本 :

animate.py
buttons.py
image.py
shapes.py
stats.py
这些例子你可以通过下面的命令来运行:
python shapes.py
 ![](https://github.com/IOT-MCU/IIC-Pi-OLED/raw/master/picture/0.9%20128x32%20OLED%20v1.0_2.JPG)
![](https://github.com/IOT-MCU/IIC-Pi-OLED/raw/master/picture/0.9%20128x32%20OLED%20v1.0_3.JPG)