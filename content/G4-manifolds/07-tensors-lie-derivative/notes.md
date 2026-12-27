---
title: 补充阅读
---

## 历史

高斯从内部出发，用形式$E \, du^2 + 2F \, du \, dv + G \, dv^2$测量曲面。黎曼在他1854年于哥廷根的演讲中把这个想法推广到任意维数；演讲在他去世后出版[@riemann1868]（@exr:tlie-riemann）。一个$n$维流形得到一个线元$ds$，即微分量的一个正二次型的平方根，度量决定了其几何。黎曼还数出了每个点处的$n(n - 1)/2$个曲率数。

克里斯托费尔和利普希茨在1869年提出：两个这样的形式何时只差一个坐标变换？他们的解答促成了约1900年里奇和列维-奇维塔的张量微积分，它按像@eq:tlie-change-of-components这样的规则改变分量。爱因斯坦在1915年将这套微积分用于引力理论。本章的向量丛和截面出现得更晚，是在20世纪30年代由惠特尼等人的工作完成的；它们使张量场有了不依赖坐标的含义。

凯林在1892年研究了带线元的空间的运动[@killing1892]（@exr:tlie-killing）。他把无穷小运动的条件写成一个线性偏微分方程组，即凯林方程@eq:tlie-killing-equation。张量场的李导数由 Ślebodziński 于1931年引入，van Dantzig 给它命名。

## 它去了哪里

第8章研究交错协变张量，即微分形式，以及推广$f \mapsto df$的外微分。在卡当公式$\mathcal{L}_X = d \, i_X + i_X \, d$中，李导数再次出现。第9章对形式积分，黎曼流形的体积就是这样一个积分。第10章把@prop:tlie-angle-form中的角形式变成圆的第一个 de Rham 上同调。第12章给每个李群一个被其左平移保持的度量，并再次得到@thm:tlie-killing-sphere的$\mathrm{SO}(3)$的李代数。G8 是关于黎曼几何的一本书。它从度量构造列维-奇维塔联络和曲率张量，并把最短的曲线称为测地线。

## 其他书籍

[@lee2013, Chapters 11 to 13] 是本章最接近的来源：协矢场和线积分、张量和李导数，以及带距离和梯度的黎曼度量。[@docarmo2016, Sections 2-5 and 4-2] 是 G3 中关于第一基本形式与曲面等距变换的来源，本章对它进行了推广。

Mathlib 把向量丛上的黎曼度量定义为一种结构`Bundle.RiemannianMetric`，它在每个纤维上给出对称正定内积`inner b`[@mathlib2026]。类`Bundle.RiemannianBundle`登记这样的度量，`Bundle.ContMDiffRiemannianMetric`要求它光滑，`IsRiemannianManifold`说明流形的距离来自其切丛上的度量。路径的长度和@def:tlie-riemannian-distance的距离是`Manifold.pathELength`和`Manifold.riemannianEDist`，取值在$[0, \infty]$中。定理`Manifold.metrizableSpace`说，每个以有限维空间为模型的$\sigma$-紧致豪斯多夫流形都是可度量化的，但它的证明不使用黎曼度量。一个点处的协变张量是`ContinuousMultilinearMap`，第8章的交错张量是`AlternatingMap`。Mathlib 目前没有黎曼度量的存在性定理，没有张量场的李导数，也没有凯林场。
