1、创建linux用户
useradd -m public -d /cloud/common
-m输入用户名，-d指定用户工作目录
2、  passwd public
输入用户public的密码

3、为linux用户创建对应的samba用户
smbpasswd -a public
添加samba用户public
修改samba配置文件
vim /etc/samba/smb.conf
添加用户和设置共享路径和权限
/////////////////////////////////////////
[public]

comment = Share Only

path = /cloud/common

public = no

available = yes

writeable = yes

valid users = public

create mask = 0664

directory mask = 0775

browseable = yes

display charset = UTF-8

unix charset = UTF-8
////////////////////////////////////////////////////
重新启动samba服务器
service smb restart





linux下如何完全删除用户
方法一：使用 userdel -r xiaoluo命令删除。

方法二：
先使用userdel xiaoluo 删除账户和组的信息，再使用【find / -name "*xiaoluo*"】查找所有于该用户的相关文件，在使用rm -rf 删除








