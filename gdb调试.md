gdb attach 线程ID
退出gdb调试：detach
i thread   查看有哪些线程
thread apply all bt   查看所有线程堆栈
gdb地址断点： b *0xfffffff
http://www.cppblog.com/baby-fly/archive/2011/12/16/121395.html

https://www.kancloud.cn/wizardforcel/gdb-tips-100/146728


gdb attach某个进程后，如需退出gdb，需要使用命令detach解除附加进程