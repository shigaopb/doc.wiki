发包
tcpdump -i ecseth4 ether host 66:22:26:20:00:02 and ether[14] == 0x04 and ether[20] == 0xea
收包
tcpdump -i ecseth4 ether host 66:22:26:20:00:02 and ether[14] == 0x84 and ether[30] == 0xea


The positions of the cylinder do not change