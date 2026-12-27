---
title: 本章小结
---

- 如果加上无穷远点，圆其实是一条伪装的直线：当$\operatorname{char} k \ne 2$时，射影圆与$\mathbb{P}^1$同构（@ex:mrat-circle）。去掉$P$的仿射圆，就是去掉满足$t^2 = -1$的点的直线。
- 一个正则函数在每个点附近都可以写成同次形式的商。但一个公式可能不足以描述整个簇（@ex:mrat-two-formulas）。
- 在仿射簇$X$上，正则函数构成坐标环$k[X]$；在$D(f)$上，它们构成$k[X]_f$（@thm:mrat-affine-regular）。
- 到仿射簇$Y$的态射对应于$k$-代数的同态$k[Y] \to \mathcal{O}_X(X)$（@prop:mrat-to-affine）。去掉原点的平面不是仿射簇（@prop:mrat-punctured）。
- 塞格雷嵌入使$\mathbb{P}^n \times \mathbb{P}^m$成为射影簇，其闭集由双齐次方程给出（@prop:mrat-segre）。对角线和图像都是闭集（@prop:mrat-graph）。
- 对每个簇$Y$，投影$\mathbb{P}^n \times Y \to Y$都把闭集映成闭集（@thm:mrat-complete）。因此，射影簇的像是闭集，不可约射影簇上的正则函数是常数（@cor:mrat-constant）。
- 韦罗内塞嵌入把次数为$d$的超曲面变成超平面截面（@prop:mrat-veronese）。
- 不可约簇的有理映射在某个非空开集上给出。用它的所有表示可以求出其定义域（@def:mrat-domain）。
- 支配有理映射$X \dashrightarrow Y$对应于同态$k(Y) \to k(X)$（@thm:mrat-function-fields）。两个不可约簇双有理等价，当且仅当它们有同构的非空开集（@cor:mrat-birational）。
- 若$\operatorname{char} k \ne 2$，不可约二次超曲面是有理的（@prop:mrat-quadric），而曲线$y^2 = x^3 - x$不是（@prop:mrat-cubic-not-rational）。若一条曲线有来自$\mathbb{P}^1$的支配有理映射，则它是有理的（@cor:mrat-luroth）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{O}_X(U)$ | 开集$U \subseteq X$上的正则函数环 | @sec:mrat-regular |
| $\mathcal{O}_{X,p}$ | $X$在$p$处的局部环，其极大理想为$\mathfrak{m}_p$ | @sec:mrat-regular |
| $\sigma$, $\Sigma_{n,m}$ | $\mathbb{P}^n \times \mathbb{P}^m$的塞格雷嵌入及其像 | @sec:mrat-products |
| $\Delta_Y$, $\Gamma_\varphi$ | $Y$的对角线和$\varphi$的图像 | @sec:mrat-products |
| $\nu_d$ | 由所有次数为$d$的单项式给出的韦罗内塞嵌入 | @sec:mrat-veronese |
| $X \dashrightarrow Y$ | 有理映射 | @sec:mrat-rational |
| $\operatorname{dom} \varphi$ | $\varphi$的定义域 | @sec:mrat-rational |
| $k(X)$ | 不可约变种的函数域 $X$ | @sec:mrat-rational |
| $\kappa$ | $\mathbb{P}^2$的二次克雷莫纳变换 | @sec:mrat-rational-varieties |
