---
title: 本章小结
---

- $\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点是$\mathbf{f}$的零点（@eq:lzn-system）。单摆、捕食者-猎物系统、竞争物种和SIR模型（@eq:lzn-sir）有孤立平衡点；对SIR模型而言，还有一整段平衡点。SIR模型有阈值$\rho = \gamma/\beta$：当且仅当$S > \rho$时（@ex:lzn-sir），感染者数量增长。
- 在$\mathbf{p}$处的线性化是$\mathbf{y}' = A\mathbf{y}$，雅可比矩阵为$A = D\mathbf{f}(\mathbf{p})$（@def:lzn-linearization）。时间$t$映射在$\mathbf{p}$处的导数是$e^{tA}$（@prop:lzn-flow-derivative），但这本身并不能说明当$t \to \infty$时的情况。
- 对每个$\varepsilon > 0$，存在一个内积使$(A\mathbf{y}, \mathbf{y})_* \le (\alpha + \varepsilon)|\mathbf{y}|_*^2$，其中$\alpha$是特征值实部的最大值（@lem:lzn-adapted）。沿趋于$\mathbf{0}$的解，欧几里得范数可能增长（@fig:lzn-adapted-norm）。
- 若$A$的所有特征值实部为负，则$\mathbf{p}$以任意速率$\mu < -\alpha$吸引邻近解（@thm:lzn-attracting）。若所有特征值实部为正，则邻近解会离开（@prop:lzn-repelling）。
- 若没有特征值的实部为$0$，则该平衡点是双曲的（@def:lzn-hyperbolic），此时$\mathbb{R}^n = E^s \oplus E^u$。在双曲平衡点附近，流与它的线性化拓扑共轭（@def:lzn-conjugate）（@thm:lzn-hartman-grobman）。在一维情形，共轭由到达某点所需的时间构造（@prop:lzn-one-dimension）。共轭保持轨道和时间方向，但不能区分节点与焦点，也不保持速率。
- 双曲平衡点的稳定集是光滑流形，在$\mathbf{p}$附近，它是从$E^s$到$E^u$的映射图象，并与$E^s$相切（@def:lzn-stable-set，@thm:lzn-stable-manifold）。对于具有小利普希茨非线性项的平面鞍点，在有界函数上作压缩映射可得到该图象（@prop:lzn-planar-saddle）。$E^s$的逆像收敛到它（@fig:lzn-graph-transform）。
- 平面鞍点流形的分支可通过沿特征向量从鞍点附近的一点积分求得：不稳定分支向前积分，稳定分支向后积分（@alg:lzn-unstable-manifold）。在阻尼杜芬方程中，稳定流形分开了两个汇的吸引域（@fig:lzn-stable-manifold）。
- 在中心处，高阶项起决定作用：$x' = -y + \varepsilon x r^2$，$y' = x + \varepsilon y r^2$根据$\varepsilon$（@prop:lzn-center-fails）的符号吸引、排斥或形成闭合轨道。
- 双曲平衡点在小参数变化下仍存在。在鞍结分岔中，一个节点和一个鞍点相遇并消失（@eq:lzn-saddle-node）。在霍普夫分岔中，一对复特征值穿过虚轴，产生半径约为$\sqrt\mu$的周期轨道（@thm:lzn-hopf，@fig:lzn-hopf）。
