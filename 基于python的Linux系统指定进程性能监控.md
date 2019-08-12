&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;监控Linux服务器的工具、组件和程序网上有很多，但是一台服务器上会有很多进程同时运行，特别是做性能测试的时候，可能一台服务器上部署多个服务，如果只监控整个服务器的CPU和内存，当某个服务出现性能问题时，并不能有效准确的定位出（当然通过其他工具也可以实现），因此，很有必要只监控指定的进程。需求明确了，于是动手撸了一个性能监控脚本。

#### 一、整体思路
1、为了方便的启动监控和停止监控，在想查看监控结果的时候随时查看监控结果，用flask开启了一个服务，通过发送get请求可以随时启停监控和查看监控结果。<br>
2、针对控制是否监控cpu、内存、IO和句柄，开启多线程监控。<br>
3、为了减少对其他组件的依赖，将监控结果写到日志中。<br>
4、为了方便查看监控结果，直接将结果以html方式返回。<br>
![在这里插入图片描述](https://img-blog.csdnimg.cn/2019080222383635.PNG)<br>

#### 二、配置文件
config.py

```
# server
IP = '127.0.0.1'
PORT = '5555'

# monitor config
LEVEL = 'INFO'  # log level
BACKUP_COUNT = 7    # log backup counter
LOG_PATH = 'logs'   # log path

INTERVAL = 0.5
SLEEPTIME = 3   # interval, when stopping monitor, polling to start monitor when satisfying condition.

IS_IO = True    # Whether monitoring IO
IS_HANDLE = False   # Whether monitoring handles

DISK = 'device1'   # Which disk your application runs.

# html
HTML = '<html><body>{}</body><html>'
ERROR = '<p style="color:red">{}</p>'
HEADER = '<div id="header"><h2 align="center">Performance Monitor (pid={})</h2></div>'
ANALYSIS = '<div id="container" style="width:730px; margin:0 auto">{}</div>'
```
IP和PORT：开启服务的服务器IP和端口，必须和所监控的服务在同一台服务器上；<br>
BACKUP_COUNT：默认为7，即只保留7天监控结果；<br>
INTERVAL：两次监控的时间间隔，默认为0.5s，主要用于cpu和内存监控；<br>
IS_IO：是否监控IO；<br>
IS_HANDLE：是否监控句柄；<br>
DISK：磁盘号，如果监控IO，需要输入磁盘号，通过df -h 文件名查看当前文件挂在哪个磁盘下；<br>


#### 三、接口和服务
server.py
```
server = Flask(__name__)
permon = PerMon()
# 开启多线程
t = [threading.Thread(target=permon.write_cpu_mem, args=())]
if cfg.IS_IO:
    t.append(threading.Thread(target=permon.write_io, args=()))
if cfg.IS_HANDLE:
    t.append(threading.Thread(target=permon.write_handle, args=()))
for i in range(len(t)):
    t[i].start()

# 开始监控
# http://127.0.0.1:5555/runMonitor?isRun=1&type=pid&num=23121&totalTime=3600
@server.route('/runMonitor', methods=['get'])
def runMonitor():......

# 画监控结果图
# http://127.0.0.1:5555/plotMonitor?type=pid&num=23121
@server.route('/plotMonitor', methods=['get'])
def plotMonitor():.......

server.run(port=cfg.PORT, debug=True, host=cfg.IP)  # 开启服务
```
通过在浏览器地址栏输入对应的url，即可启停监控和查看监控结果<br>
url传参：<br>
1、开始监控<br>
http://127.0.0.1:5555/runMonitor?isRun=1&type=pid&num=23121&totalTime=3600<br>
isRun：1为开始监控，0为停止监控；<br>
type和num：type=pid时，表明num为进程号，type=port，表明num为端口号；可以同时监控多个端口或进程，多个端口或进程用英文逗号隔开；<br>
totalTime：为监控总时间，单位为秒；如果不传入totalTime，则默认一直监控；<br>

2、查看监控结果<br>
http://127.0.0.1:5555/plotMonitor?type=port&num=23121&startTime=2019-08-03 08:08:08&duration=3600<br>
type和num：type=pid时，表明num为进程号，type=port，表明num为端口号；<br>
startTime：查看监控结果开始时间；<br>
duration：查看监控结果的时长，单位为秒；<br>
如果不传startTime和duration，则默认查看最近一次开始监控以来的所有结果；如果需要查看某一段时间内的监控结果，则需要传startTime和duration，查看监控结果的时间范围为从startTime开始到startTime+duration为止。<br>
`注：如果在查看监控结果输入的一段时间内，服务被重启过，则进程号会有变化，此时仍输入重启前的进程号，则只能查看对应进程号在对应时间段内的监控结果。一般情况下，端口号不会轻易变化，建议查看监控结果时输入端口号。`<br>


#### 四、监控
performance_monitor.py
使用`top`命令监控CPU和内存，使用`jstat`命令监控JVM内存（仅java应用），使用`iotop`命令监控进程读写磁盘，使用`iostat`命令监控磁盘IO，使用`lsof`命令监控句柄数，使用`netstat`命令根据端口查进程，使用`ps`命令查看服务启动时长。因此，服务器必须支持以上命令，如不支持，请安装。<br>
`注：由于进程可以开启多个线程，在查看进程的IO时，是看不到任何IO；而查看进程开启的某个线程IO时，是可以看到IO的，但是线程是一直是在变化的；故目前暂不支持监控指定进程IO的。`


#### 五、查看监控结果
draw_performance.py<br>
1、分别画CPU图、内存和JVM图、IO图和句柄数图；<br>
2、为方便统计CPU和IO使用情况，计算百分位数；<br>
3、为方便统计垃圾回收信息，计算java应用的ygc、fgc，以及各自的频率。<br>

#### 六、扩展函数
extern.py 有两个功能

1、端口转进程
```
try:
   result = os.popen(f'netstat -nlp|grep {port} |tr -s " "').readlines()
   res = [line.strip() for line in result if str(port) in line]
   p = res[0].split(' ')
   pp = p[3].split(':')[-1]
   if str(port) == pp:
      pid = p[-1].split('/')[0]
except Exception as err:
   logger.logger.error(err)
```

2、查找包含监控结果的日志<br>
整体思路：<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;（1）根据输入的开始时间和结束时间，查找包含这段时间的所有日志文件；<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;（2）根据查找出来的日志文件，找出包含监控结果的所有日志；<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;（3）画图的时候遍历找出的所有日志。<br>

<br>

项目地址：https://github.com/leeyoshinari/performance_monitor

欢迎大家提出改进意见。

（~~ 完 ~~）


