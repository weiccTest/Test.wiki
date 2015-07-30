* Welcome to the Test wiki!
* ##一、使用ps查看进程的资源占用
* ps -aux
* 查看进程信息时，第三列就是CPU占用。

* [nemo@localhost ~]$ ps -aux | grep my_process
* Waroot      4662  0.0  0.0 258872 10192 ?        SN   Apr18   1:37 /usr/bin/python -tt /usr/sbin/yum-updatesd
* 每一列含义如下
* USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND
* 即my_process进程当前占用cpu 3.4%, 内存0.9%
* ## 二、top动态查看系统负荷
* top -n 1
* 显示后退出
* [nemo@localhost ~]$ top -n 1
* top - 13:59:04 up 103 days,  5:53,  1 user,  load average: 0.50, 0.53, 0.51
* Tasks: 607 total,   1 running, 601 sleeping,   0 stopped,   5 zombie
* Cpu(s):  2.9%us,  0.7%sy,  0.0%ni, 96.2%id,  0.1%wa,  0.0%hi,  0.1%si,  0.0%st
* Mem:  24676764k total, 21585444k used,  3091320k free,  1283820k buffers
* Swap:  8474276k total,    11620k used,  8462656k free,  4207720k cached

* 1、获取cpu占用情况
* [root@localhost utx86]# top -n 1 |grep Cpu
* Cpu(s):  2.9%us,  0.7%sy,  0.0%ni, 96.2%id,  0.1%wa,  0.0%hi,  0.1%si,  0.0%st
* 解释：2.9%us是用户占用cpu情况，0.7%sy,是系统占用cpu情况
* 得到具体列的值：
* [weicc@navdev ~]$ top -n 1 |grep Cpu | cut -d "," -f 1 | cut -d ":" -f 2
*  0.6%us
* [weicc@navdev ~]$ 
* [weicc@navdev ~]$ top -n 1 |grep Cpu | cut -d "," -f 2
*   0.4%sy
* [weicc@navdev ~]$ 

* 2、获得内存占用情况
* [weicc@navdev ~]$  top -n 1 |grep Mem
* Mem:  12195072k total, 11826604k used,   368468k free,   663276k buffers
* [weicc@navdev ~]$ 

* 获得内存情况指定列
* [weicc@navdev ~]$ top -n 1 |grep Mem | cut -d "," -f 1 | cut -d ":" -f 2
*   12195072k total
* [weicc@navdev ~]$ 
* [weicc@navdev ~]$ top -n 1 |grep Mem | cut -d "," -f 2
*  11822780k used
* [weicc@navdev ~]$ 

* ## 三、编程实现
* 现在可以通过程序将cpu使用率、内存使用情况保存到文件中
* test.cpp
* vi test.cpp

* `#include`
* `#include`
* `#include`
* `int main()  `
* `{  `
* `system("top -n 1 |grep Cpu | cut -d \",\" -f 1 | cut -d \":\" -f 2 >cpu.txt");  `
* `system("top -n 1 |grep Cpu | cut -d \",\" -f 2 >>cpu.txt");  `
* `system("top -n 1 |grep Mem | cut -d \",\" -f 1 | cut -d \":\" -f 2 >>cpu.txt");  `
* `system("top -n 1 |grep Mem | cut -d \",\" -f 2 >>cpu.txt");  `
* `return 0;  `
* `}  `
* 编译、运行：
* g++ test.cpp
* ## 四、硬盘使用率编程实现
* 1.硬盘使用率 命令df -lh
