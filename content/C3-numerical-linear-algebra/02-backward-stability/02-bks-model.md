---
title: 算术模型
---

本卷的所有误差界都基于一个关于硬件的假设。这就是 C1 的标准模型（@def:flp-standard-model）：对于浮点系统$F$中的两个数$x$和$y$，以及$+$、$-$、$\times$和$/$中的一种运算$\operatorname{op}$，
$$ \operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)(1 + \delta) = \frac{x \operatorname{op} y}{1 + \eta} , \qquad \lvert \delta \rvert , \lvert \eta \rvert \le u , $$ {#eq:bks-model}
只要结果既不上溢，也不低于正常范围。单位舍入误差$u$是 A2 的机器精度的一半（@def:nla-machine-epsilon，@def:flp-unit-roundoff）。第二种形式往往更方便，正如@sec:bks-precision所示。

## 四种格式

一种二进制格式，其有效数为$p$位，正规数的指数为$e_{\min}, \dots, e_{\max}$，具有$u = 2^{-p}$。它能表示的最大数是$(2 - 2^{1 - p}) 2^{e_{\max}}$，最小正正规数是$2^{e_{\min}}$。再往下是次正规数，间隔固定为$2^{e_{\min} - p + 1}$。@fig:bks-floats画出了一个玩具格式的全部数，其中$p = 3$。

::: figure fig:bks-floats {fig=c3-bks-floats width=0.95}
二进制格式的非负数，其中$p = 3$、$e_{\min} = -1$和$e_{\max} = 2$。从一个2的幂到下一个2的幂之间有四个数，所以每过一个2的幂，间隔就翻倍，而相对间隔始终在$2^{-3}$和$2^{-2}$之间。最大的数是7，最小的正规数是$0.5$，次正规数$0.125$、$0.25$和$0.375$填补了到0之间的空隙。
:::

IEEE 标准@ieee2019定义了 binary64、binary32 和 binary16 三种格式，分别称为双精度、单精度和**半精度**。bfloat16 格式来自机器学习。它保留了单精度的 8 位指数，但有效数只有 8 位。下表列出这四种格式，@fig:bks-formats比较了它们的范围。包`fpa`中的测试`TestFormats`根据$p$、$e_{\min}$和$e_{\max}$算出表中每个数。

| 格式       | $p$       | $e_{\min}$       | $e_{\max}$       | $u$       | 最大数         | 最小正规数 |
| --- | --- | --- | --- | --- | --- | --- |
| 双重 | 53 | $-1022$ | 1023 | $2^{-53} \approx 1.11 \cdot 10^{-16}$ | $1.80 \cdot 10^{308}$ | $2.23 \cdot 10^{-308}$ |
| 单个 | 24 | $-126$ | 127 | $2^{-24} \approx 5.96 \cdot 10^{-8}$ | $3.40 \cdot 10^{38}$ | $1.18 \cdot 10^{-38}$ |
| 半 | 11 | $-14$ | 15 | $2^{-11} \approx 4.88 \cdot 10^{-4}$ | $65504$ | $6.10 \cdot 10^{-5}$ |
| bfloat16 格式 | 8 | $-126$ | 127 | $2^{-8} \approx 3.91 \cdot 10^{-3}$ | $3.39 \cdot 10^{38}$ | $1.18 \cdot 10^{-38}$ |

::: figure fig:bks-formats {fig=c3-bks-formats width=0.95}
四种格式正规数的范围，以十的幂为刻度，并标出各自单位舍入误差。双精度范围从$10^{-308}$到$10^{308}$，远远超出图示范围。单精度和 bfloat16 的范围相同，但它们的$u$相差$2^{16}$倍。半精度的范围不到十个十的幂。
:::

半精度约保留3位十进制数字，bfloat16 约保留2位。数$0.1$在半精度中存为$0.0999755859375$，在 bfloat16 中存为$0.10009765625$，而在单精度和双精度中分别为$0.100000001490116$和$0.1000000000000000055511$。这些半精度格式占用的内存只有单精度的一半，许多机器学习硬件的乘法运算速度也要快得多。@sec:bks-precision会再讨论它们。

书中使用的计算机，其 Go 编译器都不支持半精度。因此，包`fpa`在软件中把一个双精度数舍入到任意的二进制格式。处于格式正规范围内的数$x$介于两个相邻数之间，间隔为$q = 2^{e - p + 1}$，其中$2^e \le \lvert x \rvert < 2^{e + 1}$。在次正规范围内，间隔为$q = 2^{e_{\min} - p + 1}$。舍入到最近值，就是选出最接近$x$的$q$的倍数；如果正好居中，就选最后一位为0的那个。

::: algorithm alg:bks-half (四舍五入到二进制格式)
1. 如果$x = 0$或$x$为无穷大，则返回$x$
2. $q \leftarrow$格式的间隙在$x$
3. $r \leftarrow q \cdot (x/q \text{ rounded to the nearest integer, ties to even})$
4. 如果$\lvert r \rvert >$是该格式的最大数值，则返回$\pm \infty$
5. 返回 $r$
:::

```go file=examples/C3/fpa/fpa.go region=round
if x == 0 || math.IsInf(x, 0) || math.IsNaN(x) {
    return x
}
q := f.spacing(x)
r := math.RoundToEven(x/q) * q // x/q and the product are exact: q is a power of 2
if math.Abs(r) > f.Max() {
    return math.Copysign(math.Inf(1), x)
}
return r
```

由于$q$是2的幂，第3行的除法和乘法在双精度下都是精确的，因此程序仅进行一次舍入。该测试检查了半精度的边界情况：$65519$舍入为$65504$，而$65520$，即位于$65504$与缺失的下一个值$65536$之间的中点，舍入为$\infty$。

## 融合乘加

自约2010年以来，大多数处理器都有**融合乘加**指令：它只需一次舍入就能算出$xy + z$。
$$ \operatorname{fl}(xy + z) = (xy + z)(1 + \delta) , \qquad \lvert \delta \rvert \le u . $$ {#eq:bks-fma}
它比分别计算乘积和和更快，误差也更小。本章的界限对$xy + z$计算了两次舍入，因此无论是否使用FMA，这些界限都成立。不过，模型中有一个事实不再成立：使用FMA时，同一表达式在两台机器上可能得出不同结果。Go语言规范允许编译器融合$x * y + z$。像`float64(x * y)`这样的显式转换会强制对乘积进行舍入。`fpa`包中的程序在测量舍入误差时使用这类转换，因此它们的测试在每台机器上都给出相同的数值。

## 舍入因子的乘积

舍入误差分析会收集因子 $1 + \delta_i$ 及其倒数。A2 对它们的乘积给出了上界
$$ \gamma_n = \frac{nu}{1 - nu} \qquad (nu < 1) $$ {#eq:bks-gamma}
（@lem:nla-gamma）。我们用 $\theta_n$ 表示任意满足 $\lvert \theta_n \rvert \le \gamma_n$ 的数，它是 $n$ 个这样的因子的乘积减去 1。与 $O(\cdot)$ 一样，这种记法并不给出确切数值：两个都记作 $\theta_n$ 的数不一定相等。以下规则使计算更简洁。

::: lemma lem:bks-gamma-rules ($\gamma_n$的规则)
设$\lvert \delta_i \rvert \le u$且$\rho_i = \pm 1$对所有$i = 1, \dots, n$成立，并设$nu < 1$。则
1. $\prod_{i = 1}^{n} (1 + \delta_i)^{\rho_i} = 1 + \theta_n$与$\lvert \theta_n \rvert \le \gamma_n$；
2. $(1 + \theta_k)(1 + \theta_j) = 1 + \theta_{k + j}$以及$(1 + \theta_k)/(1 + \theta_j) = 1 + \theta_{k + j}$；
3. $\gamma_k + \gamma_j + \gamma_k \gamma_j \le \gamma_{k + j}$;
4. 对每个整数 $j \ge 1$，$j \gamma_k \le \gamma_{jk}$都成立，并且$\gamma_k + u \le \gamma_{k + 1}$；

在2到4中，所有出现的下标均满足$(\text{index}) \cdot u < 1$。
:::

::: proof
1. 每个因数都介于 $1 - u$ 与 $1/(1 - u)$ 之间。当 $\rho_i = 1$ 时，该因数等于 $1 - u \le 1 + \delta_i \le 1 + u \le 1/(1 - u)$；当 $\rho_i = -1$ 时，该因数等于 $1 - u \le 1/(1 + u) \le 1/(1 + \delta_i) \le 1/(1 - u)$。因此，乘积介于 $(1 - u)^n$ 与 $(1 - u)^{-n}$ 之间。由伯努利不等式，$(1 - u)^n \ge 1 - nu$。所以，乘积减 1 介于 $-nu \ge -\gamma_n$ 与 $1/(1 - nu) - 1 = \gamma_n$ 之间。
2. 两个乘积的积与商，都是 $k + j$ 个形如 $(1 + \delta)^{\pm 1}$ 的因子的乘积，因此第 1 部分适用于它们。
3. 由于$1 + \gamma_k = 1/(1 - ku)$，左边是$(1 + \gamma_k)(1 + \gamma_j) - 1 = 1/((1 - ku)(1 - ju)) - 1$。现在$(1 - ku)(1 - ju) = 1 - (k + j)u + kju^2 \ge 1 - (k + j) u$，所以左边至多为$1/(1 - (k + j)u) - 1 = \gamma_{k + j}$。
4. 首先，$j \gamma_k = jku/(1 - ku) \le jku/(1 - jku) = \gamma_{jk}$。其次，$\gamma_k + u = (ku + u - ku^2)/(1 - ku) \le (k + 1)u/(1 - ku) \le (k + 1)u/(1 - (k + 1)u) = \gamma_{k + 1}$。
:::

测试`TestGammaRules`检验了规则 3 和 4，覆盖@sec:bks-model的四种格式，以及$k$和$j$不超过 20 的情况。@exr:bks-lean-gamma-two在 Lean 中检验了第 1 部分$n = 2$时的情形，包括指数 $+1$ 的两个值。实际中$nu$非常小：在双精度下，对$n \le 10^{13}$有 $\gamma_n \le 1.01 \, nu$。于是$\gamma_n$在所有有效数字上都等于$nu$，本卷的界限可以表述为“$n$次相对大小为$u$的舍入”。

::: check chk:bks-model
1. 计算$u$，即二进制格式在$p = 4$、$e_{\min} = -2$和$e_{\max} = 3$下的最大数和最小正正规数。
2. 将$2049$、$2050$和$2051$舍入到半精度。哪些数恰好在两个可表示数的正中？
3. 证明$(1 + \theta_2)(1 + \theta_3)/(1 + \theta_1) = 1 + \theta_6$，并对$u = 2^{-11}$给出$\lvert \theta_6 \rvert$的界限。
:::
