# Glossy Precomputed Radiance Transfer
* 问题：Path Tracing方法考虑**各方向光线**，所有**传播形式**，**收敛极慢**
* 方法：离线渲染Path Tracing预计算**light **& **light transport**存储成SH
* 成果：全局光照
* 缺点：几何信息固定 ==》 不能动态场景，物体不可变动

[prt Compile](https://wjakob.github.io/nori/#guidelines)
