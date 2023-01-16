# Microfacet BRDF
![image](https://user-images.githubusercontent.com/77127281/209404446-44b0d64c-cead-4cf4-9e9b-89e60caa817a.png)

## Topic 1: Kulla-County Approximation
### 笔记1: [`Eu`中的Fersnel Coefficient](https://games-cn.org/forums/topic/zuoye4feinieerxiang/)
> 颜色的energy loss被放在了Fresnel term中，使用Albedo Map乘上Fresnel Coefficient。这部分能量损失并不在shadow Masking Term的考虑范围内。所以precompute Eu的时候不需要加入Fresnel Term（为1.0）

[关于Base Color Map，Diffuse Map，Albedo Map的区别](https://zhuanlan.zhihu.com/p/32256286)
### 笔记2: [蒙特卡洛积分](https://zhuanlan.zhihu.com/p/146144853)
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/212419168-02190d46-c6bd-44b2-b16f-818c64d62f41.png">

### 笔记3:`ni = cos(theta)` term，[具体解释](https://games-cn.org/forums/topic/zuoye4qingjiao-eudejisuan/#post-16113)
<img width="200" alt="image" src="https://user-images.githubusercontent.com/77127281/212429418-bd3b86a0-990b-41f6-b310-17564a14dbdc.png">

> 我们去看一下squareToCosineHemisphere这个蒙特卡洛积分中，他的求导单位是什么就明白了。

> 蒙特卡洛积分是对连续函数的离散分析，他的sampleList中的Direction代表的是dwi立体角，而不是dudphi。也就意味着我们积分内的公式应当使用的图片中的第一条。所以这里ni代表的就是cos（theta in）而不是ui。

> 最后单个离散积分的公式应当是`(F * D * G) / (4.0f * NdotV * NdotL) * NdotL / pdf`
> 这里，
> * `(F * D * G) / (4.0f * NdotV * NdotL)` 是 microfacet brdf
> * `NdotL` 是渲染方程带的 cos（theta in）
> * `1/pdf` 是 蒙特卡洛积分公式自带（得回去复习一下了）

## Topic 2: ImportanceSampleGGX
[Importance Sampling](https://patapom.com/blog/Math/ImportanceSampling/)

## RESULT
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/212588284-84cb01b0-752e-46cc-8c7e-551e33cf2b04.png">
