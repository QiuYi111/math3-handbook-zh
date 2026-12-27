---
title: 佩尔数列
---

从多项式通向指数运算的路，要经过一族方程$x^2 - (a^2 - 1) y^2 = 1$。它的解像幂一样增长，余数遵循的规律足够精确，可以写成方程。

## 数列

固定$a \ge 2$，令$d = a^2 - 1$。由$(a - 1)^2 < d < a^2$知$d$不是平方数，所以$\sqrt{d}$是无理数，因此整数$r, s$使$r + s \sqrt{d}$表示成该形式时，$r$和$s$被唯一确定。

::: definition def:mrdp-pell-sequence (佩尔序列)
对$a \ge 2$和$n \ge 0$，自然数$x_n(a)$和$y_n(a)$定义如下
$$ x_n(a) + y_n(a) \sqrt{d} = (a + \sqrt{d})^n , \qquad d = a^2 - 1 . $$
:::

::: lean def:mrdp-pell-sequence
:::

这些就是$a$的**佩尔数列**。固定$a$时，记作$x_n$和$y_n$。于是$x_0 = 1$、$y_0 = 0$、$x_1 = a$、$y_1 = 1$。当$a = 2$时，对应的数对是$(1, 0)$、$(2, 1)$、$(7, 4)$、$(26, 15)$、$(97, 56)$。

映射$r + s \sqrt{d} \mapsto r - s \sqrt{d}$保持加法与乘法，所以$x_n - y_n \sqrt{d} = (a - \sqrt{d})^n$。两式相乘得$x_n^2 - d y_n^2 = (a^2 - d)^n = 1$。由$(a + \sqrt{d})^{-1} = a - \sqrt{d}$，比较$(a + \sqrt{d})^{m \pm n}$与幂的乘积，便得到加法公式
$$ x_{m \pm n} = x_m x_n \pm d \, y_m y_n , \qquad y_{m \pm n} = x_n y_m \pm x_m y_n , $$
其中$n \le m$适用于负号。把$m + 1$与$m - 1$的公式相加，得到递推式
$$ x_{m + 1} = 2a \, x_m - x_{m - 1} , \qquad y_{m + 1} = 2a \, y_m - y_{m - 1} . $$
由加法公式$y_{m + 1} = x_m + a y_m > y_m$知$y_n$递增，且$y_n \ge n$，同样$x_n$也递增。由递推式得$(2a - 1) y_m \le y_{m + 1} \le 2a \, y_m$，所以$(2a - 1)^n \le y_{n + 1} \le (2a)^n$（@fig:mrdp-growth）。$x_n$和$y_n$的公因数整除$x_n^2 - d y_n^2 = 1$，所以$\gcd(x_n, y_n) = 1$。

::: figure fig:mrdp-growth {fig=f5-mrdp-growth width=0.9}
$y_n(a)$在$a = 2, 4, 10$、$1 \le n \le 12$下的图像（对数刻度）。每条数列都位于直线$(2a - 1)^{n - 1}$和$(2a)^{n - 1}$之间，因此斜率反映了$a$。
:::

::: theorem thm:mrdp-pell-solutions (所有解)
设 $a \ge 2$。方程 $x^2 - (a^2 - 1) y^2 = 1$ 的解 $(x, y) \in \mathbb{N}^2$ 恰好是满足 $n \ge 0$ 的数对 $(x_n(a), y_n(a))$。
:::

::: proof
这些数对都是解。反过来，我们对$y$作强归纳，归纳假设是：第二项小于$y$的每个解都是某个$(x_m, y_m)$。设$(x, y)$是一个解。若$y = 0$，则$x = 1 = x_0$。若$y \ge 1$，令
$$ x' + y' \sqrt{d} = (x + y \sqrt{d})(a - \sqrt{d}) , \quad \text{that is,} \quad x' = a x - d y , \; y' = a y - x . $$
然后依照上面的规则得到$x'^2 - d y'^2 = 1$。我们有$y' < y$，因为$(a - 1)^2 y^2 < 1 + d y^2 = x^2$由$(a - 1)^2 < d$得出。我们有$y' \ge 0$，因为$x^2 = 1 + d y^2 \le a^2 y^2$由$y \ge 1$得出。并且有$x' > 0$，因为$d^2 y^2 < a^2 (1 + d y^2) = a^2 x^2$由$d < a^2$得出。由不变量可知$(x', y') = (x_m, y_m)$对某个$m$成立，而$x + y \sqrt{d} = (x_m + y_m \sqrt{d})(a + \sqrt{d})$给出$(x, y) = (x_{m + 1}, y_{m + 1})$。
:::

::: lean thm:mrdp-pell-solutions
:::

@fig:mrdp-pell展示了$a = 2$的步骤。

::: figure fig:mrdp-pell {fig=f5-mrdp-pell width=0.9}
双曲线 $x^2 - 3 y^2 = 1$ 及其在 $\mathbb{N}^2$ 中的解 $(1, 0)$、$(2, 1)$、$(7, 4)$、$(26, 15)$。每个箭头把 $x + y \sqrt{3}$ 乘上单位 $2 + \sqrt{3}$，从而把 $(x, y)$ 变为 $(2x + 3y, x + 2y)$。
:::

## 同余

::: proposition prop:mrdp-congruences (佩尔数列的同余关系)
设 $a \ge 2$ 和 $n, t \ge 0$。

1. $y_n \equiv n \pmod{a - 1}$ 和 $y_n \equiv n \pmod 2$。
2. 如果$b \ge 2$和$a \equiv b \pmod c$，那么$x_n(a) \equiv x_n(b)$和$y_n(a) \equiv y_n(b) \pmod c$。
3. 如果 $1 \le m \le a$，那么 $x_n - y_n (a - m) \equiv m^n \pmod{2am - m^2 - 1}$。
4. 如果$n \ge 1$，则$y_n \mid y_t$当且仅当$n \mid t$，且$y_n^2 \mid y_t$蕴含$y_n \mid t$。
5. 如果$n \ge 1$，则对每一个$j \ge 0$都有$x_{2n + j} \equiv -x_j$和$x_{4n + j} \equiv x_j \pmod{x_n}$，且对$0 \le j \le 2n$有$x_{2n - j} \equiv -x_j$和$x_{4n - j} \equiv x_j \pmod{x_n}$。
:::

::: proof
对于第1～3部分，两边在$n = 0$和$n = 1$处取相同的值，并且都满足模意义下的$u_{n + 1} \equiv 2a \, u_n - u_{n - 1}$，所以对$n$归纳可知两边一致。对于第1部分，$n + 1 = 2n - (n - 1)$和$2a \equiv 2 \pmod{a - 1}$；而模$2$时，两边都满足$u_{n + 1} \equiv u_{n - 1}$。对于第2部分，$a$和$b$的递推式模$c$一致。对于第3部分，在$0$和$1$处的值都是$1$和$a - (a - m) = m$，且$m^{n + 1} = 2a \, m^n - m^{n - 1} + m^{n - 1} (m^2 - 2am + 1)$。

对于第4部分，若$t = n l$，则由$y_{n(l + 1)} = x_n y_{nl} + x_{nl} y_n$对$l$归纳，得$y_n \mid y_{nl}$。反之，设$y_n \mid y_t$，并写成$t = q n + r$，其中$0 \le r < n$。于是$y_t = x_r y_{qn} + x_{qn} y_r$，所以$y_n \mid x_{qn} y_r$。若一个素数同时整除$y_n$和$x_{qn}$，它就会整除$y_{qn}$和$x_{qn}$，所以$y_n \mid y_r$。由于$y_r < y_n$，$y_r = 0$，于是$r = 0$。对于第二个结论，设$t = nl$，并用二项式定理展开$(x_n + y_n \sqrt{d})^l$。含有$y_n^3$或更高次幂的项模$y_n^3$后都消失，所以$y_{nl} \equiv l \, x_n^{l - 1} y_n \pmod{y_n^3}$。于是$y_n^2 \mid y_{nl}$推出$y_n \mid l \, x_n^{l - 1}$，所以$y_n \mid l$，进而$y_n \mid t$。

第五部分，加法公式给出$x_{2n} = 2 x_n^2 - 1 \equiv -1$和$y_{2n} = 2 x_n y_n \equiv 0 \pmod{x_n}$。所以$x_{2n + j} = x_{2n} x_j + d \, y_{2n} y_j \equiv -x_j$对每一个$j \ge 0$成立，且$x_{2n - j} = x_{2n} x_j - d \, y_{2n} y_j \equiv -x_j$对$j \le 2n$成立。再使用一次加号，得$x_{4n \pm j} = x_{2n + (2n \pm j)} \equiv -x_{2n \pm j} \equiv x_j$。
:::

::: lean prop:mrdp-congruences
:::

由第5部分可知，$x_t \bmod x_n$关于$t$是周期函数，周期为$4n$。由第2部分可知，模$c$的余数只取决于$a \bmod c$（@fig:mrdp-congruence）。

::: figure fig:mrdp-congruence {fig=f5-mrdp-congruence width=1.0}
$x_n(3)$ 和 $x_n(8)$ 模 $5$，其中 $n \le 23$。由于 $3 \equiv 8 \pmod 5$，根据@prop:mrdp-congruences的第2部分，两行一致。两行都重复长度为 $6$ 的块 $1, 3, 2, 4, 2, 3$。
:::

最后这个事实是马蒂亚谢维奇论证的核心。它能从一个余数中恢复出下标，正如@fig:mrdp-step-down中 $a = 2$ 的情形所示。

::: proposition prop:mrdp-step-down (降阶引理)
设 $n \ge 1$、$0 < i \le n$ 和 $0 \le j < 4n$。若 $x_i \equiv x_j \pmod{x_n}$，则 $j = i$ 或 $j = 4n - i$。
:::

::: proof
首先，除非$a = 2$且$n = 1$，否则有$2 x_{n - 1} < x_n$。当$n \ge 2$时，递推式给出$x_n \ge (2a - 1) x_{n - 1} \ge 3 x_{n - 1}$；当$n = 1$时，$x_0 = 1$且$x_1 = a$。于是$x_0 < \cdots < x_{n - 1}$的余数落在$(0, x_n / 2)$中，$x_n$的余数是$0$；由@prop:mrdp-congruences的第5部分，$x_{n + 1}, \dots, x_{2n}$的余数为$x_n - x_{n - 1}, \dots, x_n - x_0$，落在$(x_n / 2, x_n)$中。所以$x_0, \dots, x_{2n}$模$x_n$两两不同余。当$a = 2$和$n = 1$时，$x_0, x_1, x_2$的余数为$1, 0, 1$，只有下标$0$和$2$处的余数相同。

若$j \le 2n$，则得$j = i$，因为$0 < i \le n$排除了$i$参与这种重合。若$2n < j < 4n$，则由第5部分得$x_j \equiv x_{4n - j}$，其中$0 < 4n - j < 2n$，所以$4n - j = i$。
:::

::: lean prop:mrdp-step-down
:::

::: figure fig:mrdp-step-down {fig=f5-mrdp-step-down width=1.0}
$a = 2$和$n = 3$的降阶引理图，其中$x_3 = 26$。上：$j = 0, \dots, 11$。下：$x_j \bmod 26$。这一行对称，$x_j \equiv x_{12 - j}$对$0 < j < 12$成立；没有其他余数重复，所以只有当$j = 2$或$j = 10$时才有$x_2 \equiv x_j$。
:::

## 核对事实

::: algorithm alg:mrdp-pell (佩尔序列及其同余关系)
输入：$a \ge 2$ 和一个上界 $N$。

1. 设$x_0 = 1$、$x_1 = a$、$y_0 = 0$、$y_1 = 1$，并用递推式对大整数计算$x_k, y_k$，共算到$k \le N$。
2. 对不超过$N$的所有下标检查$x_k^2 - d y_k^2 = 1$、加法公式、$y_k$ 的界，以及@prop:mrdp-congruences的第1、3、4部分。对每个满足$4m \le N$的$m$，检查第5部分和@prop:mrdp-step-down模$x_m$。
:::

`CheckPell`对每个满足$N = 50$的$a \le 20$运行检查，没有发现失败；`TestShift`检查第2部分。

::: check chk:mrdp-pell
1. 计算 $x_3(3)$ 和 $y_3(3)$，并验证它们满足 $x^2 - 8 y^2 = 1$。
2. $y_{10}(5) \bmod 4$是什么？
3. 为何降阶引理假设$i > 0$？
:::
