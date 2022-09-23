# Glossy Precomputed Radiance Transfer
<img width="800" alt="image" src="https://user-images.githubusercontent.com/77127281/190879855-61c2d7e2-4742-4e85-81ed-d29194e8ec60.png">

## 笔记1：[球谐函数](https://zhuanlan.zhihu.com/p/368031242)
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/190946852-3a163288-fa59-4e05-a786-cd9703d41c80.png">
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/191876343-d4817356-d7ec-40f1-bf0b-fc6e5fa981b3.png">

## 笔记2：关于cubemap（[论坛解释](https://games-cn.org/forums/topic/zuoye2-licubemapfacedirections-shishenme/)）
> "我们将 cubemap 的 6 张贴图上每个像素对应的单位方向向量保存在 cubemapDirs 中。对于第 i 张贴图上坐标为 (x,y) 的方向向量你可以通过 cubemapDirs[i * width * height + y * width + x] 来访问，其中 width 和 height 分别表示贴图的宽和高。"

### cubemapFaceDirections
数组中第一与第二个方向分别为u和v的方向，第三个方向为面facing的方向（posx可能有些问题）
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/191861759-c57b1d4c-dfed-4a49-ac81-b056e97ec4ba.png">
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/191865585-84a6c655-c4b2-476a-b89f-b9f5bba7e880.png">

将六张cubemap的Resolution map至一个sphere上，可见cubemapDirs最后为Resolution = 6 x width x height 的 vector sphere
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/191831631-b0c159f7-546c-4f29-9e46-cb8bb1b8a49d.png">
<img width="200" alt="image" src="https://user-images.githubusercontent.com/77127281/191834425-0b566bb5-5880-48ed-9e5d-c7aab886a2b9.png">


# Reference
[Nori Compile Homework source](https://wjakob.github.io/nori/#guidelines)

[Projection of Function](https://www.youtube.com/watch?v=uF3kxt2pPJk)

