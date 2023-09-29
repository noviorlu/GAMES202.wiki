# Screen Space Reflection
![image](https://user-images.githubusercontent.com/77127281/209403743-4b8d8113-4eaa-4ea2-a55c-e70e09a7bda0.png)

# Topic 1. Direct Path
<img width="800" alt="image" src="https://user-images.githubusercontent.com/77127281/197346412-f90a227a-d501-4165-b403-0d6586c1b309.png">

## 笔记1. EvalDiffuse
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/200186330-767b35de-b2b2-423a-9660-d5a1bd6e746e.png">

# Topic 2. Indirect Path
## 笔记2. [WebGL基于GLES](https://discourse.threejs.org/t/texturesize-error-fragment-shader/16884/2)(已放弃)
> 许多Function例如inverse(mat4)，textureSize(sampler2D)缺失。需要搜索GLES2为关键词的使用方法。

[textureSize function](https://github.com/godotengine/godot/issues/28885)
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/206607389-a1f84413-b1e7-4d37-8ab2-97fb91e84ce6.png">

[inverse function](https://godotengine.org/qa/36637/inverse-matrix-in-gles2-shader-3-1-alpha)
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/206607883-e5ddaa92-d397-46af-a6de-766ecb3a3ab4.png">

## 笔记3. 蒙特卡洛采样方式
> 代码中提供了SampleHemisphereUniform与SampleHemisphereCos两种采样方式。返回为Local半圆球中的随机方向。需要使用GAMES101中MVP TRANSFORMATION的camera transformation方式将local coordinate转至worldCoordinate。
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/208254503-6ceddd95-2f06-437d-b428-e32d2fb23866.png">

> glsl中matrix的使用方法
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/208254232-d789003d-b359-4952-aba8-9ba3690f49ac.png">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/208254939-a7b9aa81-d692-4e7f-95a2-4c02887e5e10.png">

## Final Effect
<img width="300" alt="image" src="https://user-images.githubusercontent.com/77127281/208263455-95636297-74d7-4353-8960-bf53fbe5ccf0.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/77127281/208264595-8b10fd24-88f6-4164-b8ef-590f4e7634c9.png">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/208264664-97ac5eb3-842c-4d21-84d7-697854cfe98d.png">