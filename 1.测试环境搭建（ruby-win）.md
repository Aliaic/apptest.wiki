#####  1.安装ruby
（1）下载 rubyinstaller进行安装（我下载的独立安装包），勾选Add Ruby executables to your PATH
（2）安装成功后：
`$ ruby -v`
`ruby 2.2.3`

##### 2.安装Devkit
（1）使用rubyinstaller安装包需单独下载devkit
（2）下载后解压缩
（3）命令行下进入devkit目录，运行 ruby dk.rb init， 运行完后会生成一个 config.yml文件
（4）打开config.yml文件，加入ruby所在路径（最后面有就不用加，长这样：E:\Ruby22-x32）
（5） 命令行下进入devkit目录，运行 ruby dk.rb install
（6）审查与安装命令：ruby dk.rb review，ruby dk.rb install
##### 3.配置appium
`gem install appium_lib` ： 安装appium_lib（ruby对应的appiumclient） 的gem文件，然后就在IDE通过`require ‘appium_lib’`开始自动化了
##### 4.下载IDE（ 我使用的是rubymine）
然后就开始吧。。。


