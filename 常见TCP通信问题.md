1、系统接口send()最后一个参数flags未置成MSG_NOSIGNAL，导致进程退出


send接口原型：ssize_t send(int sockfd, const void *buf, size_t len, int flags);

影响：当使用 TCP 连接进行数据传输时，如果在连接已关闭的情况下尝试发送数据，操作系统会向发送进程发送一个 SIGPIPE 信号。默认情况下，如果进程没有捕获该信号或忽略该信号，进程就会被操作系统终止。



2、系统接口socket()未设置成非阻塞，导致线程/定时器阻塞，影响其他业务功能


socket接口原型：int socket(int domain, int type, int protocol);

正确示例：socketFd = socket(PF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);

影响：socket本身未设置成非阻塞，且若服务端不可达，会导致系统接口connect()、send()、recv()为阻塞式连接、阻塞式发送、阻塞式接收，阻塞同一个线程内或定时器内的其他任务。具体阻塞时间与cat /proc/sys/net/ipv4/tcp_syn_retries文件中配置的重试次数有关，阻塞时间最少可达秒级别，最大可达分钟级别



3、系统宏FD_SET(socketFd, &writeFd)第一个入口参数大于1024，导致进程segmentfault


影响：select最多可以监控1024个操作符，若socketFd大于1024，会导致数组writeFd数组越界，导致进程segmentfault

修改：需对入参socketfd做校验保护



4、系统接口select()最后一个参数超时时间是出参，会逐渐消耗（减小）timeout的值，最终使得 select的超时时间最终变为零，导致connect()执行失败


select接口原型：int select(int maxfdp1, fd_set *readset, fd_set *writeset, fd_set *exceptset,struct timeval *timeout);

影响：若传入的timeout是handle内的指针，每执行一次select(),会使得timeout的值减小本次select的时间，最终会导致timeout为零，因为connect()需要时间，所以当select超时时间为零时，会导致connect()执行一直失败

修改：采用局部变量传参，每次执行select前对timeout重新复制



5、系统接口connect()在socket为阻塞情况下，若服务端和客户端ip处于同一网段，则会阻塞连接；若服务端和客户端ip处于不同网段，则立即返回失败


connect接口原型：int connect(int sockfd, const struct sockaddr* server_addr, socklen_t addrlen);

影响：当服务端和客户端ip处于同网段，且socket为阻塞式，若服务端不可达，则connect()会阻塞连接，直到达到系统超时时间（见系统文件cat /proc/sys/net/ipv4/tcp_syn_retries）

修改：将socket改为非阻塞，由于connect()执行需要时间，采用select超时机制来保证连接成功



6、建议不要对同一个套接字文件描述符socketFd并发操作，例如系统接口connect()、send()、recv()、close()、shutdown()等对socketFd进行并发操作


影响：并发可能会导致拿到的socketFd是非预期值，使得系统接口执行失败、segmentfault、阻塞等

修改：对socketFd进行加锁或者进行校验



7、系统接口errno错误码EINTR和EAGAIN的产生的原因及后处理


EINTR产生的原因：如果进程在一个慢系统调用(slow system call)中阻塞时，当捕获到某个信号且相应信号处理函数返回时，这个系统调用不再阻塞而是被中断，就会调用返回错误（一般为-1）&&设置errno为EINTR（相应的错误描述为“Interrupted system call”）

EINTR解决的方法：重启被中断的系统调用、安装信号时设置 SA_RESTART属性、忽略信号



EAGAIN产生的原因：非阻塞的系统调用，由于资源限制/不满足条件，导致返回值为EAGAIN

EAGAIN解决的方法：对非阻塞socket而言，EAGAIN不是一种错误，不用管它，下次循环接着recv就可以



参考：https://blog.csdn.net/Windgs_YF/article/details/94559501?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522171263147416800184193361%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=171263147416800184193361&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-94559501-null-null.142^v100^pc_search_result_base6&utm_term=Linux%20EINTR&spm=1018.2226.3001.4187



8、系统接口connect()返回失败的常见原因


原因1：对端IP或者端口设置错误

解决方法：检查IP或者端口配置



原因2：对端零部件关机或者下电

解决方法：重新开机或者上电



原因3：connect()连接需要耗时，select超时时间过短

解决方法：优化select超时时间



9、系统接口close()调用前需调用shutdown


影响：当阻塞式socket处于写状态时断开网络，由于新数据无法发送到服务端，写一直处于阻塞状态。当socket处于写状态时，由于缓冲区可用空间不足新数据大小，并且缓冲区数据无法发送，所以缓冲区可用空间无法增加，导致写一直阻塞。而且处于睡眠状态的读写操作只有通过指定条件才能唤醒，close关闭socket并不能发送唤醒条件。读写会持续阻塞。



解决方法：在调用close关闭socket之前增加调用shutdown(fd, SHUT_RDWR)或者将socket设置成非阻塞式



SHUT_RD : 将连接上的读通道关闭，此后进程将不能再接收到任何数据，接收缓冲区中还未被读取的数据也将被丢弃，但仍然可以在该套接字上发送数据。

SHUT_WR : 将连接上的写通道关闭，此后进程将不能再发送任何数据，发送缓冲区中还未被发送的数据也将被丢弃，但仍然可以在该套接字上接收数据。

SHUT_RDWR : 读、写通道都将被关闭。





10、系统宏MSG_DONTWAIT使用说明


MSG_DONTWAIT：本标志在无需打开相应套接字的非阻塞标志的前提下，把单个 I/O 操作临时指定为非阻塞，接着执行 I/O 操作

