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
