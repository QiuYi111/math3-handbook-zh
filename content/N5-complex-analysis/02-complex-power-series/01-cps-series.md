---
title: 复变函数的级数
---

复数级数 $\sum_{n \ge 0} a_n$ 收敛，是指其部分和 $s_n = a_0 + \dots + a_n$ 在 $\mathbb{C}$ 中收敛。由于 $|\operatorname{Re} w|, |\operatorname{Im} w| \le |w| \le |\operatorname{Re} w| + |\operatorname{Im} w|$，级数 $\sum a_n$ 收敛当且仅当 $\sum \operatorname{Re} a_n$ 和 $\sum \operatorname{Im} a_n$ 都收敛，此时
$$ \sum_{n=0}^\infty a_n = \sum_{n=0}^\infty \operatorname{Re} a_n + i \sum_{n=0}^\infty \operatorname{Im} a_n . $$
一个收敛级数的项趋于$0$，因为$a_n = s_n - s_{n-1}$。

## 绝对收敛

级数$\sum a_n$在$\sum |a_n|$收敛时绝对收敛，如同N1（绝对收敛）。平面$\mathbb{C}$是完备的，因此绝对收敛的级数收敛，如同N3（@thm:nsp-absolute-series）。

N1 中关于绝对收敛级数的两个定理可沿用同样的证明。绝对收敛级数的重排仍绝对收敛，且和不变（@prop:ser-rearrange-absolute）。两个绝对收敛级数的柯西乘积，即系数为 $c_n = \sum_{k=0}^{n} a_k b_{n-k}$ 的级数 $\sum c_n$，绝对收敛，其和等于两和之积（@thm:cauchy-product）。

## 平面内的集上的一致收敛

设 $E$ 是复数集，设 $f_n \colon E \to \mathbb{C}$ 是函数。序列 $f_n$ 在 $E$ 上一致收敛到 $f$，当
$$ \sup_{z \in E} |f_n(z) - f(z)| \to 0 . $$
这就是映射到度量空间 $\mathbb{C}$ 的一致收敛（度量），如 N3 第7章所述。级数 $\sum f_n$ 在 $E$ 上一致收敛，是指其部分和一致收敛。连续函数的一致极限是连续的（@thm:nsp-uniform-limit），所以连续函数的一致收敛级数之和是连续的。

N1 和 N3 证明了实值函数的下一个判别法（@thm:weierstrass-m-test，@prop:nsp-m-test）。复值函数的证明过程相同。

::: proposition prop:cps-m-test (魏尔斯特拉斯 M 判别法)
设$f_n \colon E \to \mathbb{C}$是集合$E \subseteq \mathbb{C}$上的函数，设$M_n$为满足$|f_n(z)| \le M_n$对所有$z \in E$和$\sum M_n < \infty$成立的数。则$\sum f_n$在$E$的每一点上绝对收敛，并在$E$上一致收敛，其和$f$满足
$$ \Big| f(z) - \sum_{k=0}^{n} f_k(z) \Big| \le \sum_{k=n+1}^{\infty} M_k \qquad \text{for all } z \in E . $$ {#eq:cps-m-test}
如果每个$f_n$在$E$上连续，那么$f$在$E$上连续。
:::

::: proof
对每个 $z$，级数由与 $\sum M_n$ 比较而绝对收敛。$\sum f_k(z)$ 在 $n$ 项之后的余项，其模不超过 $\sum_{k > n} M_k$，由此得 @eq:cps-m-test。右边不依赖于 $z$，且趋于 $0$，所以收敛是一致的。最后的结论来自 @thm:nsp-uniform-limit。
:::

::: lean prop:cps-m-test
:::

M 判别法要求绝对界。它看不出仅因项相消而一致收敛的级数，而 @exr:cps-fejer 给出了这样的级数。不过，对幂级数而言，M 判别法仍是主要工具。

::: pitfall pit:cps-uniform-open
一个级数可以在开集的每点收敛，却不在该集合上一致收敛，如几何级数在 $|z| < 1$ 上所示：其余项 $z^{n+1}/(1 - z)$ 在那里无界。当 $M_n = r^n$ 时，M 判别法给出在每个闭圆盘 $|z| \le r$ 上的一致收敛，其中 $r < 1$。对连续性来说这无关紧要。开圆盘中的每点都位于这样的闭圆盘内，而某点处的连续性只依赖于该点附近的值。
:::

在开集的每个紧子集上一致收敛，是本书后续内容所需要的正确概念。单位圆盘的每个紧子集都包含在一个闭圆盘 $|z| \le r$ 内，其中 $r < 1$，所以几何级数按此意义在单位圆盘上收敛。

::: check chk:cps-series
1. 级数$\sum_{n \ge 0} \left( \frac{1 + i}{2} \right)^n$是否收敛？求其和。
2. 证明$\sum_{n \ge 1} \frac{z^n}{n^3 + |z|}$在$|z| \le 1$上一致收敛。
3. 在哪些闭圆盘 $|z| \le r$ 上，M 判别法给出 $\sum_{n \ge 0} 2^n z^n$ 的一致收敛？
:::
