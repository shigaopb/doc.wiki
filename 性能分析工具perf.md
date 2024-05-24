1. 安装perf：perf通常随着Linux内核一起发布，可以通过包管理器进行安装。在Ubuntu上，可以使用以下命令安装：

   ```
   sudo apt-get install linux-tools-common linux-tools-generic linux-tools-`uname -r`
   ```

2. 运行perf：perf可以通过命令行运行，例如：

   ```
   perf record ./myapp
   ```

   这将运行myapp，并记录其性能数据。

3. 分析性能数据：一旦perf记录了性能数据，可以使用perf report命令来分析数据并生成报告。例如：

   ```
   perf report
   ```

   这将生成一个报告，其中包含有关应用程序性能的详细信息，例如CPU使用率、内存使用情况等。

4. 使用perf分析特定事件：perf还可以用于分析特定事件的性能，例如CPU缓存命中率或指令执行次数。可以使用perf stat命令来分析这些事件。例如：

   ```
   perf stat -e cache-misses ./myapp
   ```

   这将运行myapp，并记录缓存缺失事件的数量，并在完成后生成报告。


指令：-c 多少次采样一次   -F  1s采多少次
perf record -e cycles -c 100000 ./myapp
perf record -e cycles -F 100 ./myapp

perf script
`perf script`是Linux系统上的一个性能分析工具，用于将perf工具生成的二进制数据文件转换为可读性更好的文本格式。它可以将perf记录的事件转换为函数调用堆栈，以及每个函数调用的执行时间和其他性能指标。这些信息可以用于分析系统性能瓶颈和优化应用程序。
使用`perf script`命令需要先使用`perf record`命令来记录系统性能数据。例如，以下命令将记录CPU周期计数器事件并将结果保存到perf.data文件中：
```
$ sudo perf record -e cycles -o perf.data -- <command>
```
然后，可以使用`perf script`命令将perf.data文件转换为文本格式：
```
$ perf script -i perf.data > perf.txt

perf record -g ./myapp    显示函数调用栈


perf stat:查看程序运行时各种统计事件的整体情况，为自顶向下
常用参数：-e 指定性能事件，-a 显示所有cpu上的性能统计信息，-C 显示在指定CPU上的性能统计信息，-p 指定进程PID，-t 指定线程TID，-g 记录函数间的调用关系，-K 隐藏内核统计信息，-U 隐藏用户空间的统计信息  sleep 采集多少秒性能数据


火焰图工具：FlameGraph (y轴表示调用栈，顶部是正在执行的函数，下方是父函数；x轴表示抽样数，函数在X轴占据的宽度越宽，表示被调用到的次数越多，即执行时间越长) 火焰图就是看顶层的哪个函数占据的宽度总和最大。出现“平顶”或者“密集分布”，则该函数需要考虑进行优化
生成火焰图命令：./stackcollapse-perf.pl script.unfold > script.fold
               ./flamegraph.pl script.fold > perf.svg