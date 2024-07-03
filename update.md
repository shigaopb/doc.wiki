a.自学习开关：
1. 若一个recipe运行前需要关闭自学习功能：上位机开关ESCHeaterLearnedEnable 设置为 false  下位机DPC 、DAT控制器的属性ATEnable设置为0。
2. 若一个recipe前N轮开了自学习，此时ESCHeaterLearnedEnable 设置为 true   下位机 ATEnable为1，第N+1轮需要关闭自学习时：ESCHeaterLearnedEnable 设置为 false   ATEnable设置为0

System  上位机UI界面  PM5->ECS  ESCHeaterLearnedEnable

DPC控制器ATEnable开关
TempCtrl5LowerElectrode_DPC  DPC控制器ATEnable开关


b.TempCtrl5LowerElectrode_PID
Kp:10.866, 3.5, 4.3, 5, 4.74
Ti:5.583, 3, 4, 4.5, 4.73
Td: 0.96, 0.9, 1.4, 1.5, 1.17
Tf:0.21, 0.2, 0.25, 0.25, 0.4
DofB:0.664, 0.72, 0.62, 0.56, 0.634
默认：
ki：0, 0, 0, 0, 0
Kd：0, 0, 0, 0, 0
DofC：1, 1, 1, 1, 1
"LPF_Coefficient" : 1

c.TempCtrl5LowerElectrode_DPC
自学习功能验证：上位机需打开ATMode开关;"ATEnabled" : "1",
Kp:10.866, 3.5, 4.3, 5, 4.74
Ti: 5.583, 3, 4, 4.5, 4.73
Td:0.96, 0.9, 1.4, 1.5, 1.17
Tf: 0.21, 0.2, 0.25, 0.25, 0.4
Beta:0.664, 0.72, 0.62, 0.56, 0.634
DeltaTempUp:200, 200, 200, 200, 200
DeltaTempDown:200, 200, 200, 200, 200
StableCheckTolerance: 0.8, 0.8, 0.8, 0.8, 0.8
默认：
Ki：0, 0, 0, 0, 0
Kd：0, 0, 0, 0, 0
Gamma：1, 1, 1, 1, 1
Mv1：100, 0, 100, 0, 100, 0, 100, 0
Mv2：0, 0, 0, 0, 0
DcGain：1, 1, 1, 1, 1
TimeThresh：1, 1, 1, 1, 1
TempThresh： 0, 0, 0, 0, 0
TimeDelay：1, 1, 1, 1, 1
TimeLimit：10, 10, 10, 10, 10
StableCheckWindowSize：32 个25（字符型）
"LPF_Coefficient" : 1

d.TempCtrl5LowerElectrode_PIDDAT
自学习功能验证：上位机需打开ATMode开关;  "ATEnabled" : "1",
Kp:10.866, 3.5, 4.3, 5, 4.74
Ti:5.583, 3, 4, 4.5, 4.73
Td:0.96, 0.9, 1.4, 1.5, 1.17
Tf:0.21, 0.2, 0.25, 0.25, 0.4
Beta: 0.664, 0.72, 0.62, 0.56, 0.634
StableCheckTolerance:0.8, 0.8, 0.8, 0.8, 0.8
默认：
Ki：0, 0, 0, 0, 0
Kd：0, 0, 0, 0, 0
Gamma：1, 1, 1, 1, 1
FFWaitTime：0, 0, 0, 0, 0
FFSteadyMV：0, 0, 0, 0, 0
FFChangeTime：100, 0, 100, 0, 100, 0, 100, 0
FFChangeSegmentNum：0, 0, 0, 0, 0
FFChangeMV：1, 1, 1, 1, 1
StableCheckWindowSize：32 个25 （字符型）
"LPF_Coefficient" : 1
