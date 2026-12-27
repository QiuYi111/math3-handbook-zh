---
title: 本章小结
---

- 前向差分的误差为$O(h)$，中心差分的误差为$O(h^{2})$（@prop:qdr-central-error）。舍入引入的误差量级为$\varepsilon/h$，因此中心差分的最佳步长约为$u^{1/3}$，此时大约能给出10位数字（@prop:qdr-best-step）。复数步长什么都不减，且能给出满精度（@def:qdr-complex-step）。
- 求积公式$Q_n(f) = \sum_j w_j f(x_j)$的精确度为$d$，如果它对所有次数不超过$d$的多项式都精确（@def:qdr-degree-exactness）。当$n$个节点固定时，插值求积公式的精确度至少为$n - 1$，权重为$\int \omega \ell_j$（@prop:qdr-interpolatory）。
- 闭合的牛顿-柯特斯公式使用等间距节点（@def:qdr-newton-cotes）。从$n = 8$可知，某些权重为负数，因此高阶公式会放大误差，甚至发散。
- 皮亚诺核$K(t)$将精确度为$m$的求积公式的误差表示为$\int K f^{(m + 1)}$（@thm:qdr-peano）。若$K$保持同一符号，则误差为$E(x^{m + 1}) f^{(m + 1)}(\xi)/(m + 1)!$，由此可得梯形公式和辛普森公式的精确常数。
- 欧拉-麦克劳林公式将复合梯形公式的误差按$h$的偶次幂展开，系数为伯努利数，并涉及端点处的导数（@thm:qdr-euler-maclaurin）。它解释了罗伯格方法，以及周期函数在整个周期上的快速收敛。
- 节点取在正交多项式的零点处、共$n$个节点的高斯求积公式，对次数不超过$2n - 1$的多项式精确（@thm:qdr-gauss-exact），这是可能达到的最高次数。它的权重为正（@prop:qdr-gauss-weights-positive），误差为$f^{(2n)}(\xi)/(2n)! \int \omega \ell^{2}$，其中$\ell$是首一节点多项式（@thm:qdr-gauss-error），并且对每个连续的$f$都收敛（@thm:qdr-gauss-convergence）。节点和权重是雅可比矩阵的特征值和特征向量的分量（@prop:qdr-golub-welsch）。
- 克莱恩-柯蒂斯求积公式用一次快速傅里叶变换对切比雪夫插值多项式积分（@def:qdr-clenshaw-curtis）。它的权重为正（@prop:qdr-clenshaw-curtis-weights），对大多数函数，其精度几乎与高斯求积一样高。
- 自适应求积用两个求积公式估计每个子区间上的误差，只在估计值太大时才细分（@def:qdr-adaptive，@alg:qdr-adaptive-simpson）。这个估计可能出错，而且没有任何只用有限个函数值的求积公式能保证不被窄峰欺骗。在$d$维时，乘积公式需要$m^{d}$个函数值。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Q_{n}(f)$ | 由$n$个$f$的值构成的求积公式 | @sec:qdr-interpolatory |
| $K(t)$ | 求积公式误差的皮亚诺核 | @sec:qdr-peano |
| $B_{k}$ | 伯努利数$B_k(0)$ | @sec:qdr-euler-maclaurin |
| $B_{k}(x)$ | 次数为$k$的伯努利多项式 | @sec:qdr-euler-maclaurin |
