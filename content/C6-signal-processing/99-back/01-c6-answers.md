---
title: 测试题答案
---

## 你准备好了吗？

这些是本书开头@sec:c6-are-you-ready的答案。每个答案后的括号注明了讲授该技能的章节，以及该章节主要结果的标签。如果你某道题做错了，请阅读相应章节，然后重做该题。

1. 对于$\xi \ne 0$，我们得到$\hat f(\xi) = \int_{-1/2}^{1/2} e^{-2\pi i x \xi}\, dx = \dfrac{e^{\pi i \xi} - e^{-\pi i \xi}}{2\pi i \xi} = \dfrac{\sin \pi\xi}{\pi\xi}$和$\hat f(0) = 1$。这就是$\operatorname{sinc}(\xi)$。（N8，第5.1节，@ex:ftr-four。）
2. 是的。抽样定理说明了这一点：取$W = 2$，因为$[-1, 1] = [-\frac W2, \frac W2]$，且这些点是$n/W$。它还给出$f(x) = \sum_n f(\frac n2) \operatorname{sinc}(2x - n)$。（N8，第7.6节，@thm:psum-sampling。）
3. 只有$n = 0$这一项不是$0$，且对每个$k$，它都是$1$。因此$(A_0, A_1, A_2, A_3) = (1, 1, 1, 1)$。一个脉冲等量地包含所有频率成分。（N8，第9.6节，@thm:fagr-fft。）
4. 该变换在$L^2(\mathbb{R})$中保持内积。因此该积分等于$\int \overline{f(x)}\, g(x)\, dx$，即$[0, \frac12]$的长度，其值为$\frac12$。（N8，第6.3节，@thm:plch-plancherel。）
5. 奇异值是 $4$、$1$ 和 $\frac12$。条件数是最大值除以最小值，即 $4 / \frac12 = 8$。（A1，第13.4节，@def:condition-number，以及 C3，第1.4节，@thm:cond-perturbation。）
6. 正规方程是$3a + 3b = 7$和$3a + 5b = 10$。因此$b = \frac32$且$a = \frac56$，直线为$y = \frac56 + \frac32 t$。残差为$\frac16$、$-\frac13$和$\frac16$，它们的和为$0$。（A1，第11.2节，@def:normal-equations，以及 C3，第4.6节，@alg:qrl-lsq。）
7. 经过至多$3$步，每种不同的特征值对应一步。在浮点运算中，该方法可能需要额外几步。（C1，第8.6节，@cor:itm-cg-distinct，以及C3，第12.3节。）
8. 和的方差是 $100 \cdot 4 = 400$。均值是和除以 $100$，因此其方差是 $400/100^2 = 0.04$，标准差是 $0.2$。（P1，第7.5节，@thm:variance-of-sum。）
9. 标准差是$3$，且$(X - 10)/3$服从标准正态分布。所以$\mathbb{P}(X > 16) = 1 - \Phi(2) = 0.0228$。（P1，第6.3节，@thm:normal-affine。）
10. 根据并集界，该概率至多为$20 \cdot 0.002 = 0.04$。这些事件不必相互独立。（P1，第1.4节，@thm:union-bound。）
11. $|x|$在$0$处的次梯度是$[-1, 1]$中的数。$|x| + \frac x2$在$0$处的次梯度是$[-\frac12, \frac32]$中的数。这个区间包含$0$，所以$x = 0$是最小值点。（C4，第2.5节，@def:cvxf-subgradient，@prop:cvxf-optimality-subgradient。）
12. 引入剩余变量$s \ge 0$后，约束变为$x_1 + x_2 - s = 3$。因此对偶问题是：最大化$3u$，满足$u \le 1$、$u \le 2$和$-u \le 0$。其最优值为$3$，在$u = 1$处取得。原问题在$(3, 0)$处的值为$3$，所以两个值相等。（C4，第5.6节，@def:lpsx-dual，@thm:lpsx-duality。）
13. 这是在$1$处的软阈值化。因此答案为$3 - 1 = 2$；把$3$换成$0.5$时，答案为$0$，因为$0.5 \le 1$。（C4，第10.2节，@def:prox-soft-thresholding，@prop:prox-soft-thresholding。）
14. 由于$\dfrac{1}{z^2 - 1} = \dfrac{1}{(z - 1)(z + 1)}$，在$1$处的留数为$\frac{1}{1 + 1} = \frac12$。在$-1$处的极点位于圆外。因此积分值为$2\pi i \cdot \frac12 = \pi i$。（N5，第6.1和6.2节，@prop:res-simple-pole，@thm:res-residue-theorem。）
15. 第二行给出$x_2 = -x_3$，第一行给出$x_1 = -2x_2 = 2x_3$。因此零空间是由$(2, -1, 1)$张成的直线。（A1，第4.5节，@def:null-space。）
