---
title: 均方
---

最大值只看最差的类。对所有的类取平方的平均值是多少？

## 先看一张表

对于$x = 10^6$，我们把误差$\pi(x; q, a) - \frac{\operatorname{li}(x)}{\varphi(q)}$平方，再对所有与$q$互素的类和所有$q \le Q$求和。如果一个类的素数像随机落下的小球一样落入其中，那么平方的平均值大约等于期望的个数$\frac{\pi(x)}{\varphi(q)}$。于是模$q$的各类合起来给出$\pi(x)$，所有模数合起来给出$Q \pi(x)$。

| $Q$ | 平方和除以$Q \pi(x)$ | 对$\psi$同样计算，再除以$Q x \log x$ |
| --- | --- | --- |
| 10 | 0.135 | 0.020 |
| 32 | 0.099 | 0.036 |
| 100 | 0.106 | 0.074 |
| 316 | 0.155 | 0.136 |
| 1000 | 0.224 | 0.208 |

素数的分布比随机小球更均匀。在表中，两个商从$Q = 32$起不断增大，但都小于1。下面的定理给出：当$Q$不比$x$小很多时，结果不超过$Q x \log x$那么大的量。

::: theorem thm:anbv-bdh (巴巴恩、达文波特和哈伯斯塔姆)
设 $A > 0$。对所有 $x \ge 3$ 和 $1 \le Q \le x$
$$ \sum_{q \le Q} \ \sum_{\substack{a \bmod q \\ \gcd(a, q) = 1}} \Big| \psi(x; q, a) - \frac{x}{\varphi(q)} \Big|^2 = O(Q x \log x) + O_A\Big( \frac{x^2}{(\log x)^A} \Big) . $$ {#eq:anbv-bdh}
第一个常数是绝对的。对于第二个常数，这个证明无法计算它。因此，该和为 $O_A(Q x \log x)$ 对于 $x (\log x)^{-A} \le Q \le x$。
:::

这就是**巴巴恩-达文波特-哈伯斯塔姆定理**。

::: proof
设$L = \log x$，并令$V$为左边部分。我们对$\chi \ne \chi_0$和$\psi'(x, \chi_0) = \psi(x, \chi_0) - x$取$\psi'(x, \chi) = \psi(x, \chi)$。

*第一步：正交性。* 由@eq:anbv-class-formula可知，类$a$中的误差为$\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \, \psi'(x, \chi)$。我们把平方展开，并对$a$求和。由@thm:anch-orthogonality可知，只剩下相同特征配对的项：
$$ \sum_{\substack{a \bmod q \\ \gcd(a, q) = 1}} |E(x; q, a)|^2 = \frac{1}{\varphi(q)} \sum_{\chi \bmod q} |\psi'(x, \chi)|^2 . $$ {#eq:anbv-parseval}

*第二步：原始特征。* 对模 1 的特征取$\psi'(x, 1) = \psi(x) - x$。由@lem:anbv-reduction和$(u + v)^2 \le 2u^2 + 2v^2$可知$|\psi'(x, \chi)|^2 \le 2 |\psi'(x, \chi^*)|^2 + 2 (\omega(q) L)^2$。最后一项在$V$中至多产生$2L^2 \sum_{q \le Q} \omega(q)^2 = O(Q L^4)$，这等于$O(QxL)$。其余各项我们按模数归并，如@eq:anbv-collected所示。取@lem:anbv-phi-sum
$$ V \le 2C \sum_{r \le Q} \frac{1 + \log(Q/r)}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, |\psi'(x, \chi)|^2 + O(QxL) . $$ {#eq:anbv-square-collected}

*第三步：小模数。* 设$R_1 = L^{A + 2}$。对于$r \le R_1$，至多有$\varphi(r)$个特征，且由@lem:anbv-small-conductors和$D = A + 2$可知，每个$|\psi'(x, \chi)|^2$都不超过$O_A(x^2 e^{-\kappa \sqrt L})$。这些$r$的贡献为$O(R_1 (1 + L)) \cdot O_A(x^2 e^{-\kappa \sqrt L}) = O_A(x^2 L^{-A})$。

*第四步：大模数。* 取一个分块$R < r \le 2R$，其中$R = 2^i R_1 < Q$。同样有$\frac{1}{\varphi(r)} \le \frac1R \cdot \frac{r}{\varphi(r)}$。对特征的大筛法（@thm:anls-multiplicative），取$a_n = \Lambda(n)$和$\sum_{n \le x} \Lambda(n)^2 \le 4xL$，得到
$$ \sum_{R < r \le 2R} \frac{1}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, |\psi(x, \chi)|^2 \le \frac1R (x + 4R^2) \cdot 4xL = 4xL \Big( \frac xR + 4R \Big) . $$
这个分块在@eq:anbv-square-collected中含有因子$1 + \log \frac QR$。含$\frac xR$的项加起来不超过$(1 + L) \cdot 4xL \cdot \frac{2x}{R_1} = O(x^2 L^{-A})$。对含$R$的项，我们从最后一块开始编号，于是$R \le 2^{-j} Q$，且对$j = 0, 1, \dots$有$\frac QR \le 2^{j + 1}$。那么$R \big( 1 + \log \frac QR \big)$的和不超过$Q \sum_{j \ge 0} \frac{j + 2}{2^j} = 6Q$。这些项的贡献为$O(QxL)$。

*最后一个结论。* 当$Q \ge x L^{-A}$时，有$QxL \ge x^2 L^{1 - A} \ge x^2 L^{-A}$。所以第二项是$O_A(QxL)$。
:::

@fig:anbv-bdh表明，这个和从下方趋近于直线$Qx \log x$。当$Q = x$时，商趋于1（@exr:anbv-bdh-asymptotic）。

::: figure fig:anbv-bdh {fig=t3-anbv-bdh width=0.85}
$\psi$的平方和，对所有$Q \le 1000$计算，两坐标轴均为对数刻度。实线：$x = 10^6$。虚线：$x = 10^5$。点线：$x = 10^4$。细直线是相同$x$的$Q x \log x$。
:::

## 为什么允许更大的模数

对于$Q > \sqrt x$ @thm:anbv-bombieri-vinogradov没有说明什么，而这里$Q$可能几乎大到与$x$一样。原因在于类的数量。截至$Q$，有$\sum_{q \le Q} \varphi(q) \approx 0.304 \, Q^2$个类。对于$Q \ge x (\log x)^{-A}$，该定理说明一个类的均方至多为常数倍$\frac{x \log x}{Q}$，它是随机误差的大小。因此对于几乎所有的$q$与$a$对，误差都很小。

我们能回到最差的类吗？最大的平方不超过所有平方之和。假设和@eq:anbv-bdh对每个$Q$都是$O(Qx \log x)$，正如表格所示。由柯西不等式，$q \le Q$的最大误差之和至多为$O(Q \sqrt{x \log x})$，而这只有在$Q < \sqrt x$时才小于$x$。我们遇到同样的障碍。而且对一个固定的类，比如$a = 1$，均方没有给出任何信息。

::: check chk:anbv-mean-square
1. 对于$q = 5$和$x = 100$，从@sec:anbv-opening中的表计算$\pi(100; 5, a)$的误差平方和。
2. 如果$\psi(x; q, a)$对所有$a$的值都相同，那么是哪个$\chi$对@eq:anbv-parseval起主要作用？
:::
