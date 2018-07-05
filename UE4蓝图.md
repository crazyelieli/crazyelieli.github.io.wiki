### 基础内容
|...| ... |
|--|--|
|ctrl + w|复制节点快捷键|
|Print String节点|Print String是一个函数，表示输出字符串。|
|FPS|Frame Per Second帧每秒|
|Delta Seconds|执行一帧所花费的时间|
|Get World Delta Seconds|获取世界的Delta Seconds|
|Lerp|差值变化：当连接的Alpha从初态变化到终态时，Lerp的A值变化到B值。|
|Add Impulse|给一个Actor添加一个推动力，一般需要勾选上Vel Change,表示推动后的速度不受本身重量影响。|
### 事件
|事件|说明|
|--|--|
|Event BeginPlay|场景开始时触发|
|键盘事件|右键search需要设置事件的键位|
|Event Tick|每帧都会执行的事件|
### 流程控制
|流程节点|说明|
|--|--|
|Branch（if）|相当于if语句|
|Sequence|一个事件触发，执行多个事件函数，这些事件函数相互独立，互不影响。|
|Delay|延迟节点的执行，单位为秒。Delay可重复触发,但是需要注意的是要执行完上一个delay再重新计时。|
|Retriggerable Delay|延迟节点的执行，单位为秒。设置了Retriggerable Delay的节点如果在执行前再次触发了Retriggerable Delay，则延迟时间会重新计算。|
|DoOnce|第一次执行，以后不可执行|
|DoN|设置可以执行的次数，该超过该次数后，事件将不再执行。|
|FlipFlop|触发事件，交替执行A和B两个事件函数。|
|Gate|门：通过选择门的开关（open、close）来决定事件是否能执行。|
### 蓝图数组节点
|方法|说明|
|--|--|
|get|访问元素|
|set|数组赋值|
|add|往数组末尾添加元素|
|Insert|往数组中插入元素|
|Remove Item|删除指定值的所有元素|
|Remove Index|删除指定索引的元素|
|Contains Item|判断数组是否包含某个值|
|Length|返回数组长度|
|Last Index|返回数组最后一个索引|
|Resize|重置数组的长度，原本没有值的位置会有默认值|
|Clear|将数组长度置为0|
|ForEachLoop|遍历数组元素|
|ForEachLoopWithBreak|遍历数组元素且可以通过判断条件跳出遍历|
|Shuffle|随机打乱数组的元素排列顺序|
|Append Array|数组的拼接，拼接后的数组为第一个数组，第二个数组不变。|
### 蓝图结构体
|方法|说明|
|--|--|
|Make|创建一个新的结构体。如：Make Vector/Rotator/Transfrom|
|Break|拆开结构体，获取各成员值。如：Make Vector/Rotator/Transfrom|
|Set members in Struct|设置各成员值，需要打钩|
|Set|用一个新的结构体替换掉另一个结构体|
### Actor节点
|方法|说明|
|--|--|
|getActorLocation、getActorRotation、getActor Scale 3D|获取actor的Location、Rotation、Scale|
|SetActorLocation、SetActorRotation、SetActor Scale 3D、SetActorTransform|设置actor的Location、Rotation、Scale|
|Break Hit Result|获得碰撞后结果|
|AddActorLocalOffset|设置Actor位置偏移量|
|OnActorBeginOverlap|当两个actor重叠在一起的时候触发|
|OnActorEndOverlap|两个actor不再重叠的时候触发|
|Timeline|时间线：设置一件事情在时间段内完成|
|OnActorHit|当两个actor发生碰撞的时候触发|