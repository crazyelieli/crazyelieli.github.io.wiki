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
* 原理：通过 向量V(A) + 向量V(B) * 长度Length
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
限制为XXX类型，如Actor。
### Set Physics Linear Velocity
设置一个线性、直线的速度。
### Static Mesh的碰撞体
Static Mesh的碰撞体只要在Static Mesh设置block all的时候才有效果，能阻挡其他actor。设置成Overlap的时候会穿过。
### 把资源从一个工程复制到另一个工程，并且会复制这个资源依赖的其他文件。
资源右键 -> Asset Actions -> Migate -> 其他工程的content文件夹下