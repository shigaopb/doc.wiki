1、创建  创建端口映射.bat文件
2、拷贝如下内容到文件中：
net start iphlpsvc
netsh interface portproxy add v4tov4 listenaddress=10.143.232.90 listenport=2022 connectaddress=193.168.1.2 connectport=22
netsh interface portproxy add v4tov4 listenaddress=10.143.232.90 listenport=4840 connectaddress=193.168.1.2 connectport=4840
netsh interface portproxy add v4tov4 listenaddress=10.143.232.90 listenport=4841 connectaddress=193.168.1.2 connectport=4841
netsh interface portproxy add v4tov4 listenaddress=10.143.232.90 listenport=4842 connectaddress=193.168.1.2 connectport=4842


3、创建  删除端口映射.bat文件
4、拷贝如下内容到文件中：
netsh interface portproxy delete v4tov4 listenaddress=10.143.232.90 listenport=2022
netsh interface portproxy delete v4tov4 listenaddress=10.143.232.90 listenport=4840
netsh interface portproxy delete v4tov4 listenaddress=10.143.232.90 listenport=4841
netsh interface portproxy delete v4tov4 listenaddress=10.143.232.90 listenport=4842