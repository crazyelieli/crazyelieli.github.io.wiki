### Static Mesh和Geometry
|概念|特点|对比|
|--|----|----|
|Static Mesh|1、美术人员制作的静态3D模型。2、在3DSMax等软件中制作，可以很复杂。3、导入到ue4中，不能修改。|Static Mesh性能更好，适用于正式产品中|
|BSP/Geometry|1、Binary Space Partitioning 二叉空间划分。2、UE4提供，相对简单。3、可以直接修改各种属性|BSP用于迅速搭建原型，验证想法|
### 光线
* <strong>天光（sky light）</strong>：模仿大气层的折射，让没有被太阳光照的地方也有稍微的光线。
* <strong>改变光源方向</strong>：通过旋转光源改变。
* <strong>光线需要构造（build）</strong>：构造光线才能去除preview字样，将光线信息保存起来，可以达到优化游戏的效果。一旦光线信息改变，例如改变光照方向，那么就需要重新build光线。
* <strong>将点光源设置为Static</strong>：不会影响角色影子，点光源一般用来修饰背景。
### Trigger
Trigger要想和其他Actor发生Hit，需要设置为Block All。
### Simulation Generates Hit Event
若想触发Actor的OnActorHit事件，需要勾选上Actor的Simulation Generates Hit Event。
### Simulate Physics和Enable Gravity
给一个Actor设置Simulate Physics，即给该Actor加上物理效果。如果想要将位于半空中的Actor在游戏开始时受重力影响掉落，则还需要勾选该Actor的Enable Gravity开启重力。
### Event Tick的Delta Seconds
相同时间内，不同设备Event Tick事件的执行次数不一样，此时可以利用Event Tick的Delta Seconds解决这个问题。
### 绘制线条Draw Debug Line
* 原理：通过 向量V(A) + 向量V(B) * 长度Length。求一个线段的终点坐标可以由该线段的起点坐标加上该线段的单位向量和长度的乘积。
* Start Point(Vector): 向量V(A)
* End Point(Vector)：向量V(B) * 长度Length
### Break Hit Result的Impact Point和Impact Normal
* Impact Point：碰撞点
* Impact Point和Impact Normal结合可以确定碰撞产生效果的方向(如角色喷血的方向)：Impact Point(V(A)) + Impact Normal(V(B)) * Length
### 挖去某个空间
将Geometry的Brush Settings中的Brush Type设置为<strong>Subtractive</strong>，此时将会挖去该Geometry占有的空间。
### 给Static Mesh添加碰撞
点击上面菜单Collision中的Add Simplified Collision
### 锁住Static Mesh的X、Y、Z轴，不让其移动
勾选Static Mesh的Physics组件中的Constraint的lock position
### LineTraceByChannel和Impact Normal
* LineTraceByChannel：沿着开始位置和结束位置之间的方向发射射线，返回碰撞结果。
* Impact Normal：碰撞反弹方向的单位向量。
> 通过LineTraceByChannel和Impact Normal可以确定Actor垂直于地面的方向。再结合<strong>Add Impulse</strong>可以给Actor一个垂直于地面的推力。
### Static Mesh自动生成碰撞体
Show Collision -> Auto Convex Collision -> Apply
### Get Unit Direction Vector
从起始Vector到结束Vector，生成单位向量，表明方向。
### Cast To XXX
可以用来判断为XXX类型，如Actor。
### Set Physics Linear Velocity
设置一个线性、直线的速度。
### Static Mesh的碰撞体
Static Mesh的碰撞体只要在Static Mesh设置block all的时候才有效果，能阻挡其他actor。设置成Overlap的时候会穿过。
### 把资源从一个工程复制到另一个工程，并且会复制这个资源依赖的其他文件。
资源右键 -> Asset Actions -> Migate -> 其他工程的content文件夹下
### 控制角色（视角）
Pawn -> auto prossess player -> player 0
### Get Control Rotation
获得人物的朝向
### Get Forward Vector和Get Right Vector
Get Forward Vector：将rotator转化为Vector。
Get Right Vector：将rotator向右旋转90度，再转化为Vector。
### FPS控制人物前后左右行走和转向
![](http://m.qpic.cn/psb?/V14U4tam3uhDAZ/0YrWJK026qIog2elkEAFp5R2nwyaWlNKe*wxfzlhxy8!/b/dGYBAAAAAAAA&bo=fQIFAgAAAAADB1o!&rf=viewer_4)

<strong>1、左右转向</strong>
* 添加输入事件：Edit -> Project Settings -> input -> Axis Mappings -> Mouse X
* 蓝图中事件执行：添加事件InputAxis Turn，事件执行函数是Add controller Yaw Input。
![](http://m.qpic.cn/psb?/V14U4tam3uhDAZ/lHrek0mAx5bH*kUV.n9IZQTB02ng0YsVaQRdE*ZYUnU!/b/dDABAAAAAAAA&bo=8wG2AAAAAAADB2Y!&rf=viewer_4)

<strong>2、上下转向</strong>
* 添加输入事件：Edit -> Project Settings -> input -> Axis Mappings -> Mouse Y -> Scale设-1
* 蓝图中事件执行：添加事件InputAxis LookUp，事件执行函数是Add controller Pitch Input。
![](http://m.qpic.cn/psb?/V14U4tam3uhDAZ/G0.RhqQOJWIYbamlCETyqH5xmR0PTmeEA1gmS3lk4PM!/b/dDABAAAAAAAA&bo=IQK5AAAAAAADB7g!&rf=viewer_4)
* 勾选蓝图类中角色的pawn组件中的use controller rotation pitch。让角色跟着控制一起旋转角度。
* 蓝图类中添加camera组件。加在角色后面。

<strong>3、前后行走</strong>
* 添加输入往前行走事件：Edit -> Project Settings -> input -> Axis Mappings -> W
* 添加输入往后行走事件：Edit -> Project Settings -> input -> Axis Mappings -> S -> Scale设-1
* 蓝图中事件执行：添加事件InputAxis MoveForward，事件执行函数是Add Movement Input。由Get Control Rotation获得人物的朝向，再由Get ForWard Vector将rotator转化为Vector。
![](http://m.qpic.cn/psb?/V14U4tam3uhDAZ/RNPE.K9OSaI.mtD8zX2l4USvtkI7X5GNjQnNcKejejg!/b/dDEBAAAAAAAA&bo=OgMbAQAAAAADBwE!&rf=viewer_4)

<strong>4、左右行走</strong>
* 添加输入往左行走事件：Edit -> Project Settings -> input -> Axis Mappings -> A -> Scale设-1
* 添加输入往右行走事件：Edit -> Project Settings -> input -> Axis Mappings -> D 
* 蓝图中事件执行：添加事件InputAxis MoveRight，事件执行函数是Add Movement Input。由Get Control Rotation获得人物的朝向，再由Get Right Vector将rotator往右旋转90度，再转化为Vector。
![](http://m.qpic.cn/psb?/V14U4tam3uhDAZ/0jOeJDyg.UHod.7i1KuAsS5m384kf1kFjFJg.Mo3AvY!/b/dDIBAAAAAAAA&bo=EAMCAQAAAAADBzI!&rf=viewer_4)
### 混合空间
<strong>1、混合动画</strong><br>
新建Blend Space 1D，混合动画，设置参数。<br>
<strong>2、使用动画</strong><br>
将混合后的动画用于Animation BluePrint，获取参数。可能用到的节点有：
* Event BluePrint Update Animation：每帧动画执行时触发的事件。
* Try Get Pawn Owner：得到动画执行者。
* Get Velocity：获取速度。
* VectorLength：将Vector转化为Float。
### 蒙太奇播放动画
蒙太奇：它可以创造各种动画效果，包括动画的智能循环和基于逻辑的动画切换等等。可以用蓝图节点来控制播放。
* 创建Animation Montage，设置动画，并确定哪一组。
* 在Animation BluePrint里面，添加插槽Slot（如Slot 'DeafultSlot'）
* 在蓝图类中调用Play Anim Montage和Stop Anim Montage来播放和停止动画。
### 枪火特效
* 蓝图类中添加一个组件，放在枪口前面，用来表示特效的位置。
* Event Graph中添加节点Spawn Emitter Attached，该节点的返回值是该特效组件。连接刚才添加的组件。
* 松开左键时关闭特效：在Spawn Emitter Attached节点的return value导线出来，选择Promote to Varrable,存在一个变量里，然后在左键松开节点那里添加DestroyComponent。
### 机器人自动寻路
1、添加Nav Mesh Bounds Volume来覆盖场景，表示机器人寻路的范围。选中该Volume，再按P可以显示该范围。<br>
2、新建一个蓝图类，父类是AIController。（因为一些功能只能在AIController里面执行，例如AI MoveTo）
* Event BeginPlay -> AI MoveTo 
* Pawn -> Get Controller Pawn 得到AI控制器控制的Pawn
* Target Actor -> Get Palyer Character 得到玩家控制的角色
* Acceptance Radius 离角色的最小距离

3、将Character蓝图类和AI蓝图类关联起来
* 点击Self，Pawn组件里AI Controller Class选择AI蓝图类。

4、持续追踪
* AI Move节点不能连回自己，通过连接一个Delay节点，延迟1S，再连回AI MoveTo本身。
### 机器人行走动画
* 通过Blend Space 1D
### 射击
1、定义一个射击一次的函数ShootOnce，再通过Set Timer by Function Name设置每隔0.2S重新调用一次ShootOnce。

2、ShootOnce里面用LineTraceByChannel节点实现射击的效果。
* 起始点：Camera的坐标。GetWorldLocation(组件的坐标获得)
* 终点：Get Control Rotation和Get Forward Vector获得单位向量。单位向量乘上长度再加上起始坐标得到起始点坐标。

3、左键松开时用调用Clear Timer by Function Name清除定时器。
### 射中机器人
在机器人蓝图类的构造脚本中设置Set Collision Response to Channel节点，channel为visibility,new response为block。
### UE4中的类
1、Actor、Pawn、Character
* Actor是可以放置在关卡中的类
* Pawn是可以被控制的Actor
* Character是可以行走的Pawn

2、Controller系列
* Controller是没有物理表现的Actor，可以控制一个Pawn。
* PlayerController用于控制玩家角色（Character）。
* AIController用于控制非玩家角色（NPC:Non-Palyer-Character）
### 让机器人受伤死亡
1、判断是否射中物体，然后判断该物体是否机器人，如果是则执行机器人受伤的函数，并传递受伤值给该函数。
* 用Cast To判断是否机器人

2、定义机器人受伤的函数。
* 定义一个变量表示机器人的血量
* 每次执行函数将该变量减去传递进来的参数。
* 判定该血量是否小于等于0，如果是
### 纯函数和非纯函数
* 纯函数：不需要执行线也能执行，它的执行顺序不影响程序结果，所以也就是它不能修改数据。
* 非纯函数：需要执行线调用才能执行。
* 函数可以通过pure来设置是否纯函数。
### GameMode
GameMode包括游戏的一些基本规则。例如玩家数量，这些数据生命周期比玩家角色长，所以统一存放在GameMode中。
* 设置好GameMode需要编译
* 将关卡与GameMode关联起来，Window -> World Setting -> Game Mode Override
* 设置默认角色 default pawn class
* 设置多个出生点：Basic -> player start
### 添加准心
* 新建widget BluePrint，添加图片，将锚点调至最中间。图片坐标设为0，对齐分别设为0.5.
* 在game mode中Event Begin Play事件连接create widget创建准心，再add to  viewport添加到视口上。
### 其他类中获取Player蓝图类中的变量和函数
get player pawn -> cast to xxx -> 变量或函数
### Get All Actors of Class
获取场景中类的所有对象
### 获取鼠标
* get character controller
* set: show mouse cursor