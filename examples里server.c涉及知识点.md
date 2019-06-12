### 1. Getopt()函数简单使用
https://mayunxi.github.io/2019/06/getopt()%E5%87%BD%E6%95%B0%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8/
### 2. sysconf(_SC_NPROCESSORS_ONLN)获取cpu核心数
### 3. Linux进程模型——回话和进程组(创建daemon(守护进程)进程)
https://www.jianshu.com/p/d953cac76de9
### 4. pid=1 ：init进程，系统启动的第一个用户级进程，是所有其它进程的父进程，引导用户空间服务。
### 5. ./server进程情况
```
stfz@stfz-desktop:~/myworkspace/github/st-study/obj$ ps -axjf
 PPID   PID  PGID   SID TTY      TPGID STAT   UID   TIME COMMAND
1552  16425 16424 16424 ?           -1 S     1000   0:00          \_ ./server -l
16425 16426 16424 16424 ?           -1 S     1000   0:00              \_ ./serve
16425 16427 16424 16424 ?           -1 S     1000   0:00              \_ ./serve
16425 16428 16424 16424 ?           -1 S     1000   0:00              \_ ./serve
16425 16429 16424 16424 ?           -1 S     1000   0:00              \_ ./serve
```
### 6.在Ubuntu 14.04 64bit上编译并研究State Threads网络线程库源码
https://blog.csdn.net/tao_627/article/details/45788013