#### 一、实现功能
1、支持监控整个服务器的CPU使用率、剩余内存、指定磁盘的IO；<br>
2、支持监控指定端口的CPU使用率和内存，可同时监控多个端口；<br>
3、支持服务器剩余内存过低时，发送邮件提醒；支持自动清理缓存；<br>
4、支持监控JVM内存和垃圾回收（仅java应用）；<br>
5、支持随时启动和停止监控指定的端口；<br>
6、支持随时将监控结果可视化；<br>
7、支持自动统计CPU和IO的百分位数（75%、90%、95%、99%）；<br>
8、可随时查看端口监控状态；<br>

#### 二、整体思路
1、采用flask框架，设计前后端；<br>
2、采用线程池+队列的方式同时监控多个端口；<br>
3、将监控结果写到日志中，并从日志中读取监控结果；<br>
4、使用Linux命令获取监控结果，确保结果准确性；<br>

#### 三、配置文件
修改`config.py`中的配置项


**IP = '127.0.0.1'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#服务器IP<br>
**PORT = '5555'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#开启Flask服务的端口<br>
**THREAD_NUM = 5**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#线程池大小，即可同时监控的端口数<br>
**LEVEL = 'INFO'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#日志级别<br>
**BACKUP_COUNT = 30**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#保存日志的数量；日志按天分隔，即监控结果保存多长时间<br>
**LOG_PATH = 'logs'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#日志保存路径<br>
**INTERVAL = 1**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#监控时，执行命令的时间间隔；如果同时监控的端口数大于8，可设置0.8或更小<br>
**SLEEPTIME = 3**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#当端口停止后，轮询端口状态的时间间隔；当端口重启后，可自动重新监控<br>
**ERROR_TIMES = 5**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#当监控指定进程时，执行监控命令失败的次数；达到设置的次数，自动停止监控<br>
**IS_JVM_ALERT = False**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#当java应用Full GC频率过高(>1h/次)时，是否发送邮件提醒<br>
**IS_MEM_ALERT = False**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#当剩余内存低于设定值时，是否发送邮件提醒<br>
**MIN_MEM = 2**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#最低剩余内存设置，单位：G <br>
**ECHO = 0**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#当剩余内存低于设定值时，是否清理缓存；0: 不清理，1: 清理页面缓存，2:清理dentries和inodes缓存，3: 同时清理1和2<br>
**DISK = 'device1'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#磁盘号，监控指定磁盘的IO；通过`df -h 文件名`查询服务所在磁盘号<br>
**FGC_TIMES = 'FullGC.txt'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#记录每次Full GC的时间<br>
`# 如果设置了邮件提醒，以下配置必须，如果不需要邮件提醒，可不配`<br>
**SMTP_SERVER = 'smtp.sina.com'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#发送邮箱的SMTP服务<br>
**SENDER_NAME = '张三'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#发件人名字<br>
**SENDER_EMAIL = 'zhangsan@qq.com'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#发件人邮箱<br>
**PASSWORD = 'UjBWYVJFZE9RbFpIV1QwOVBUMDlQUT09'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#发件人邮箱登陆密码<br>
**RECEIVER_NAME = 'baidu_all'**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#收件人名字<br>
**RECEIVER_EMAIL = ['zhangsan@qq.com', 'zhangsi@qq.com']**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#收件人邮箱地址<br>

#### 四、运行
启动服务
   ```shell
   nohup python3 server.py &
   ```
进入监控页面

(1) 监控页面 `http://ip:port/startMonitor`<br>
   ![](https://github.com/leeyoshinari/performance_monitor/blob/master/templates/Visualize.jpg)
   
(2) 可视化页面 `http://ip:port/Visualize`<br>
   ![](https://github.com/leeyoshinari/performance_monitor/blob/master/templates/startMonitor.jpg)
 
#### 五、使用
(1) 在监控页面<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;输入端口号，点击`Start Monitor`按钮即可开始监控，点击`Stop Monitor`按钮即可停止监控；<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;点击`Get Monitor List`即可查看已经监控的所有端口；<br>

(2) 在可视化页面<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在`Type`下拉框中，可选查看端口、进程或整个系统的监控结果；<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;如果查看端口或进程的监控结果，`Num`需要输入端口号或进程号，如果查看系统监控结果，则`Num`不需要输入；<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`StartTime`和`EndTime`为查看具体时间段的监控结果；默认是最近1个小时；<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`showIO`为是否统计IO的百分位数，仅在查看端口或进程监控结果时有效；默认为1，统计IO的百分位数；<br>

#### 六、注意事项
(1) 使用`top`命令监控CPU和内存，使用`jstat`命令监控JVM内存（仅java应用），使用`iostat`命令监控磁盘IO，使用`netstat`命令根据端口查进程，使用`ps`命令查看服务启动时长。因此，服务器必须支持以上命令，如不支持，请安装。<br>

(2) 由于程序只开启一个进程，查看监控结果是一个计算密集型任务，故每次查看监控结果，监控的频率会明显变低。后续优化会单独开启一个进程用于查看监控结果；<br>

