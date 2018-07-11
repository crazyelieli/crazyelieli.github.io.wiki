1、新建蓝图类，选择Character父类。选择玩家角色模型，并调整好位置。<br>
2、控制角色，选择player blueprint -> self组件 -> Details -> Pawn -> Auto Possess Player -> Player 0<br>
3、添加默认状态下的动画：新建Animation BluePrint，选择对应骨骼。<br>
* 选择Idle动画序列，连接Result。
* 将动画蓝图与角色蓝图相关联，选择player blueprint -> mesh组件 -> Details -> animation-> anim calss

4、控制人物前后左右行走，上下左右转向：
* 添加事件：project setting -> input -> axis mappings 设置四个事件：前后、左右、上下转向、左右转向。
* 添加事件处理函数：player blueprint -> event gragh -> InputAxis
* 对于行走：InputAxis -> Add Movement Input。其中获取player面朝方向是Get Controller Rotation。将方向转换为Vector是Get Forward Vector。
* 对于左右转向：InputAxis -> Add Controller Yaw Input 。如果未生效，则需要勾上 self组件 -> details > pawn -> use controller rotation yaw
* 对于上下转向：InputAxis -> Add Controller Pitch Input 。如果未生效，则需要勾上 self组件 -> details > pawn -> use controller rotation pitch
5、角色蓝图中添加camera组件
* palyer blueprint -> add component -> camera

6、添加、使用挂点
* 添加挂点：点击动画序列 -> skeleton tree -> 选中节点 -> 挂件add socket -> preview调整角度 -> 在skeleton页面保存
* 使用挂点：蓝图类 -> add component添加要挂的模型组件 -> 将组件放在mesh下面 -> 点击新添加的component details  socket 选择挂点名称-> 将location和rotation都设为0

7、添加默认和奔跑状态下的动画转化
* 新建blend space：右键 -> animation -> blend space 1D
* 将idle和run动画序列拖进去，并设置一个变量和该变量的参数，保存
* 在蓝图类中将新建的动画序列代替idle，并获取变量值。可能用来的节点有：Event BluePrint Update Animation、Try Get Pawn Owner、Get Velocity、VectorLength

8、添加开火的动画<br>
添加蒙太奇播放<br>
* 新建animation montage，添加run动画序列，设置为循环，并选择分组。
* 在animation blueprint,添加插槽slot（如slot 'default slot'）

添加鼠标点击左键事件
* 添加事件：project settings -> input -> action mappings -> left mouse button
* 蓝图类event graph设置事件，用到的节点有：left mouse button、play anim montage、stop anim montage

9、添加枪火特效
* 蓝图类中添加一个组件，放在枪口前面，用来表示特效的位置。
* 当触发left mouse button的pressed事件时，连接节点Spawn Emitter Attached，生成特效组件，并返回。将return value导线出来，选择Promote to Varrable,存在一个变量里，同来松开左键时关闭特效。
* 松开左键时关闭特效：当触发left mouse button的released事件时，连接节点DestroyComponent，该节点连接刚才生成的变量，等同于删除特效组件。

10、