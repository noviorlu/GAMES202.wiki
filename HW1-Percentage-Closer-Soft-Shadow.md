# Percentage Closer Soft Shadow
![image](https://user-images.githubusercontent.com/77127281/209404287-1126a1db-9604-4f9b-8e98-50f43816d7bd.png)

![image](https://user-images.githubusercontent.com/77127281/197346050-dccd8aa8-eff3-40a4-b8c7-6528a459f26d.png)
![image](https://user-images.githubusercontent.com/77127281/197346008-8c2feb7a-b578-448e-ad8f-d08ee5af1f6e.png)

# Part1. HARD SM
## 笔记1. 使用[mat4](https://github.com/stackgl/gl-mat4)实现LightMVP
因为此作业中光源固定，所以在init的时候用js计算一次后pipeline不再重复计算，使用一下方程：
> Model Transformation: translate, scale, rotate
> * Model from Local Coordinate to world
> * **注：一定到先translate再scale！！！！！！否则出来的阴影是错的**

> View Transformation: [lookAt()](https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/lookat-function)
> * LookAt matrix transform camera/object from origin to LookAt direction
> * World rotation around camera, no need to inverse

> Projection Transformation: [ortho()](https://zhuanlan.zhihu.com/p/144329075)
> * Orthogonal的l, r, b, t, n, f控制屏幕空间内投影物体的多少，ie.控制映射空间大小，[演示链接](http://learnwebgl.brown37.net/08_projections/projections_ortho.html)
> * 这里的数字可以随便设，但是要尽量把场景全部覆盖，自己调试一下即可（后期注：尽可能的将范围调小，因为屏幕空间采样是有限的，所以说范围越大shadow上的锯齿就越严重）

## 笔记2. `uShadowMap`从哪来的？
对于场景中的每个**物体**都会默认附带一个`ShadowMaterial`材质，并会在调用`loadOBJ`时添加到 WebGLRenderer 的`shadowMeshes[]`中。当光源参数`hasShadowMap`为 true 时，作业框架将开启 Shadow Map 功能，在正式渲染场景之前会以`ShadowMaterial`材质先渲染一遍`shadowMeshes[]`中的物体，从而生成我们需要的`ShadowMap`。

`ShadowMaterial`将使用 Shader/shadowShader 文件夹下的顶点和片元着色器。实现该材质的重点是要向 ShadowVertex.glsl 传递正确的 uLightMVP变量。（标注：在loadOBJ中已经使用`CalcLightMVP`将 lightMVP 存成 class member 后以`uniform`格式传入shader）

关于`pack`和`unpack`，在shadowFrag中导出的是一个highp（16bit）的depth value，为了将highperception的值存入shadowMap（rgba：vect4）老师做了一次 bitshift 将float值转成vect4（32bit，8bit为一个val）。所以在读取depth value的时候自然要做一个 reverse bitshift 也就是`unpack`。
> [fract(sth.)](https://thebookofshaders.com/glossary/?search=fract):返回数值的小数部分

## 笔记3. `shadowCoord`怎么算？

想要知道shadowCoord怎么算我们还得先理解一下OpenGL中的 [坐标系变换](https://blog.csdn.net/grace_yi/article/details/109341926)
> Local Space =_(MVP Transform)_=> Clip Space =_(Perspective Division)_=> Normalize Device Coordinate =_(ViewPort Transform)_ => Screen Space

经笔记1描述，我们已知MVP变换矩阵已在light的initalize时完成，并在phongVertex中使用生成`vPositionFromLight`。此坐标为clip space坐标，接下来的一步就是Perspective Division，也就是将该坐标map至[0,1]的区间（本质上就是vector的归一化），因为之前做的是ortho projection，坐标系范围为[-1,1]^3。所以只需要将[-1,1]变化为[0,1]即可
* 注1：不同API区间不同，DirectX为[-1,1]，OpenGL为[0,1]
* 注2：因为此pipeline不需要将生成结论打印至屏幕，所以说不需要做ViewPort Transform

![image](https://user-images.githubusercontent.com/77127281/174194497-a04b7274-3128-40e8-b07f-d5d35f799db9.png)

# Part2. PCF
## 笔记1：[Uniform](https://mathworld.wolfram.com/DiskPointPicking.html) / Poission [Disk Sampling](https://codepen.io/arkhamwjz/pen/MWbqJNG?editors=1010) 
在代码中我们可以看见两个需要传入[Random Seed](https://baike.baidu.com/item/%E9%9A%8F%E6%9C%BA%E7%A7%8D%E5%AD%90/9844665)的采样方程`poissonDiskSamples`和`uniformDiskSamples`，这两个方程会运算出以[0,0]点为圆心，1为半径的圆范围内随机生成的点，并将这些点存入`poissonDisk`组。我们需要做的就是将这个圆先**按比例扩大**radius后**平移至**`shadowCoord.xy`得到一系列采样点。

![image](https://user-images.githubusercontent.com/77127281/174400954-af2995f4-66a3-481d-a7c9-cdb56b7f107e.png)

# Part3. PCSS
## 笔记1：BlockerDepth 和 Penumbra
只有avgBlockerDepth需要注意一下只算 current Viewing Depth > shadowMap Depth => Viewing Depth 比 ShadowMap Depth 深 => 此pixel被block
* 注1：记得做blockerCounter为 0 的error check，若counter为0则visibility直接返回1.0
* 注2：计算Penumbra时的WLIGHT需要自定义（光源大小），以及Penumbra计算后可以直接乘到STRIDE_SIZE上，之后就是调参了
![image](https://user-images.githubusercontent.com/77127281/174927903-a92cadb3-8574-4db1-a1f5-c4a80489c323.png)


# OpenGL补充
## 笔记1. Data Types
[Vector 的 Swizzling Syntax](https://www.khronos.org/opengl/wiki/Data_Type_(GLSL)#Swizzling)
> Example: `someVector4.xzwxy` creates a vector5 of certain pattern

DataType 的 prefix
> _Floating-point_ vectors do not have a prefix: `vec`; _Signed integer_ vectors: `ivec`; and _unsigned integer_ vectors: `uvec`

## 笔记2. Sampler是什么？（texture）
[Sampler Types](https://www.khronos.org/opengl/wiki/Sampler_(GLSL)#Sampler_types)
3 categories：float, signed int, unsigned int。
除了下面还有Shadow Sampler，可自行了解（下图中g为任意一种category）
![image](https://user-images.githubusercontent.com/77127281/173623754-d108ab08-4ea9-4135-9278-33b686d82138.png)

> Sampler 的 lookup function 可以在 Fragment Shader 外使用，但在 fragment shader 外 Mipmap 无法使用，（好像是因为 derivative 没被初始化？）
> 还有一种在 Non-uniform Flow Control 的情况下，无法使用implicit derivative。NUFC指的是if statement中使用lookup table，因为有判断条件，所以不是每一次pipeline都会执行？（这一块不太确定，可能以后看懂了来修改）解决方案就是每次都执行lookup但是对取出来的数值做if操作。对于implicit derivative解决办法是dFdx/dFdy function。

最后就是如何[access](https://www.khronos.org/opengl/wiki/Sampler_(GLSL)#Basic_texture_access)了，[据说是texture2D再GLSL3.3中将不再使用](https://stackoverflow.com/questions/12307278/texture-vs-texture2d-in-glsl)，不过GAMES202中我们还是使用该function。
![image](https://user-images.githubusercontent.com/77127281/173891542-1dff8828-f3f4-4297-b02c-31a20309bbba.png)
