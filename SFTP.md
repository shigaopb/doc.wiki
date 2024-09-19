netstat |grep 15519
其中第二个是工控机IP，第一个是ECS要配置的SFTP的IP
vi /etc/ssh/sshd_config
PasswordAuthentication配置为yes

sftp user@192.168.18.3



