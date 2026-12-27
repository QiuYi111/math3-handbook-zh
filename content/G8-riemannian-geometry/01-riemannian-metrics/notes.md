---
title: 补充阅读
---

## 历史

黎曼于1854年作了关于几何学基础的讲座，该讲座于1868年付印[@riemann1868]。他用$n$个数和一个长度元素（即微分构成的二次型的平方根）来描述一个$n$维空间。他还把常曲率$\alpha$的度量写成平直度量的倍数。球模型是其$\alpha = -1$情形，只在坐标上相差一个因子$2$。高斯早已研究过保持小图形形状的映射[@gauss1825]。

1868年，贝特拉米证明了洛巴切夫斯基几何存在于常负曲率曲面上[@beltrami1868]。19世纪70年代，克利福德发现球面$S^3$包含一个平坦环面，它是@sec:rmet-opening中环面的缩放副本。富比尼在1904年、施图迪在1905年发现了$\mathbb{C}P^n$上以他们名字命名的度量[@study1905]。霍普夫在1931年给出了从$S^3$到$S^2$的映射[@hopf1931]。奥尼尔在1966年计算了黎曼浸没映射两侧的曲率[@oneill1966]，第4.8节证明了他的公式。

兰兰于1936年证明了每一个光滑流形都可嵌入某个$\mathbb{R}^N$[@whitney1936]中。纳什证明了每一个黎曼度量都是由这样的嵌入所诱导出来的[@nash1956]。

## 它去了哪里

第二章构造本章中每个度量的列维-奇维塔联络，并解释@ex:rmet-hopf-lift中的转换。第四章计算扭曲积、黎曼浸没映射以及$\mathbb{C}P^n$的曲率。第十章把常曲率完备流形分类为$\mathbb{R}^n$、$S^n$和$\mathbb{H}^n$的商。第十一章把@thm:rmet-quotient-metric应用于对称空间。

## 其他书籍

李在[@lee2018的2、3章]中讨论了模型空间、浸没映射和不变度量。彼得森从许多例子出发，第1章以扭曲积和浸没映射为主要内容，见[@petersen2016]。多卡尔莫在[@docarmo1992的1章]中简短介绍了紧群上的双不变度量；加洛、于兰和拉丰坦在[@gallot2004的2章]中给出许多例子，并配有已解答的练习。

数学库中存在向量丛上的光滑度量`Bundle.ContMDiffRiemannianMetric`，以及距离`Manifold.riemannianEDist`，其类为`IsRiemannianManifold`[@mathlib2026]。对于半平面，`UpperHalfPlane.dist_eq`给出了距离$2\operatorname{arsinh} \frac{|z - w|}{2\sqrt{\operatorname{Im} z \, \operatorname{Im} w}}$，这与@eq:rmet-half-space-distance一致。我们在数学库中未发现黎曼子浸入。
