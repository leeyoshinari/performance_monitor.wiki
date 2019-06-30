# 性能监控
这个项目可以持续不断地监控指定端口或进程占用系统CPU、内存、IO和句柄。在监控过程中，可以随时停止或启动监控，可以随时看到监控的结果。监控的数据保存在MySQL数据库中。

## 使用方法
1. 修改配置文件`config.py`。<br>
   （1）IP为该项目所在的服务器IP，PORT为该项目启动占用的端口号。<br>
   （2）MySQL数据库相关的配置，包括ip、port、用户名、密码和数据库名称。<br>
        &emsp;&emsp;【注：必须先建立一个数据库，数据库中的表由程序自动创建】<br>
   （3）根据实际需要，配置是否监控IO `IS_IO=True`，是否监控句柄数 `IS_HANDLE=True`。<br>
        &emsp;&emsp;【注：监控句柄数比较慢，会占用系统cpu，建议非必须情况下不要监控进程句柄数】<br>
   （4）配置待监控进程挂在哪个磁盘`DISK`。`df -h 文件名/文件夹名`查询待监控进程挂在哪个磁盘。<br>

2. 运行程序
   ```shell
   python3 server.py
   ```
   或者放入后台运行
   ```shell
   nohup python3 server.py &
   ```
   程序运行日志默认在当前文件路径下logs文件夹里。

3. 开始监控<br>
   在浏览器中输入 `http://ip:port/startMonitor?isRun=1&type=pid&num=123,456&totalTime=3600`<br>
   参数:<br>
   &emsp;&emsp;`isRun=0`: 停止监控; `isRun=1`: 清空数据库后再开始监控; `isRun=2`: 不清空数据库直接开始监控。<br>
   &emsp;&emsp;`type=port` 意思是 `num` 是端口号. `type=pid` 意思是 `num` 进程号. `num` 可以是1个，也可以是多个.<br>
   &emsp;&emsp;&emsp;&emsp;&emsp;例如: `num=1234` 或 `num=1234,5678`<br>
   &emsp;&emsp;`totalTime`:监控的总时长，和性能测试时间保持一致，单位是秒.

4. 停止监控<br>
   在浏览器中输入 `http://ip:port/stopMonitor?isRun=0`<br>
   参数:<br>
   &emsp;&emsp;`isRun=0`: 停止监控
   
8. 画监控结果图<br>
   在浏览器中输入 `http://ip:port/plotMonitor?type=pid&num=1234&startTime=2019-05-21 08:08:08&duration=3600`<br>
   参数:<br>
   &emsp;&emsp;`type=port` 意思是 `num` 是端口号. `type=pid` 意思是 `num` 进程号.<br>
   &emsp;&emsp;`startTime` 和`duration` 是可选参数。如果画数据库中所有的数据，可以不指定这2个参数；如果想画一段时间内的图，需要指定这2个参数。`duration` 单位是秒，时间范围是从`startTime`到`startTime + duration`.

9. 删除数据库中的监控数据<br>
   在浏览器中输入 `http://ip:port/dropTable`。

## 注意
1. Linux系统必须支持 `jstat`, `top`, `iotop`, `iostat` and `lsof` 命令，如果不支持，请安装它们。<br>
2. Linux系统的python版本必须大于python3.6。

## 需要安装的第三方包
1. flask
2. numpy
3. pymysql
4. matplotlib
