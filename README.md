# TADynamics
## 模型库简介
TADynamics车辆动力学模型库包括整车系统模型，如悬架模型、轮胎系统、转向系统等，应用于车辆动力学性能分析，如操稳性。可前往同元官网[下载]。


## 版本说明
**V1.1.6，2022.12.23**
- 修改制动系统输入制动力时，制动扭矩的计算公式

**V1.1.5，2022.12.03**
- 在轮胎模型增加一个平衡y向扭矩的模块，保证轮胎在转向节处无y向扭矩
- 增加基于查表的KC特性的悬架，详情见TADynamics.Vehicle.Suspension.LUT_KC

**V1.1.4，2022.09.21**
- 修复轮胎参数data02修改无法传递至六分力计算部分
- 重新定义轮胎的坐标系
- 轮胎轮心作用至车身增加My，具体见TADynamics.Vehicle.Wheels.Template.Internal.ForceApplication

**V1.1.3，2022.08.04**
- 修改MF计算公式，满足QSY1=0 and QSY2=0 的工况：My = -sign(Omega) * R0 * (SVx + Kx * SHx) 改为 My = -sign(Omega) * R0 * (SVx + Kx * SHx)
- 修改魔术轮胎六分力的参考坐标系，原先Z方向为沿着轮胎Z向，现Z方向改为垂直于地面Z向
- 将轮胎读取文件的方式改为loadResource，满足导出FMU的时候，一起将文件打包
- 修改轮胎计算有效半径时，外部文件未起作用

**V1.1.2，2022.06.28**
- 把svg中文名去掉

**V1.1.1，2022.06.23**
- 修改TADynamics.Examples中的例子，轮胎采用2002
- 新增加基于Pacjeka2002轮胎模型，见TADynamics.Vehicle.Wheels.WheelModel.Wheel_Pac2002，默认不从外部文件读取参数
- 优化闭环驾驶员模型
- 路径编辑模式，用户仅需要定义路径的x y v（路径点的xy坐标和该位置的速度），相邻点之间采用akima插值
- 增加环形绕岛工况
- 增加可视化，目前仅可视化规划的路径
- 优化制动系统的ABS和ESC控制，当设置为false时，控制策略直接不起作用，即不参与仿真计算
- 除了ESCDemo外，其他Demo演示不依赖液压制动系统

**V1.1.0，2022.05.31**
- 增加查表制动系统（见TADynamics.Vehicle.BrakeSystem.System.TabledBrake）
- 增加闭环驾驶员模型（可通过编辑路径，驾驶员根据编辑的路径驾驶车辆，见TADynamics.Drivers.CloseloopDrivers.Examples）

**V1.0.3，2022.05.28**
- 增加Examples中的例子文档说明
- 增加模型库关键组件的文档说明-应用场景/功能描述：介绍组件的用法
- 增加轮胎模型功能：通过参数面板选择轮胎与道路信息交互的类型，可通过菜单栏配置
- 修复Pac2002版本，制动至0时，计算效率很慢的问题

**V1.0.2，2022.04.07**
- 增加魔术方程2002参数可通过外部文件读取参数
- 增加魔术方程纵向/侧向纯滑移的计算方式（通过Mode选择）
- 增加KC特性以表格输入的悬架模型（见TADynamics.Vehicle.Suspension.FrontSuspension.Susp1Dof.Susp1DOFTabled）
- 增加驾驶员模型
- 增加道路模型
- 在v1.0.1基础上增加修改整车模型框架架构
- 源码开放更新（开放复制权限）

**V1.0.1，2022.03.03**
- 在v1.0.0基础上增加了魔术轮胎参数
- 增加轮胎模型255/55-R18和205/55-R16

**V1.0.0，2022.01.28**
- 首次发布

## 使用许可
本模型库版权由苏州同元软控技术有限公司版权所有，未经许可，不得用于商业用途。如需在MWORKS.Sysplorer桌面端使用，请[申请]使用许可。


[申请]:<https://tongyuan.cc/license>
[下载]: <https://tongyuan.cc/download?scroll=2600#downloadTab-124>

