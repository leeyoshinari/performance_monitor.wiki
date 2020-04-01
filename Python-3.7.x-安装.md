python3.7及以上版本，出于安全考虑，openssl版本必须是openssl1.0.2以上。目前Linux系统yum源的openssl版本还是openssl1.0.1版本，故必须升级openssl。

**查看openssl版本**<br>`openssl version`<br>如果Linux系统的openssl版本是openssl1.0.2及以上版本，可跳过安装openssl步骤。<br>
<br>
## 安装openssl
**下载openssl**<br>[openssl-1.0.2s.tar.gz](https://www.openssl.org/source/openssl-1.0.2s.tar.gz)<br>[openssl-1.1.0k.tar.gz](https://www.openssl.org/source/openssl-1.1.0k.tar.gz)<br>[openssl-1.1.1c.tar.gz](https://www.openssl.org/source/openssl-1.1.1c.tar.gz)<br>

**安装openssl**<br>`tar -zxvf openssl-1.1.1c.tar.gz`<br>`cd openssl-1.1.1c`<br>`./configure --prefix=/usr/local/openssl no-zlib`<br>`make`<br>`make install`<br>

**创建软连接**<br>*在创建软连接之前，可以备份原文件*<br>
`ln -s /usr/local/openssl/include/openssl /usr/include/openssl`<br>`ln -s /usr/local/openssl/lib/libssl.so.1.1 /usr/local/lib64/libssl.so`<br>`ln -s /usr/local/openssl/bin/openssl /usr/bin/openssl`<br>

**修改系统配置**<br>#写入openssl库文件的搜索路径<br>`echo "/usr/local/openssl/lib" >> /etc/ld.so.conf`<br>
#使修改后的/etc/ld.so.conf生效 <br>`ldconfig -v`<br>
#再次查看openssl版本<br>`openssl version`<br>
<br>
## 安装python
**下载python版本**<br>从[python官网下载](https://www.python.org/downloads/source/)相应版本的python源码包，下载完成后解压<br>`tar xvJf Python-3.7.3.tar.xz`<br>

**安装python**<br>`cd Python-3.7.3`<br>`./configure --prefix=/usr/local/python37 --with-openssl=/usr/local/openssl --with-ssl=/usr/local/openssl --enable-shared`<br>`make`<br>`make install`<br>
如果`_ctypes`编译报错或出现`ModuleNotFoundError: No module named '_ctypes'`，原因是缺少依赖包libffi-devel。<br>`yum install libffi-devel -y` 即可解决。<br>然后重新运行`make` 和 `make install`。<br>
 
 **创建软连接**<br>
`ln -s /usr/local/python37/bin/python3 /usr/bin/python3`<br>`ln -s /usr/local/python37/bin/pip3.7 /usr/bin/pip3`<br>
<br>
### 验证是否安装成功
**(1)是否可以导入ssl**<br>`python3`<br>`>>import ssl`<br>
**(2)是否可以安装第三方包**<br>`pip3 install numpy`<br>
<br>
## 安装第三方包<br>
`pip3 install numpy`<br>
如果嫌安装慢，或由于安装慢而连接中断，可尝试使用豆瓣源安装：<br>`pip3 install numpy -i http://pypi.douban.com/simple/`<br>
如果使用豆瓣源无法安装，提示需要信任豆瓣源，则：<br>`pip3 install numpy -i http://pypi.douban.com/simple/ --trusted-host pypi.douban.com`<br>
