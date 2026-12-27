---
title: 答案与解法
---

## 自我检测

::: answer chk:fagr-examples
1. 简单求和是 $\sqrt4 \, X_k$，即 $10, -2 + 2i, -2, -2 - 2i$。平均值是 $\frac52, \frac{-1 + i}{2}, -\frac12, \frac{-1 - i}{2}$。
2. 它们的模是$1$，它们能将和转化为积。
3. $1024^2 = 1048576$.
:::

::: answer chk:fagr-characters
1. $\chi(x)\chi(-x) = \chi(0) = 1$，所以 $\chi(-x) = \chi(x)^{-1}$。对于模长为 $1$的复数，其逆是共轭。
2. 九，由@prop:fagr-product得出。每个值都是两个三次单位根的乘积，因此它是一个三次单位根。
3. $\overline{\chi_2}\chi_5 = \chi_3$不是显而易见的，所以均值是$0$。
:::

::: answer chk:fagr-fourier
1. 它们是$H$的平凡特征在更大群上的延拓，因此共有$\frac{24}{4} = 6$个。
2. 当$\psi = \chi$时$\hat\chi(\psi) = \langle \psi, \chi \rangle$为$1$，对所有其他$\psi$为$0$。
3. 我们要求对所有的$f$都有$\hat f \hat g = \hat f$，所以处处$\hat g = 1$，从而$g = |G| \, \delta_0$。
:::

::: answer chk:fagr-dirichlet
1. $\varphi(12) = 4$.
2. 对于$n \equiv 4 \pmod 5$。
3. 于是对每个$\chi$都有$\chi(a) = 0$，所以左边是$0$，尽管$n \equiv a$。
:::

::: answer chk:fagr-uses
1. 这里 $c(1) = 1$ 和 $c(0) = c(2) = 0$，所以 $\lambda_k = e^{-2\pi i k/3}$：这些数字 $1$、$e^{-2\pi i/3}$ 和 $e^{2\pi i/3}$。
2. $2^n \delta_0$，由和法则@eq:fagr-sum-rule。
3. $k = 1$ 和 $k = N - 1$，其中 $\cos^2 \frac{\pi k}{N}$ 最接近 $1$。
:::

::: answer chk:fagr-fft
1. $\frac{16}{2} \cdot 4 = 32$.
2. $3$是以二进制表示的$011$，而$110$是$6$。因此，$a_3$位于第$6$位。
3. 否则 $q$ 模 $p$ 无逆。不同的数对 $(u, v)$ 得到相同的 $j = qu + pv$，且某些 $j$ 不会出现。
:::

::: answer chk:fagr-multiplication
1. 乘积有$201$个系数，所以$N = 256$。
2. $x^2$的系数$-1$被加到常数项上，因此结果是$(0, 0)$。
3. 计算出的系数有很小的误差，且数字和进位仅对整数定义。
:::

## 解法

::: solution exr:fagr-z4
$\chi_k(j) = i^{jk}$，所以对于$j = 0, 1, 2, 3$，行是$\chi_0 = (1, 1, 1, 1)$、$\chi_1 = (1, i, -1, -i)$、$\chi_2 = (1, -1, 1, -1)$和$\chi_3 = (1, -i, -1, i)$。然后$4 \langle \chi_1, \chi_3 \rangle = 1 \cdot 1 + (-i)(-i) + (-1)(-1) + i \cdot i = 1 - 1 + 1 - 1 = 0$。
:::

::: solution exr:fagr-indicator
只有$j = 0$有贡献，因此对每一个$k$都有$\hat f(k) = \frac1N$。$|f|^2$的均值是$\frac1N$，且$\sum_k |\hat f(k)|^2 = N \cdot \frac{1}{N^2} = \frac1N$。
:::

::: solution exr:fagr-count-64
$\frac{64}{2} \log_2 64 = 32 \cdot 6 = 192$。直接求和需要$64^2 = 4096$次乘法，大约是前者的$21$倍。
:::

::: solution exr:fagr-bits
由 @eq:fagr-walsh-character 可知，它们是 $(-1)^{a_1 x_1 + a_2 x_2 + a_3 x_3}$ 中的八个函数，对应 $a \in (\mathbb{Z}/2\mathbb{Z})^3$。当 $(1, 1, 0)$ 时，其值为 $1$（满足 $a_1 = a_2$），当 $(0, 1, 1)$ 时，其值为 $a_2 = a_3$。因此共有两个，对应 $a = (0, 0, 0)$ 和 $a = (1, 1, 1)$。这与 @thm:fagr-dual-size 一致：两个元素生成的子群包含 $4$ 个元素，以及 $\frac84 = 2$。
:::

::: solution exr:fagr-mod-eight
单位是$1, 3, 5, 7$，并且$9$、$25$和$49$模$8$都等于$1$。所以$\chi(n)^2 = 1$，所有值都是$1$或$-1$。由于$7 \equiv 3 \cdot 5$，一个特征由$\chi(3)$和$\chi(5)$决定。共有$\varphi(8) = 4$个特征，因此四种选择都会出现。$1, 3, 5, 7$处的值是
$$ \chi_0 = (1, 1, 1, 1) , \quad \chi_1 = (1, 1, -1, -1) , \quad \chi_2 = (1, -1, 1, -1) , \quad \chi_3 = (1, -1, -1, 1) , $$
所有都是 $0$，且在偶数的 $n$ 处成立。到 @eq:fagr-progression 与 $a = 3$ 时，$3$ 类的指示量为 $\frac14 (\chi_0 + \chi_1 - \chi_2 - \chi_3)$。
:::

::: solution exr:fagr-circulant-row
矩阵是对称的，因此第一行也是第一列，且$c = (2, -1, 0, -1)$。由@eq:fagr-eigenvalue得$\lambda_k = 2 - e^{-2\pi i k/4} - e^{2\pi i k/4} = 2 - 2\cos \frac{\pi k}{2}$。当$k = 0, 1, 2, 3$时，它是$0, 2, 4, 2$。向量$\frac12 (\chi_k(0), \chi_k(1), \chi_k(2), \chi_k(3))$是$\mathbb{C}^4$的一组标准正交基。
:::

::: solution exr:fagr-walsh-square
对于$n = 0$，这两个结论对矩阵$(1)$都成立。设它们对$V = W_{n-1}$成立。对分块矩阵转置时，位于对角线两侧的两个子块互换，并且每个子块各自转置。这里这两个子块相等，且所有子块都对称，因此$W_n$是对称的。这些子块的乘积为
$$ W_n^2 = \begin{pmatrix} V^2 + V^2 & V^2 - V^2 \\ V^2 - V^2 & V^2 + V^2 \end{pmatrix} = \begin{pmatrix} 2V^2 & 0 \\ 0 & 2V^2 \end{pmatrix} = 2 \cdot 2^{n-1} I = 2^n I . $$
:::

::: solution exr:fagr-six
这里 $j = 3u + 2v$。对于 $u = 0$，内层求和是 $(a_0, a_2, a_4) = (1, 3, 5)$ 的变换，即 $(9, -3 + \sqrt3 \, i, -3 - \sqrt3 \, i)$。对于 $u = 1$，它们是 $(a_3, a_5, a_1) = (4, 6, 2)$ 的变换，即 $(12, -2\sqrt3 \, i, 2\sqrt3 \, i)$。现在 $A_k$ 是第一个列表中的 $k \bmod 3$ 项加上 $(-1)^k$ 乘以第二个列表中对应项。所以
$$ A = \big( 21, \; -3 + 3\sqrt3 \, i, \; -3 + \sqrt3 \, i, \; -3, \; -3 - \sqrt3 \, i, \; -3 - 3\sqrt3 \, i \big) . $$
该方法需要$6 \cdot (2 + 3) = 30$次乘法，直接求和需要$36$次。
:::

::: solution exr:fagr-cube-walk
1. 每一步对取自$e$的每组$n$个列表计算$\mu(0) = \frac12$和$\mu(e) = \frac{1}{2n}$。由@eq:fagr-eigenvalue得$\lambda_a = \frac12 + \frac{1}{2n} \sum_{i=1}^n (-1)^{a_i}$。总和中有$|a|$项等于$-1$，有$n - |a|$项等于$1$，因此$\lambda_a = \frac12 + \frac{n - 2|a|}{2n} = 1 - \frac{|a|}{n}$。
2. 对于$n = 3$，满足$|a| = 0, 1, 2, 3$的列表共有$1, 3, 3, 1$个。由于处处有$\hat p_0 = \frac18$，在$x = 0$处反演可得，对一切$t \ge 1$，有
$$ p_t(0) = \frac18 \Big( 1 + 3 \Big( \frac23 \Big)^t + 3 \Big( \frac13 \Big)^t \Big) . $$
对于$t = 2$，结果为$\frac18 \big( 1 + \frac43 + \frac13 \big) = \frac13$。路径有：两次都保持不变，概率为$\frac14$；或者先翻转一位，再把同一位翻回来，概率为$\frac12 \cdot \frac16 = \frac{1}{12}$。总和为$\frac13$。
:::

::: hint exr:fagr-poisson
在左边代入@eq:fagr-inversion。$\chi$在$H$上的限制是$H$的一个特征，因此它在$H$上的平均值为$1$或$0$。在$\mathbb{Z}/N\mathbb{Z}$中，令$H$是由$m$的$n$倍组成的那些数。则$\chi_k(mj) = e^{2\pi i jk/n}$，并且对所有$j$都等于$1$，当且仅当$n$整除$k$。对于$H = \{0\}$，该公式是$0$处的反演公式。对于$H = G$，它就是$\hat f(\chi_0)$的定义。
:::

::: hint exr:fagr-orthogonality-again
这些值构成一个有限集合，并且在乘法下封闭。若它有$m$个元素，则乘以任一个值都会使这些元素发生置换，因此对每个值$z$都有$z^m = 1$，并且这$m$个值都是$m$次单位根。若$\chi(a) = z$，则$x \mapsto x + a$把方程$\chi(x) = 1$的解映到方程$\chi(x) = z$的解上。
:::

::: hint exr:fagr-inversion-again
乘以$\psi$会置换$\hat G$，所以$S = \sum_\chi \chi(x)$满足$\psi(x) S = S$。@eq:fagr-inversion的右边是$\sum_y f(y) \, \frac{1}{|G|} \sum_\chi \chi(x - y)$，只有$y = x$那项留下。这里需要用到$|\hat G| = |G|$。
:::

::: hint exr:fagr-radix-three
在@eq:fagr-general-step中取$p = 3$，令$E_k, O_k, Q_k$为$s = 0, 1, 2$的内层和。在$k + lm$处，内层和相同，且等于$\omega_N^{-s(k + lm)} = \omega_N^{-sk} \omega_3^{-sl}$。计数满足$M(3m) = 3M(m) + 2m$，其中$M(1) = 0$。
:::

::: hint exr:fagr-double-dual-again
映射$k \mapsto \chi_k$把$\hat G$的特征映到$\mathbb{Z}/N\mathbb{Z}$的特征，这些特征为$k \mapsto e^{2\pi i jk/N} = \chi_k(j)$。对于乘积，$G \times H$的对偶的特征是由@prop:fagr-product给出的关于$(\chi, \psi)$的函数。再对$\hat G \times \hat H$使用同一命题。
:::

::: hint exr:fagr-cooley-tukey
1. 内层求和是长度为$r_2$的$r_1$次变换，共需$r_1 r_2^2 = N r_2$次运算。外层求和对于$k$的$N$个取值中的每一个，都有$r_1$项。
2. 将第一部分的$r_2$换成$r_2 \cdots r_n$来使用，并对$n$作归纳。
3. $\frac{r}{\log_2 r}$是$2$，$1.893$和$2$对于$r = 2, 3, 4$。函数$\frac{x}{\log x}$在$x = e$之前递减，之后递增。收益介于$5$和$6$个百分点之间。
:::

::: hint exr:fagr-dirichlet-four
1. 该级数为$1 - 3^{-s} + 5^{-s} - \cdots$，其各项的绝对值递减到$0$。当$s = 1$时，在$[0, 1]$上积分$\frac{1}{1 + x^2} = 1 - x^2 + \dots \pm x^{2n} + r_n(x)$，其中$|r_n(x)| \le x^{2n+2}$。
2. 将$p \le P$上的有限乘积展开成几何级数，并利用$n$的唯一分解。该乘积的对数与$\sum_p \chi(p) p^{-s}$之差至多为$\sum_p p^{-2s}$，因为当$|u| \le \frac12$时$|\log(1 - u) + u| \le u^2$成立。
3. 对$a = 1$和$a = 3$使用@eq:fagr-prime-sum。含$\chi_0$的项趋于无穷大。
:::

::: solution exr:fagr-compute
程序是`examples/N8/fft/fft.go`中的`DFT`和`InPlace`。表格显示了在配备 2.0 GHz 处理器的共享虚拟服务器上，在 Go 1.26 中运行一次的结果。时间以毫秒为单位，并且会随运行次数和机器不同而变化。

| $N$ | $N^2$ | $\frac N2 \log_2 N$ | 直接 | 快速 | 最大差值 |
| --- | --- | --- | --- | --- | --- |
| $2^4$ | $256$ | $32$ | $0.0036$ | $0.0004$ | $1.1 \cdot 10^{-15}$ |
| $2^6$ | $4096$ | $192$ | $0.021$ | $0.0018$ | $4 \cdot 10^{-15}$ |
| $2^8$ | $65536$ | $1024$ | $0.34$ | $0.0083$ | $2.2 \cdot 10^{-14}$ |
| $2^{10}$ | $1048576$ | $5120$ | $8.6$ | $0.046$ | $8 \cdot 10^{-14}$ |
| $2^{12}$ | $16777216$ | $24576$ | $485$ | $0.215$ | $3.6 \cdot 10^{-13}$ |
| $2^{14}$ | $268435456$ | $114688$ | $9800$ | $0.98$ | $1.9 \cdot 10^{-12}$ |
| $2^{16}$ | $4294967296$ | $524288$ | $220000$ | $5.8$ | $8.2 \cdot 10^{-12}$ |

当 $N$ 变为原来的四倍时，直接计数增长了 $16$ 倍。在此运行中，直接时间从 $2^6$ 增长到 $16$ 到 $56$，增长幅度超过 $N$。可能的原因是此时需要从内存的远距离位置读取 $w_r$。快速计数从 $N = 2^n$ 增长到 $2^{n+2}$，增长倍数为 $4 \cdot \frac{n + 2}{n}$；快速时间从 $4$ 增长到 $6$。使用 $N = 2^{16}$ 方法进行变换及其逆变换，输入的误差为 $1.2 \cdot 10^{-15}$。这表明表中的差异主要来自直接求和，其将 $N$ 个四舍五入的项相加。
:::

::: solution exr:fagr-lean
Mathlib 中这个命题是引理`ZMod.dft_dft`。

```lean
import Mathlib

example (N : ℕ) [NeZero N] (Φ : ZMod N → ℂ) :
    ZMod.dft (ZMod.dft Φ) = fun j ↦ (N : ℂ) • Φ (-j) :=
  ZMod.dft_dft Φ
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。

普通求和是我们在$\mathbb{Z}/N\mathbb{Z}$上的变换的$N$倍。做两次变换得到因子$N^2$，且$N^2 \cdot \frac1N = N$。
:::
