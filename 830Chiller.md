Chiller1需要绑定CW--》配置项，gateWay2，ID-》0
Chiller2需要绑定FP--》配置项，gateWay，ID-》0
Chiller3需要绑定LE--》配置项，gateWay，ID-》1


Origin:
Chiller1(GW_0) >CW(GW_0)。
Chiller2(GW_1) ->FP(GW_1)
Chiller3(GW2_0) >LE(GW2_0)
Now:
Chiller1(GW_0)->FP(GW_1)
Chiller2(GW_1)-> LE(GW2_0)
Chiller3(GW2_0)->CW(GW_0)
修改方法:·
现在实际CW由GW2_0控制,但是软件上需要Chiller1节点来控制cw,所以Chiller1需要绑定GW2_0
现在实际FP由GW_0控制,但是软件上需要Chiller2节点来控制FP,所以Chiller2需要绑定GW_0
现在实际LE由GW_1控制,但是软件上需要Chiller3节点来控制LE,所以Chiller3需要绑定GW_1