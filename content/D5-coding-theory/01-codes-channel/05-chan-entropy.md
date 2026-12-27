---
title: 熵函数与球的体积
---

在二元对称信道上，噪声$z$约有$pn$个1。约有$2^{h(p) n}$个词含约$pn$个1，本节求出其中的指数。

::: definition def:chan-entropy (熵函数)
**二进制熵函数**是
$$ h(x) = -x \log_2 x - (1 - x) \log_2 (1 - x) \quad (0 \le x \le 1) , $$
其中约定$0 \log_2 0 = 0$。对于整数$q \ge 2$，**q进制熵函数**是
$$ h_q(x) = x \log_q (q - 1) - x \log_q x - (1 - x) \log_q (1 - x) \quad (0 \le x \le 1) . $$
:::

::: lean def:chan-entropy
:::

所以$h_2 = h$，其中$h(0.01) = 0.0808$、$h(0.1) = 0.4690$、$h(1/2) = 1$。Mathlib 使用自然对数：`Real.binEntropy`等于$h \ln 2$，`Real.qaryEntropy q`等于$h_q \ln q$。

::: proposition prop:chan-entropy-increasing ($h_q$的形状)
函数$h_q$在$[0, 1]$上连续，满足$h_q(0) = 0$和$h_q(1 - 1/q) = 1$。它在$[0, 1 - 1/q]$上严格递增，因此把该区间一一映射到$[0, 1]$。
:::

::: proof
端点的连续性来自：当$x \to 0$时$x \log_q x \to 0$。在$x = 1 - 1/q$处，把$\log_q x = \log_q (q - 1) - 1$和$\log_q (1 - x) = -1$代入定义得$h_q(x) = 1$。当$0 < x < 1$时，导数中的项$\pm 1/\ln q$相互抵消，且
$$ h_q'(x) = \log_q \frac{(q - 1)(1 - x)}{x} . $$
当$(q - 1)(1 - x) > x$时为正，即当$x < 1 - 1/q$时。
:::

::: lean prop:chan-entropy-increasing
:::

@fig:chan-entropy画出了$q = 2, 3, 4$时的$h_q$。

::: figure fig:chan-entropy {fig=d5-chan-entropy width=1}
熵函数$h_2 = h$、$h_3$和$h_4$在$[0, 1]$上的图像。它们都上升到峰值1，位于$x = 1 - 1/q$处（以点标出），并在$x = 1$处下降到$\log_q (q - 1)$。
:::

## 球的体积

::: theorem thm:chan-ball-entropy (球与熵) {lean="none: Mathlib has no estimate of the sums of binomial coefficients by the entropy function; the proof is long"}
设$q \ge 2$和$n \ge 1$，设$r$为一个整数，满足$0 \le r \le (1 - 1/q) n$。令$x = r/n$。则
$$ \frac{1}{n + 1} \, q^{h_q(x) n} \le V_q(n, r) \le q^{h_q(x) n} . $$ {#eq:chan-ball-entropy}
:::

::: proof
当$x = 0$时两个界都成立，因为$V_q(n, 0) = 1$。设$x > 0$。取$\log_q$可得
$$ \Bigl( \frac{x}{q - 1} \Bigr)^{r} (1 - x)^{n - r} = q^{-h_q(x) n} , $$ {#eq:chan-entropy-term}
由于$r = xn$和$n - r = (1 - x) n$。

对于上界，展开$1 = (x + (1 - x))^n$，并保留含$i \le r$的项：
$$ 1 \ge \sum_{i=0}^{r} \binom{n}{i} x^i (1 - x)^{n - i} = \sum_{i=0}^{r} \binom{n}{i} (q - 1)^i \, (1 - x)^n \Bigl( \frac{x}{(q - 1)(1 - x)} \Bigr)^{i} . $$
括号内的数至多为1，因为$x \le 1 - 1/q$，所以它的$i$次幂至少等于它的$r$次幂。由@eq:chan-entropy-term，每一项至少为$\binom{n}{i} (q - 1)^i q^{-h_q(x) n}$，且$1 \ge V_q(n, r) \, q^{-h_q(x) n}$。

对于下界，这$n + 1$个数$T_i = \binom{n}{i} x^i (1 - x)^{n - i}$相加等于1，所以最大的至少为$1/(n + 1)$。最大的数是$T_r$，因为
$$ \frac{T_{i+1}}{T_i} = \frac{(n - i) \, x}{(i + 1)(1 - x)} \ge 1 \iff i \le xn - 1 + x = r - 1 + x $$
且$0 < x < 1$，所以各项先上升到$T_r$，再下降。由@eq:chan-entropy-term，
$$ V_q(n, r) \ge \binom{n}{r} (q - 1)^r = T_r \, q^{h_q(x) n} \ge \frac{1}{n + 1} \, q^{h_q(x) n} . $$
:::

对于$n = 100$和$r = 10$，体积是$V_2(100, 10) = 1.94 \cdot 10^{13}$，而@eq:chan-ball-entropy给出$1.3 \cdot 10^{12} \le V_2(100, 10) \le 1.3 \cdot 10^{14}$。边界之间的因子$n + 1$在体积附近很小。因此$\frac{1}{n} \log_2 V_2(n, xn)$位于$h(x) - \frac{1}{n} \log_2 (n + 1)$与$h(x)$之间。对于$x = 0.1$，它在$n = 100$处为$0.4414$，在$n = 1000$处为$0.4646$，与$h(0.1) = 0.4690$（@fig:chan-ball-volume，@exr:chan-ball-entropy-limit）相反。

::: figure fig:chan-ball-volume {fig=d5-chan-ball-volume width=1}
指数$\frac{1}{n} \log_2 V_2(n, \lfloor xn \rfloor)$针对$n = 20, 100, 1000$，以及$h(x)$（深色曲线）在$[0, 1/2]$上。这些曲线位于$h$下方，并随$n$增大而趋近于它。
:::

对于信道而言，噪声存在于大约 $2^{h(p) n}$ 个词的集合中。一种接收端可以解码的编码方式会将这些集合围绕不同的码字分开，因此其速率最多约为 $1 - h(p)$。

::: check chk:chan-entropy
1. 计算 $h(1/4)$ 和 $h_3(1/3)$，保留三位数字。
2. 检查 @eq:chan-ball-entropy 是否符合 $q = 2$、$n = 4$ 和 $r = 2$。
3. 为何上界证明需要$x \le 1 - 1/q$？
:::
