---
title: 平滑带噪声的记录
---

## 离散时间信号

::: definition def:ltis-signal (离散时间信号)
离散时间[信号]{.idx}是函数$x \colon \mathbb{Z} \to \mathbb{C}$。我们用方括号记它的值：$x[n]$，称$n$为时间，$x[n]$为样本。若只有有限多个样本不为$0$，信号就称为[有限]{.idx}的。$x$的[能量]{.idx}是$\sum_n \lvert x[n] \rvert^2$，它可以是数或$\infty$。对$1 \le p < \infty$，$\ell^p$是满足$\lVert x \rVert_p = \big( \sum_n \lvert x[n] \rvert^p \big)^{1/p}$有限的信号空间。空间$\ell^\infty$包含有界信号，其范数为$\lVert x \rVert_\infty = \sup_n \lvert x[n] \rvert$。移位$S$把信号延迟一步：$(Sx)[n] = x[n-1]$。
:::

::: lean def:ltis-signal
:::

本书中$\ell^p$表示$\ell^p(\mathbb{Z})$的复值情形，除非某章另有说明。它是定义在$\mathbb{Z}$上的计数测度的空间$L^p$。因此，霍尔德不等式和闵可夫斯基不等式成立，且$\ell^p$是巴拿赫空间。能量有限信号属于$\ell^2$，这是一个希尔伯特空间，其内积为$\langle x, y \rangle = \sum_n \overline{x[n]}\, y[n]$。

对所有$n \in \mathbb{Z}$的求和无需额外说明绝对收敛，因此其项的顺序无关紧要。从时间$0$开始的记录变成在$\mathbb{Z}$上的信号，具有$x[n] = 0$，持续时间为$n < 0$。记录是真实的，但$e^{i\omega n} = \cos \omega n + i \sin \omega n$比它的两个部分更容易处理。

## 一个音调进去，同样的音调出来

下面是三种平滑器的对比：
$$ \begin{gathered} y[n] = \frac{x[n-1] + x[n] + x[n+1]}{3}, \qquad y[n] = \frac{x[n-1] + 2 x[n] + x[n+1]}{4}, \\[4pt] y[n] = 0.9\, y[n-1] + 0.1\, x[n] . \end{gathered} $$ {#eq:ltis-three}
只有已知$y[n-1]$时，第三行才能算出$y[n]$。对于从时间$0$开始的记录，我们从静止出发，取$y[n] = 0$（$n < 0$），再依次计算$y[0], y[1], \dots$。

把音调$x[n] = e^{i\omega n}$输入第二个平滑器。这里$\omega$是频率，单位是弧度每样本。因为$x[n-1] = e^{-i\omega} x[n]$和$x[n+1] = e^{i\omega} x[n]$，
$$ y[n] = \Big( \frac14 e^{-i\omega} + \frac12 + \frac14 e^{i\omega} \Big) e^{i\omega n} = \frac{1 + \cos \omega}{2}\, e^{i\omega n} = \cos^2\!\Big( \frac{\omega}{2} \Big)\, e^{i\omega n} . $$ {#eq:ltis-cos-squared}
输出仍是同一个音调，只是乘以一个与$n$无关的数。缓慢的音调几乎不变地通过。最快的音调是$\omega = \pi$，即$1, -1, 1, -1, \dots$。平滑器把它去掉。

三个相邻点的平均给出数值$\frac13(1 + 2\cos\omega)$。在$\omega = \pi$处，它是$-\frac13$。所以最快的音调有三分之一通过，符号相反。

对递推关系，我们试取$y[n] = c\, e^{i\omega n}$。方程要求$c = 0.9\, c\, e^{-i\omega} + 0.1$，所以
$$ c = \frac{0.1}{1 - 0.9\, e^{-i\omega}} . $$ {#eq:ltis-recursion-factor}
这个数在$\omega = 0$处是$1$，在$\omega = \pi$处是$\frac{0.1}{1.9} = \frac{1}{19}$。两者之间它不是实数。大小$\lvert c \rvert$表示音调出来后有多响，角度表示它晚了多少。

::: example ex:ltis-smoothers (同一段记录上的三种平滑器)
@fig:ltis-smoothers的记录是$x[n] = \cos \frac{2\pi n}{100} + w[n]$。其中$w[n]$是独立的正态随机数，均值为$0$，标准差为$0.4$。我们把这300个样本上的输出与余弦比较，样本范围是$100 \le n < 400$。记录的均方根误差是$0.386$。三个相邻样本的平均把它降到$0.217$，权重$\frac14, \frac12, \frac14$把它降到$0.229$。递推给出$0.350$。但这个误差大部分是延迟：与平移8个样本的余弦相比，误差是$0.128$。

信号的音调在$\omega = \frac{2\pi}{100}$处。在那里，@eq:ltis-recursion-factor的大小为$0.859$，角度为$-0.507$。所以输出滞后$0.507/\omega = 8.07$个样本，其高度降到原来的$86$%。
:::

## 两条共同的性质

::: definition def:ltis-lti (线性时不变系统)
设$V$是满足$S(V) = V$的信号组成的向量空间。$V$上的一个[系统]{.idx}是从$V$到信号的映射$T$。**线性时不变系统**是一个线性映射$T$，满足：对所有$x \in V$，都有$T(Sx) = S(Tx)$。
:::

::: lean def:ltis-lti
:::

线性是指我们可以把输入拆成几部分，再把各部分的输出加起来。时不变是指输入延迟多久，输出也延迟同样久，其他都不变。我们用 LTI 表示*线性时不变*。

前两个平滑器在所有信号空间上是线性时不变系统。递推关系在信号在某个时间之前满足$0$的信号空间$V$上是线性时不变的，其中时间可能依赖于信号。如果输入延迟一步，则整个计算过程也延迟一步。

系统$y[n] = x[n]^2$是时不变的，但不是线性的。系统$y[n] = x[2n]$每隔一个样本取一个：第偶数个样本全留下。它是线性的，但不是时不变的：对$x = Sz$，它给出$z[2n - 1]$，而延迟后的输出是$z[2n - 2]$。

为什么一个音调保持它的频率？音调$e_\omega[n] = e^{i\omega n}$满足$S e_\omega = e^{-i\omega} e_\omega$，所以它是平移的特征向量。一个 LTI 系统$T$，如果它的空间包含$e_\omega$，就满足$S(Te_\omega) = T(Se_\omega) = e^{-i\omega}\, Te_\omega$。于是$y = Te_\omega$对所有$n$满足$y[n-1] = e^{-i\omega} y[n]$，即$y[n] = y[0]\, e^{i\omega n}$。第1.5节对每个频率计算这个数$y[0]$。

::: check chk:ltis-opening
1. 将$x[n] = \cos \pi n$分别输入三个平滑器。会得到什么？
2. 对于哪个音调$e^{i\omega n}$与$0 \le \omega \le \pi$，三个邻近点的平均值输出为$0$？这个音调一个周期包含多少个样本？
3. 它是$y[n] = n\, x[n]$线性的吗？是时不变的吗？
:::
