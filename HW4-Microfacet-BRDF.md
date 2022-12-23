# Microfacet BRDF
![image](https://user-images.githubusercontent.com/77127281/209404446-44b0d64c-cead-4cf4-9e9b-89e60caa817a.png)

## Topic 1: Kulla-County Approximation
### 笔记1: `Eu`中的Fersnel Coefficient
<img width="400" alt="image" src="https://user-images.githubusercontent.com/77127281/209407550-0add28ac-ae53-4215-a99c-535bfa7b0f3f.png">

Kulla-County Approximation中核心假设是，材质为各向同性，能量守恒（每个出射方向上的radiance都为1）。而Fresnel项考虑的是入射能量的反射与折射率。我们可以从积分域看到只有上半球的能量被纳入计算，transmission的能量并未被纳入计算。在这种情况下如果考虑Fresnel

