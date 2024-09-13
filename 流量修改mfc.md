1、factor<1场景：
假设MFC物理fullscale: 100, 校准后calibrationFulscale:90, factor: 0.9
此时若用户下发100时-->四部计算流量（fullscale/factor）值：100/0.9=110->下发给MFC部件，MFC实际流量：100

当前四部校验证逻辑（逻辑有问题）：
if (实际流量110<fullscale) //110>100，校验失败

四部校验条件需修改结论：
if (实际流量110<fullscale) ->if(实际流量110<=(fullscale/factor) && < maxoverwrite) 

2、factor>1场景：
假设MFC物理fullscale: 100, 校准后calibrationFulscale:110, factor: 1.1
此时用户下发100时-->四部计算流量（fullscale/factor）值：100/1.1=90->下发给MFC部件，MFC实际流量：100

校验条件需修改结论：
if (实际流量90<fullscale) ->if(实际流量90<=(fullscale/factor) && < maxoverwrite) 