---
title: 两种基下的跳跃
---

许多信号除了少数跳跃点外都很光滑。图片的一行在物体边缘处发生跳跃。我们比较在哈尔基和傅里叶基中误差下降得有多快。

在正交基中，$f \in L^2[0,1]$的最佳逼近$f_k$保留最大的 $k$ 个系数，如@sec:sprs-opening所示。哈尔系统是$L^2[0,1]$（@prop:hilb-haar-complete）的一组正交基。其函数$\psi_{j,l}$在区间$[l 2^{-j}, (l+1) 2^{-j})$的左半部分高度为$2^{j/2}$，在右半部分高度为$-2^{j/2}$。

::: proposition prop:sprs-piecewise (有跳跃的函数) {lean="none: the best k-term Haar approximation of a function with jumps needs the Haar basis of L^2 of the interval as an orthonormal basis, which Mathlib does not have"}
设$f : [0,1) \to \mathbb{R}$只有有限个跳跃，且$f$在每个相邻跳跃点之间的区间上利普希茨连续。

1. 存在常数$C$，使对所有$k \ge 1$，$f$用$k$个哈尔项作最佳逼近的误差都不超过$\frac Ck$。
2. 将$f$以周期$1$作周期延拓，设$s_1, \dots, s_r$为一个周期内各跳跃的高度。则频率满足$|n| \le K$的傅里叶项之和$f_K$满足
$$ K \, \lVert f - f_K \rVert^2 \longrightarrow \frac{1}{2\pi^2} \sum_{l=1}^{r} s_l^2 \quad (K \to \infty) . $$ {#eq:sprs-fourier-jump}
:::

所以有跳跃时，傅里叶误差按$K^{-1/2}$下降，不会更快。若$f$在两端的值不同，周期函数在$0$处也会跳跃。

::: proof
第一部分。设$|f| \le M$，设$L$为所有段的共同利普希茨常数，设$J$为区间$(0,1)$内跳跃的个数。若$\psi_{j,l}$的区间内没有跳跃，就把左半部分的每个点$t$与$t + 2^{-j-1}$比较：
$$ |\langle \psi_{j,l}, f \rangle| \le 2^{j/2} \cdot 2^{-j-1} \cdot L \, 2^{-j-1} = \tfrac14 L \, 2^{-3j/2} . $$ {#eq:sprs-smooth-coefficient}
若跳跃落在区间内，我们只有$|\langle \psi_{j,l}, f \rangle| \le M 2^{j/2} \cdot 2^{-j} = M 2^{-j/2}$。每一层$j$上，这样的区间至多有$J$个。

现在设$n \ge 0$。保留常数项和所有层$j < n$的项。这些共有$2^n$项。对$n \le j < 2n$，再保留区间内含跳跃的项，至多$nJ \le 2^n J$项。其余系数的平方和至多为
$$ \sum_{j \ge n} 2^j \cdot \tfrac{1}{16} L^2 2^{-3j} + \sum_{j \ge 2n} J M^2 2^{-j} = \big( \tfrac{1}{12} L^2 + 2 J M^2 \big) 4^{-n} . $$ {#eq:sprs-haar-tail}
所以$(1 + J) 2^n$项就足以使误差不超过$C_1 2^{-n}$。若$k \ge 1 + J$，取$n$满足$(1 + J) 2^n \le k < (1 + J) 2^{n+1}$，则$2^{-n} < \frac{2(1+J)}{k}$。若$k < 1 + J$，误差至多为$\lVert f \rVert \le M \le M\frac{1+J}{k}$。

第二部分。设$t_1, \dots, t_r$为一个周期内各跳跃的位置。在相邻跳跃点之间，$f$绝对连续（@def:ldiff-absolutely-continuous），且导数$f'$有界。在每一段上分部积分，对$n \ne 0$可得
$$ \hat f(n) = \int_0^1 f(t) e^{-2\pi i n t} \, dt = \frac{1}{2\pi i n} \Big( P(n) + \widehat{f'}(n) \Big) , \qquad P(n) = \sum_{l=1}^{r} s_l e^{-2\pi i n t_l} . $$ {#eq:sprs-parts}
这里$s_l$是$t_l$右侧的值减去左侧的值。由贝塞尔不等式，$\widehat{f'}(n) \to 0$，所以$|P(n) + \widehat{f'}(n)|^2 = |P(n)|^2 + o(1)$。当$R \to \infty$时，$|P(n)|^2$在$R$个连续整数$n$上的平均趋于$\sum_l s_l^2$，因为交叉项$s_l s_m e^{-2\pi i n (t_l - t_m)}$是各项和有界的等比数列。由分部求和，可在和中把$|P(n)|^2$换成它的平均
$$ \lVert f - f_K \rVert^2 = \sum_{|n| > K} |\hat f(n)|^2 = \frac{1}{4\pi^2} \sum_{|n| > K} \frac{|P(n)|^2 + o(1)}{n^2} . $$
由于$K \sum_{|n| > K} n^{-2} \to 2$，$K$与这个和的乘积趋于$\frac{1}{2\pi^2} \sum_l s_l^2$。
:::

每层只有一个哈尔区间被一个跳跃触及，所以每层都要一个大系数。正弦波分布在整个区间上，跳跃会影响所有正弦波（@fig:sprs-jump）。

::: example ex:sprs-step (两种基下的一个阶跃)
在$[0, \frac13)$上$f = 1$，在$[\frac13, 1)$上$f = 0$。则$\lVert f \rVert^2 = \frac13$，常数项的系数为$\frac13$。每一层$j$中恰好有一个区间包含$\frac13$。跳跃把这个区间按$1 : 2$或$2 : 1$分割，因为$2^j \cdot \frac13$的小数部分是$\frac13$或$\frac23$。两种情况下系数的大小都是$2^{j/2} \cdot \frac13 2^{-j}$，平方是$\frac19 2^{-j}$。所以最好的$k \ge 1$项是常数项和层$0, \dots, k-2$的项，且$\lVert f - f_k \rVert^2 = \sum_{j \ge k - 1} \frac19 2^{-j} = \frac49 \, 2^{-k}$。这个函数没有斜率，所以误差比$\frac1k$下降得快得多。对$k = 4, 8, 16$，其平方依次为$0.027778$、$0.0017361$和$0.0000068$。

在傅里叶基下，$|\hat f(n)|^2 = \frac{\sin^2(\pi n/3)}{\pi^2 n^2}$。$|n| \le 4, 8, 16$（即$9$、$17$和$33$项）的平方误差分别为$0.02275$、$0.01119$和$0.00615$。对两个高度为$1$的跳跃，@eq:sprs-fourier-jump预测$\frac{1}{\pi^2 K}$，当$K = 16$时它是$0.00633$。用最大的系数代替最低频的系数只能改进常数，不能改进阶数：最好的$17$项的平方误差为$0.00841$，而不是$0.01119$。
:::

::: figure fig:sprs-jump {fig=c6-sprs-jump width=0.95}
$\frac13$处的阶梯函数分别用$8$个哈尔项（左）和$17$个傅里叶项（右）逼近。哈尔和与阶梯函数只在长度为$\frac1{128}$的区间上不同。
:::

对光滑部分，阶数$\frac1k$确实成立。函数$f(t) = t$在@eq:sprs-smooth-coefficient中取$L = 1$时等号成立，用$k = 2^n$项作最佳逼近的误差为$\frac{1}{\sqrt{12} \, k}$。哈尔基没有斜率。如第7章所述，有$p$个消失矩的小波，在$f$足够光滑时，其系数的阶数为$2^{-j(p + 1/2)}$。

在图片中，边缘是一条曲线，代价更高。在第$j$层，它大约穿过$2^j$个边长为$2^{-j}$的正方形，而不是一个。用同样的计数，正方形上的哈尔基用$k$项时误差的阶为$k^{-1/2}$。

::: check chk:sprs-approximation
1. 阶梯函数在$\frac12$处的哪些哈尔系数不等于$0$？
2. 周期为$1$的函数是利普希茨连续的，没有跳跃。@prop:sprs-piecewise的第二部分说明了什么？
3. 在本章的开头例子中，信号在区间内有高度$4.4$和$5$的跳跃。傅里叶基还能看到哪个别的跳跃？
:::
