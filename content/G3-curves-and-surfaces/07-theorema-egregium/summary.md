---
title: 本章小结
---

- 图表的标架$\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$的导数由高斯-魏因加滕方程@eq:egr-frame和@eq:gmap-weingarten给出。切向系数是克里斯托费尔符号$\Gamma^k_{ij}$（@def:egr-christoffel）。它们是三个以$E$、$F$、$G$的矩阵组成的线性方程组的解，所以只依赖于第一基本形式（@prop:egr-christoffel-formulas）。
- $\mathbf{x}$的混合三阶导数相等，由此得到两类方程。高斯方程把$-EK$用符号及其导数写出（@thm:egr-gauss-equation）。两条柯达齐-马因达方程对$e$、$f$、$g$是线性的（@thm:egr-codazzi）。六个函数的大多数选取都不满足这些方程（@ex:egr-not-compatible）。
- 绝妙定理：$K$只依赖于$E$、$F$、$G$及其导数，所以每个局部等距映射都保持它（@thm:egr-theorema-egregium）。布里奥奇公式把$K$写成两个$3 \times 3$行列式之差（@thm:egr-brioschi）。当$F = 0$时以及对于等温坐标，它分别化为@eq:egr-orthogonal和$K = -\Delta(\log\lambda)/(2\lambda)$（@thm:egr-isothermal）。在浮点运算中，二阶差分的最佳步长接近$\varepsilon^{1/4}$（@alg:egr-brioschi）。
- 球面上没有开集局部等距于平面，因此任何地球地图都不能保持长度（@prop:egr-no-map）。弯曲的薄片具有$K = 0$，所以它不能在一点同时向两个方向弯曲（@ex:egr-pizza）。平均曲率不是内在性质。对应点处曲率相等，并不意味着两个曲面等距（@prop:egr-same-k-not-isometric）。
- 博内定理：六个满足高斯方程以及科达齐-迈纳尔迪方程的函数，局部地是某个曲面的形式（@thm:egr-bonnet）。在路径连通集上，由线性系统@eq:egr-frame-system解的唯一性，它们在刚体运动意义下唯一确定该曲面（@thm:egr-bonnet-unique）。
- 如果一个量在每一个局部等距下都保持不变，它就是内在的（@def:egr-intrinsic）。长度、角度、面积、克里斯托费尔符号和$K$是内在的；法向量、第二基本形式、$k_1$、$k_2$和$H$不是（@ex:egr-sorting）。抽象曲面是一个带有度量$E$、$F$、$G$的开集，没有映入空间的映射（@def:egr-abstract-metric）。具有$(du^2 + dv^2)/v^2$的半平面有$K = -1$，且空间中不存在与平坦环面等距的正则曲面（@ex:egr-half-plane，@ex:egr-flat-torus）。
