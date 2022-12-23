# Glossy Precomp. Radiance Transfer
![image](https://user-images.githubusercontent.com/77127281/209403831-4fdcc8a5-bfd3-4d60-9532-91fb9db9a862.png)

<img width="800" alt="image" src="https://user-images.githubusercontent.com/77127281/190879855-61c2d7e2-4742-4e85-81ed-d29194e8ec60.png">

# Light SHCoefficient
## 笔记1：关于cubemap（[论坛解释](https://games-cn.org/forums/topic/zuoye2-licubemapfacedirections-shishenme/)）
> "我们将 cubemap 的 6 张贴图上每个像素对应的单位方向向量保存在 cubemapDirs 中。对于第 i 张贴图上坐标为 (x,y) 的方向向量你可以通过 cubemapDirs[i * width * height + y * width + x] 来访问，其中 width 和 height 分别表示贴图的宽和高。"

数组中第一与第二个方向分别为u和v的方向，第三个方向为面facing的方向（posx可能有些问题）
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/191861759-c57b1d4c-dfed-4a49-ac81-b056e97ec4ba.png">
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/191865585-84a6c655-c4b2-476a-b89f-b9f5bba7e880.png">

将六张cubemap的Resolution map至一个sphere上，可见cubemapDirs最后为Resolution = 6 x width x height 的 vector sphere
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/191831631-b0c159f7-546c-4f29-9e46-cb8bb1b8a49d.png">
<img width="200" alt="image" src="https://user-images.githubusercontent.com/77127281/191834425-0b566bb5-5880-48ed-9e5d-c7aab886a2b9.png">

## 笔记2：[实时环境光照-预计算：SH(球谐函数)](https://zhuanlan.zhihu.com/p/368031242)
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/191877557-2817a06b-9590-48ca-b70c-3a908abfc599.png">

参考黎曼积分公式，
* summation已写好（三个forloop i,x,y）
* environment lighting为image color （Le）
* SH可以从spherical_harmonics.h中（EvalSH）
* dwi在prt.cpp中有方程（CalcArea）

只需将其组合便可完成预计算环境光照算法部分。

# Light Transport SHCoeffient
直接使用spherical_harmonics.h中的ProjectFunction生成shCoeff，并存入m_TransportSHCoeffs中

## 笔记1. Diffuse Unshadowed
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/192160062-b1a12349-a219-47c2-92c0-b6c1a38d8118.png">

关于unshadowed的光照方程，我们之前已经计算了Li(x, wi)的SHcoefficient，现在需要计算的是在某一个Vertex上的Light Transport SHCoefficient。

已知，
* 该Vertex的Normal3f（n）
* 在ProjectFunction中使用Monte Carlo随机生成的入射角（[phi,theta] => wi）

> Tips: 可以在prt.xml中更改type至unshadowed以便于测试
<img width="300" alt="image" src="https://user-images.githubusercontent.com/77127281/192161162-4c1ccccf-39ff-40ed-a17e-68deb4e58214.png">

## 笔记2. Diffuse shadowed
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/192161189-903a7f28-de3d-417f-b0d2-2aa9084fb037.png">

增加Visibility可以只在代码中增加判断项，需要注意的是在判断 position v 出发的射线有没有和其他东西相交时，有则光线被block，return 0，如果没有才返回 H。

<img width="300" alt="image" src="https://user-images.githubusercontent.com/77127281/192160923-e2ef6444-0999-431d-8b2c-1cfe7f3cfe91.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/77127281/192160945-e76ee511-9a96-431b-8b03-b6aa8caeac0d.png">

## 笔记3. glsl中PRT shader
因为GLSL中vector最长为4（xyzw）所以传SHcoefficient需要将vector9转换为mat3x3。使用tools.js中getMat3ValueFromRGB。
更改文件为，
> index.html （增加PRTMaterial.js）

> engine.js （增加loadOBJ Mary使用PRTMaterial）

> WebGLRenderer.js (设置Precompute Light uniform variable)

> loadOBJ.js （增加PRTMaterial.js的调用）

> PRTMaterial.js

> prtFragment.glsl

> prtVertex.glsl
<img width="800" alt="image" src="https://user-images.githubusercontent.com/77127281/196046313-b50c08ff-cc0b-4016-9e90-aea256c6b73c.png">

# Reference

[Nori Compile Homework source](https://wjakob.github.io/nori/#guidelines)

[Projection of Function](https://www.youtube.com/watch?v=uF3kxt2pPJk)

[Lambda Function](https://www.youtube.com/watch?v=mWgmBBz0y8c)

