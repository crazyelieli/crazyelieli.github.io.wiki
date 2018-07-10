1、新建蓝图类，选择Character父类。选择玩家角色模型，并调整好位置。<br>
2、控制角色，选择player blueprint -> self组件 -> Details -> Pawn -> Auto Possess Player -> Player 0<br>
3、添加默认状态下的动画：新建Animation BluePrint，选择对应骨骼。<br>
* 选择Idle动画序列
4、控制人物前后左右行走，上下左右转向：
* 添加事件：project setting -> input -> axis mappings 设置四个事件：前后、左右、上下转向、左右转向。
* 添加事件处理函数：player blueprint -> event gragh -> InputAxis
* 对于行走：InputAxis -> Add Movement Input。其中获取player面朝方向是Get Controller Rotation。将方向转换为Vector是Get Forward Vector。
* 对于左右转向：InputAxis -> Add Controller Yaw Input
* 对于上下转向：InputAxis -> Add Controller Pitch Input