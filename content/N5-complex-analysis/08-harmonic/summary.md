---
title: 本章小结
---

- 全纯函数的实部是调和的。在单连通区域上，每个调和函数都是某个全纯函数的实部，因此有调和共轭（@thm:harm-real-part，@thm:harm-conjugate-exists）。
- 调和函数是其在区域中每条圆上的值的平均值（@thm:harm-mean-value）。因此，除非它是常数，否则它在内部没有极值，且有界区域上的狄利克雷问题至多有一个解（@thm:harm-maximum，@cor:harm-uniqueness）。
- 泊松核 $P_r(t) = \frac{1 - r^2}{1 - 2r \cos t + r^2}$ 为正，平均值为 $1$，并在 $r \to 1$ 时集中于 $t = 0$（@prop:harm-kernel-properties）。
- 闭圆盘邻域上的调和函数是其边界值的泊松积分（@thm:harm-poisson-formula）。对每个连续函数 $g$，泊松积分给出圆盘中狄利克雷问题的解（@thm:harm-dirichlet-disc）；施瓦茨公式给出实部为 $g$ 的全纯函数（@prop:harm-schwarz-formula）。
- @alg:harm-poisson 用梯形法则计算泊松积分，@alg:harm-relax 用网格上的松弛法求解离散问题。
- 哈纳克不等式用中心处的值来界定圆盘上的正调和函数（@thm:harm-harnack）。由此得到调和函数的刘维尔定理，以及递增函数列的哈纳克原理（@cor:harm-liouville，@thm:harm-harnack-principle）。
- 具有平均值性质的连续函数是调和函数（@thm:harm-mean-value-converse）。由此可知，一个在实轴某线段上为$0$的调和函数，以及在此处为实值的全纯函数，可通过反射延拓至该线段两侧（@thm:harm-schwarz-reflection）。
- 调和函数描述稳态热传导、静电学和理想流动。复势$\Phi$给出速度$\overline{\Phi'}$（@def:harm-complex-potential），上半平面的狄利克雷问题具有泊松核$Q_y$（@prop:harm-half-plane）。
