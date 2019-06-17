# 描述
下面我们将一步一步展示如何使用 0.91″ OLED 显示文本，绘制形状等。

# 硬件
1.树莓派（任意版本）<br>
2.I2C Pi OLED

# 硬件链接
将IIC Pi OLED 插到树莓派上. 如下图所示：<br>
![](https://github.com/IOT-MCU/IIC-Pi-OLED/raw/master/picture/0.9%20128x32%20OLED%20v1.0_1.JPG) 

# 用法
## 更新你的 Pi and Python<br>
`sudo apt-get update`<br>
`sudo apt-get upgrade`<br>
and
`sudo pip3 install --upgrade setuptools`<br>
如果上述命令不运行，请尝试下面的命令<br>
`sudo apt-get install python3-pip`<br>

## 使能 I2C 接口<br>
你可以参考[https://blog.csdn.net/qq_34163820/article/details/52902567](这里).<br>
**注意，请选择启用IIC。**
然后下载一些必备工具：<br>
`sudo apt-get install -y python-smbus`<br>
`sudo apt-get install -y i2c-tools`<br>

## 安装 OLED Python 库<br>
`git clone https://github.com/adafruit/Adafruit_Python_SSD1306.git`<br>
`cd Adafruit_Python_SSD1306`<br>
`sudo python setup.py install`<br>

## Python 脚本例程<br>
`cd examples`<br>
在examples文件夹里你可以看到以下例子脚本:<br>

`animate.py`<br>
`buttons.py`<br>
`image.py`<br>
`shapes.py`<br>
`stats.py`<br>
这些例子你可以通过下面的命令来运行:<br>
`python shapes.py`<br>
 ![](https://github.com/IOT-MCU/IIC-Pi-OLED/raw/master/picture/0.9%20128x32%20OLED%20v1.0_2.JPG)<br>
![](https://github.com/IOT-MCU/IIC-Pi-OLED/raw/master/picture/0.9%20128x32%20OLED%20v1.0_3.JPG)