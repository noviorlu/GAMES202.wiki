# Microfacet BRDF
![image](https://user-images.githubusercontent.com/77127281/209404446-44b0d64c-cead-4cf4-9e9b-89e60caa817a.png)

## Topic 1: Kulla-County Approximation
### 笔记1: [`Eu`中的Fersnel Coefficient](https://games-cn.org/forums/topic/zuoye4feinieerxiang/)
> 颜色的energy loss被放在了Fresnel term中，使用Albedo Map乘上Fresnel Coefficient。这部分能量损失并不在shadow Masking Term的考虑范围内。所以precompute Eu的时候不需要加入Fresnel Term（为1.0）

[关于Base Color Map，Diffuse Map，Albedo Map的区别](https://zhuanlan.zhihu.com/p/32256286)
### 笔记2: [蒙特卡洛积分](https://zhuanlan.zhihu.com/p/146144853)
<img width="600" alt="image" src="https://user-images.githubusercontent.com/77127281/212419168-02190d46-c6bd-44b2-b16f-818c64d62f41.png">

`float fr = (D * G) / (4.0f * NdotV * pdf);`
* 别忘了最后还要乘一个`ni = cos(theta)` term，[具体解释](https://games-cn.org/forums/topic/zuoye4qingjiao-eudejisuan/#post-16113)