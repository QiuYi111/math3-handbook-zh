---
title: 练习
---

::: exercise exr:fagr-z4 {level=1}
写出$\mathbb{Z}/4\mathbb{Z}$的特征表，并通过相加四个数验证$\chi_1$与$\chi_3$的正交性。
:::

::: exercise exr:fagr-indicator {level=1}
设$f$在$\mathbb{Z}/N\mathbb{Z}$的类$0$上取$1$，在其余各类上取$0$。求$\hat f$，并对它验证普朗歇尔恒等式。
:::

::: exercise exr:fagr-count-64 {level=1}
按第9.6节的规则，基2变换在$64$个点上需要多少次复数乘法？与直接求和比较。
:::

::: exercise exr:fagr-bits {level=2}
求$(\mathbb{Z}/2\mathbb{Z})^3$的所有特征。其中有多少个特征在$(1, 1, 0)$和$(0, 1, 1)$处的值都是$1$？
:::

::: exercise exr:fagr-mod-eight {level=2}
证明$(\mathbb{Z}/8\mathbb{Z})^\times$中每个元素的平方都是$1$。求模$8$的狄利克雷特征，并把类$3$的示性函数写成这些特征的线性组合。
:::

::: exercise exr:fagr-circulant-row {level=2}
求第一行为$(2, -1, 0, -1)$的循环矩阵的特征值，并求它的一组正交归一特征向量。
:::

::: exercise exr:fagr-walsh-square {level=2}
由@eq:fagr-walsh-blocks用归纳法证明，不用特征，$W_n$是对称的，且$W_n^2 = 2^n I$。
:::

::: exercise exr:fagr-six {level=2}
用@eq:fagr-coprime-step通过$p = 2$和$q = 3$计算$a = (1, 2, 3, 4, 5, 6)$的普通和。该方法计数多少次乘法？直接求和计数多少次？
:::

::: exercise exr:fagr-cube-walk {level=2}
一个漫步者在$(\mathbb{Z}/2\mathbb{Z})^n$上行走，从$0$出发。每一步，它以概率$\frac12$原地不动。否则，它改变$n$个位中的一个，每个位被改变的概率相同。

1. 证明该步把$\chi_a$的系数乘以$1 - \frac{|a|}{n}$，其中$|a|$是$a$中1的个数。
2. 对$n = 3$，求经过$t$步后位于$0$的概率$p_t(0)$。对$t = 2$的情况，通过列举路径来验证。
:::

::: exercise exr:fagr-poisson {level=3}
设$H$是$G$的一个子群。证明泊松求和公式
$$ \frac{1}{|H|} \sum_{x \in H} f(x) = \sum_{\chi = 1 \text{ on } H} \hat f(\chi) , $$
并对$G = \mathbb{Z}/N\mathbb{Z}$在$N = mn$的情形，推出
$$ \frac1n \sum_{j=0}^{n-1} f(mj) = \sum_{l=0}^{m-1} \hat f(ln) . $$
$H = G$对应第9.3节的哪个公式？
:::

::: exercise exr:fagr-orthogonality-again {level=3}
用另一种方法证明@thm:fagr-orthogonality。说明特征$\chi \ne \chi_0$的所有取值都是某个$m \ge 2$的全部$m$次单位根，并且每个取值出现的次数相同。然后使用@thm:uni-sum-zero。
:::

::: exercise exr:fagr-inversion-again {level=3}
证明@thm:fagr-inversion，不用特征构成基这一事实。先证明$\sum_\chi \chi(x) = 0$对$x \ne 0$成立，其中有一个特征$\psi$使得$\psi(x) \ne 1$。然后把$\hat f(\chi)$的定义代入@eq:fagr-inversion的右边。
:::

::: exercise exr:fagr-radix-three {level=3}
设$N = 3m$。写出三个类似@eq:fagr-step的公式，分别适用于$A_k$、$A_{k+m}$和$A_{k+2m}$，其中$0 \le k < m$。证明对$N = 3^n$，该方法用因子$\omega_N^{-sk}$做$\frac{2N}{3} \log_3 N$次乘法，其中$s = 1, 2$，不计与固定的三次单位根的乘积。
:::

::: exercise exr:fagr-double-dual-again {level=3}
对$G = \mathbb{Z}/N\mathbb{Z}$手算证明@thm:fagr-double-dual：列出$\hat G$的特征。然后证明：若定理对$G$和$H$成立，则它对$G \times H$也成立。
:::

::: exercise exr:fagr-cooley-tukey {level=4 source=cooley1965}
库利和图基对每个乘法及随后的一个加法计为一次运算。

1. 对$N = r_1 r_2$，用直接和通过$p = r_1$和$m = r_2$计算@eq:fagr-general-step。证明$N(r_1 + r_2)$次运算就够了。
2. 证明$N(r_1 + \dots + r_n)$次运算对$N = r_1 \cdots r_n$就够了。
3. 设所有$r_i$都等于$r$。证明该数是$N \log_2 N \cdot \frac{r}{\log_2 r}$，并求使它最小的整数$r \ge 2$。与$r = 2$相比，改进了多少？
:::

::: exercise exr:fagr-dirichlet-four {level=4 source=dirichlet1837}
按狄利克雷的证明方法讨论$q = 4$。设$\chi$是模$4$的特征，满足$\chi(3) = -1$。

1. 证明 $\frac23 \le L(s, \chi) \le 1$ 对于 $s \ge 1$，并且 $L(1, \chi) = \frac{\pi}{4}$。
2. 证明 $L(s, \chi) = \prod_p \big( 1 - \chi(p) p^{-s} \big)^{-1}$ 对于 $s > 1$。推得 $\sum_p \chi(p) p^{-s}$ 在 $s \to 1$ 下保持有界。
3. 可得存在无穷多个素数 $p \equiv 1$ 和无穷多个素数 $p \equiv 3 \pmod 4$。
:::

::: exercise exr:fagr-compute {level=2 compute=true}
写出直接变换和基数为2的就地变换。对于$N = 2^4, 2^6, \dots, 2^{16}$和随机实数$a_j$在$[-1, 1]$中，打印两次乘法的次数、两次计算的次数以及两个结果之间的最大差值。在$2^{16}$处的直接求和需要$4.3 \cdot 10^9$次乘法，这可能需要几分钟，因此从较小的$N$开始。当$N$变为原来的四倍时，每次计算的增长因子是多少？
:::

::: exercise exr:fagr-lean {level=2 lean=true}
兰兰的`ZMod.dft`是`ZMod N`上的普通和。在Lean中陈述并证明：`Φ : ZMod N → ℂ`的变换的变换是$j \mapsto N \, \Phi(-j)$。为何此处的因子是$N$，而在@eq:fagr-twice中却是$\frac{1}{|G|}$？
:::

## 谈谈它

- 一个有八个小时的钟面上的波，其速度不可能超过$\chi_4$。向同学解释为什么$\chi_7$是一个缓慢的波，以及这与电影中轮子看起来倒转的现象有何关系。
- $G$的变换无需积分也无需极限。讨论在有限群的情况下，第三章的哪些步骤会变简。
- 项目：录制1秒长的音乐音，计算它的快速变换，并从最大的系数中找出各个音符。解释录音时长如何限制频率的精度。
