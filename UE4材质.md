### 添加一个材质
在文件中右键 -> Material
### 编辑材质快捷键
|快捷键|说明|
|--|--|
|按住V键 + 鼠标左键|创建一个VectorParameter，可以用来表示颜色|
|按住0键 + 鼠标左键|创建一个变量|
### 材质属性
|属性|说明|
|--|--|
|Base Color|基础颜色，可以用VectorParameter表示|
|Metallic|金属程度，用常量表示，范围0-1|
|Roughness|粗糙程度，用常量表示，范围0-1|
### 添加纹理和改变颜色
<strong>Texture Sample</strong>添加一个纹理样本（图片）。若图片支持Alpha通道，改变图片的颜色可以通过<strong>Lerp</strong>，若Alpha为0（黑色），则执行Lerp的A，若为1（白色），则执行B。颜色可以通过<storng>VectorParameter</strong>来设置。
### 粗糙程度可以决定反光程度
通过设置粗糙程度<strong>Roughness</strong>可以改变反光程度，Roughness越高，则反光程度越低，越不会反光。反之，则反光效果明显。
### 设置发光颜色
* <strong>Emissive Color</strong>：设置一个数值，可以使材质发白光，但是不能区分颜色发光。
* <strong>Multiply</strong>：融合、增加的意思。可以使材质区分颜色发光，并且可以设置发光的颜色。
![](http://m.qpic.cn/psb?/V14U4tam3uhDAZ/c9pYpqO*b71TQwCi9JH.7ty6Rc9sd3C3lOflSlX5i90!/b/dEYBAAAAAAAA&bo=sAPpAgAAAAADB3o!&rf=viewer_4)
### ScalarParameter
设置一个可以用代码修改的参数。