---
title: 本章小结
---

- 用紧集穷尽区域$U$，可以在$C(U)$上定义一种度量，它诱导的收敛就是局部一致收敛（@def:rmt-exhaustion，@prop:rmt-metric）。该空间是完备的，且$H(U)$在其中是闭集（@thm:rmt-complete）。
- 如果一个函数族在每个紧集上有界，就称它局部有界；如果每个序列都有局部一致收敛的子列，就称它正规（@def:rmt-locally-bounded，@def:rmt-normal-family）。由柯西估计，局部有界的函数族在紧集上等度连续（@prop:rmt-equicontinuous）。
- 蒙特尔定理：$H(U)$中局部有界的函数族是正规的（@thm:rmt-montel）。反之也成立。
- 在单连通区域上，没有零点的单射函数有一个单射的平方根，其像不包含负实轴（@prop:rmt-square-root）。单射映射的局部一致极限要么是单射，要么是常值映射（@thm:rmt-injective-limit）。
- 黎曼映射定理：一个单连通区域$U \ne \mathbb{C}$恰好有一个共形映射到$\mathbb{D}$，且满足$f(a) = 0$与$f'(a) > 0$（@thm:rmt-riemann-mapping，@thm:rmt-uniqueness）。因此，单连通区域分为两类（@cor:rmt-two-classes）。
- 证明取具有最大$|f'(a)|$的单位圆内的单射映射。它由蒙泰尔定理存在，且是满射的，因为一个平方根和两个单位圆映射会使$|f'(a)|$更大（@prop:rmt-extremal、@prop:rmt-onto、@eq:rmt-koebe-derivative）。
- 对于一个区域，这些条件一致（@thm:rmt-simply-connected）。该区域是单连通的；关于每一个外部点的每一条闭合曲线的索引是$0$；每一个全纯函数都有原函数；每一个没有零点的函数都有对数或平方根。
- 一个乔丹区域上的映射可连续延拓为两区域闭包之间的同胚（@thm:rmt-caratheodory）。科贝函数将$\mathbb{D}$映满$\mathbb{C} \setminus (-\infty, -\frac14]$（@def:rmt-koebe-function）。每个规范化的单叶像都包含$D(0, \frac14)$（@thm:rmt-koebe-quarter）。因此共形半径介于$d$与$4d$之间（@cor:rmt-conformal-radius）。
- 科贝迭代在离当前点最近的边界点处重复开平方根这一步。它收敛于黎曼映射，而施瓦茨引理在每一步给出$f'(a)$的上下界（@alg:rmt-koebe，@prop:rmt-koebe-bracket，@thm:rmt-koebe-converges）。
