1、MFC的fullscale属性持久化为string类型，但是配置文件为int类型，导致配置合并失败
   升级前检查chamber目录下的MFC文件是否有fullscale的持久化，如果有则修改为int类型
2、升级后互锁板断链：重新上下电
3、现场实际有2个型号的Chiller设备，软件配置只有一台，需修改配置。   830：一个Chiller 三通道，不涉及修改
现场有两种型号的Chiller，要修改xml  --方案要支持灵活配置
4、升级后互锁板通信不上，新装机腔室互锁板波特率应为2500000，库上实际为115200
5、点灯板版本太老，概率导致升级点灯板失败，导致一键升级失败
控制堆上下电后，进入IF板拉起dbg模式的sysupgrade升级点灯板，并reboot RTS解决
---规避：先四部一键升级，如果点灯失败了，重新上下电控制堆，再单独升级点灯板   ecs_upgrade -b mcu
---改进：升级前检查点灯板版本：如果是非14T版本，建议单独点灯板到14T后再进行一键升级
6、PM6开工失败，控制堆不亮。经排查是开工配置文件中RTS3口及IF3口的mac地址为空，并且chamber目录下没有持久化的开工文件，怀疑是之前升级使用了mv指令。
7、光谱仪默认持久化的IP有误，导致光谱仪未连上。标准的IP上周合入，老版本未带上，需手动规避，给光谱仪IP设置为192.168.65.15:15519，同时DetectionMethod在V6需要设置为[1,0]
8、预检查硬盘要 < 80% 以下
硬盘满，merge 配置文件失败，1.现场支撑人员不知道删哪些文件 2.预检正常，备份后磁盘满
9、DPC、DAT温控参数配置   参考SOP：温控配置SOP_20240412（830便携机中应该有）
10、ethercat零部件断连，通过日志及抓包看到MFC13之后零部件PDO写域失败，并且器件上闪红灯，根因不明确
11、TM腔MFV间歇性断连
现象：TM执行Mfv leak check流程时mfv断连，流程失败一段时间后恢复
leak check 时部件会切换至pre_op，再切换回op，通信状态变化符合预期
流程仍未执行成功。查看四部流程，流程结束，上位机有检查状态失败，需要五部进一步查看
12、互锁板告警灯一直闪烁，互锁板和rts版本不配套，5b00命令会查询告警检查，导致红灯闪烁，删除配置里5b00命令后重启服务，重启后互锁板红灯常亮, 修复方式需要对互锁板上下电（rs485_dio_conf.json）


ecs_upgrade -all	一键升级，包含RTS、IF、IO、现场单板的固件
ecs_upgrade -b rts	RTS板固件全量升级，包括imu、bios、m7、rtos、fpga
ecs_upgrade -b rts -c [component]	升级RTS指定模块，如：ecs_upgrade -b rts -c rtos
                       ecs_upgrade -b rts -c bios
ecs_upgrade -t if	多IF板并行全量升级
ecs_upgrade -b if	单个IF板固件全量升级，包括bios、rtos、fpga
ecs_upgrade -b if -c [component]	升级IF指定模块，如：ecs_upgrade -b if -c rtos
                     ecs_upgrade -b if -c bios
ecs_upgrade -b io [id]	升级指定拨码的IO板mcu、fpga
ecs_upgrade -b io [id] -c [component]	升级指定拨码的IO板的指定模块，如：
ecs_upgrade -b io 0 -c mcu
ecs_upgrade -b mcu	升级IO板mcu，升级点灯板mcu
ecs_upgrade -b dif	升级IO板fpga
ecs_upgrade -b aio	
ecs_upgrade -b dio	
ecs_upgrade -b 232	
ecs_upgrade -b sync	
ecs_upgrade -b dif cpld	升级dif板cpld
ecs_upgrade -b dio cpld	升级dio板cpld
ecs_upgrade -b mcudbg [id]	强升级指定id的IO板mcu，如：ecs_upgrade -b mcudbg 0
ecs_upgrade -b leddbg	强升级IO板灯板
ecs_upgrade -t fdbrd	一键升级所有现场单板
备注：升级现场单板依赖开工成功。
ecs_upgrade -b fdbrd [name]	升级指定现场单板，如：ecs_upgrade -b fdbrd scr_0
具体的现场单板名字可查看“/release/conf/field_board_config.json”文件的“FieldBrdName”字段的值
ecs_upgrade -b fdbrd [name] -c [component]	升级指定现场单板的指定模块，如：
ecs_upgrade -b fdbrd scr_0 -c mcu
具体的现场单板名字可查看“/release/conf/field_board_config.json”文件的“FieldBrdName”字段的值
ecs_version -all	全量查询，包括RTS所有固件版本、IF所有固件版本、在位IO板的固件版本
ecs_version -b rts	查询RTS板所有固件版本，包括bsp、hdk、imu、bios、m7、rtos、fpga、cpld、pcb
ecs_version -b rts -c [component]	查询RTS指定模块版本号，如：
ecs_version -b rts -c bsp
ecs_version -b rts -c hdk
ecs_version -b if	查询if板所有固件版本，包括bios、rtos、fpga、bsp、hdk
ecs_version -b if -c [component]	查询if指定模块版本号，如：ecs_version -b if -c bios
ecs_version -b if -c rtos
ecs_version -b io	查询当前所有在位IO板的mcu、fpga、pcb版本（dif和dio板还会显示cpld版本号）
ecs_version -t fdbrd	一键查询所有现场单板的版本信息
ecs_version -b fdbrd [name]	查询指定现场单板的版本信息
具体的现场单板名字可查看“/release/conf/field_board_config.json”文件的“FieldBrdName”字段的值
ecs_check -t pre_upgrade	升级前检查
ecs_check -t post_upgrade	升级后检查

