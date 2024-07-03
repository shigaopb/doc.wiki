1、检查下三块RTS单板接大交换机的网口速率是否是1000M（命令：ethtool ecseth1）
2、注意：HV和互锁板 不要升级   
     ---一键升级怎么不升HV和互锁板：参考《UpgradeTool升级工具指导手册.docx
UpgradeTool _spc140B104.rar》
3、互锁板波特率收编问题：这次暂不排计划，先收编完海阳工厂
     ---互锁板波特率要注意：UA ITL前端驱动节点，value属性(复机用例)

4、一键升级要做的准备动作：
1）一键升级手册（升级前预检）：升级检查checklist.xsl
2）Buglist，提前排查，做规避：https://onebox.huawei.com/v/e924d7cc53b3cdcdb0d9e708db7f5044?type=0&sheet=V6&time=1719234300003
3）14TB085 -->14TB104：中间带了哪些问题：
   ---DPC、DAT温控参数配置	   
   ---措施：参考SOP：温控配置SOP_20240412（830便携机中应该有）

5、升级后：
1）复机用例