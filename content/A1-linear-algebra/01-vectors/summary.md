---
title: 本章小结
---

- $\mathbb{R}^n$中的向量是一组$n$个实数。在$\mathbb{R}^2$和$\mathbb{R}^3$中，它也是一个箭头，两种观点给出相同的和与倍数。
- 向量按分量相加，并且可以被数乘。两个箭头的和是它们平行四边形的对角线，而八个@prop:vector-arithmetic法则源于数的运算法则。
- 线性组合是若干向量乘上数再相加。一个向量张成的是一条直线，两个向量张成的是一条直线或一个平面，$\mathbb{R}^3$中的三个向量张成整个空间或更低维的空间。
- 开头的机器人用3步$\mathbf{u}$和2步$\mathbf{v}$到达$(8, 9)$，而平面上的每个点都能用移动的各部分到达。
- 点积$\mathbf{u} \cdot \mathbf{v} = u_1 v_1 + \dots + u_n v_n$给出长度$\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}}$，由$\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$确定夹角，并给出检验直角的条件$\mathbf{u} \cdot \mathbf{v} = 0$。
- 柯西–施瓦茨不等式$|\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$在每个$\mathbb{R}^n$中都成立，且等号成立当且仅当一个向量是另一个的倍数。它可以推出三角不等式，也使得在$\mathbb{R}^n$中，角度公式可以作为一种定义。
- 直线是$\mathbf{p} + t\mathbf{d}$。$\mathbb{R}^3$中的平面是$\mathbf{n} \cdot \mathbf{x} = \mathbf{n} \cdot \mathbf{p}$，由一个点和一个法向量确定；点到平面的距离，就是它在法向量方向上的投影。
- 叉积$\mathbf{u} \times \mathbf{v}$在$\mathbb{R}^3$中垂直于$\mathbf{u}$和$\mathbf{v}$，其长度是它们所构成平行四边形的面积。混合积$\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$是一个有向体积。
- 除了叉积以外，其他内容对每个$n$都在$\mathbb{R}^n$中成立，其中的证明代替了图形。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbf{v}$ | 一个向量，用粗体表示 | @sec:arrows-and-lists |
| $\mathbb{R}^n$ | 具有$n$个实数分量的向量 | @sec:arrows-and-lists |
| $\mathbf{0}$ | 零向量 | @sec:sums-and-multiples |
| $\operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$ | 向量列表的张成空间 | @sec:linear-combinations |
| $\mathbf{e}_i$ | 标准单位向量，其中第$i$个分量为1 | @sec:linear-combinations |
| $\mathbf{u} \cdot \mathbf{v}$ | 点积 | @sec:dot-length-angle |
| $\lVert \mathbf{v} \rVert$ | 向量的长度 | @sec:dot-length-angle |
| $\mathbf{u} \times \mathbf{v}$ | $\mathbb{R}^3$中的叉积 | @sec:cross-product |
