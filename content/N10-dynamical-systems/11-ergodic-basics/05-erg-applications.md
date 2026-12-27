---
title: 应用
---

$2$的各次幂依次为$2, 4, 8, 16, 32, 64, 128, 256, 512, 1024$。它们的首位数字并不是均匀分布的：@fig:erg-benford在$n \le 1000$中统计了这些首位数字，数字$1$出现$301$次，数字$9$只出现$45$次。

::: figure fig:erg-benford {fig=n10-erg-benford panels=1 width=1.0}
图以条形表示$2^n$的首位数字$d$的频数（$n = 1, \ldots, 1000$），以点表示数$\log_{10}(1 + 1/d)$。实际计数为$301, 176, 125, 97, 79, 69, 56, 52, 45$，每个计数与$1000 \log_{10}(1 + 1/d)$相差不超过$0.0025 \cdot 1000$。
:::

::: definition def:erg-benford (本福德定律)
一个正数序列满足**本福德定律**，是指对每个$d = 1, \ldots, 9$都有：前$N$项中首位数字为$d$的比例，在$N \to \infty$时趋于$\log_{10}(1 + 1/d)$。
:::

$\log_{10}(1 + 1/d)$的和为$\log_{10} 10 = 1$，它们分别是$0.30103$、$0.17609$、$0.12494$、$0.09691$、$0.07918$、$0.06695$、$0.05799$、$0.05115$和$0.04576$。

::: proposition prop:erg-benford (二的幂的首位数字)
序列$2^n$（$n \ge 1$）满足本福德定律。
:::

::: proof
把$2^n = 10^{m + s}$写成$m$为整数、且$s = n \log_{10} 2 \bmod 1$的形式。$2^n$的首位数字是$10^s$的整数部分，所以它等于$d$当且仅当$\log_{10} d \le s < \log_{10}(d + 1)$。数$\log_{10} 2$是无理数：若$\log_{10} 2 = p/q$（$p, q \ge 1$），就会得到$2^q = 10^p$，但$5$能整除$10^p$，却不能整除$2^q$。所以$n \log_{10} 2$在模$1$下是均匀分布的（@sec:erg-weyl），并且在$n \le N$中，使$s$落入$[\log_{10} d, \log_{10}(d + 1))$的数的比例趋于该区间的长度。
:::

上述证明提示了两种计数方法，本软件包对它们作了比较。一种方法精确保持$2^n$不变；另一种方法以浮点数形式计算$n \log_{10} 2$，再从中读出首位数字。

::: algorithm alg:erg-benford (二的幂的首位数字)
1. 一个上界 $N$
2. 精确：把$2^n$保存为以$10^9$为底的多位表示；对$n = 1, \ldots, N$逐个翻倍并处理进位，再从最高位读出首位数字。
3. 用对数：对$n = 1, \ldots, N$，令$s \leftarrow n \log_{10} 2 \bmod 1$，并统计数字$\lfloor 10^s \rfloor$。
4. 比较两个计数表。
:::

`ergodic`包中的函数`LeadingDigits`是精确方法。

```go file=examples/N10/ergodic/ergodic.go region=benford
var c [10]int
limbs := []uint64{1}
for n := 1; n <= N; n++ {
    carry := uint64(0)
    for i, v := range limbs {
        v = 2*v + carry
        limbs[i], carry = v%1e9, v/1e9
    }
    if carry > 0 {
        limbs = append(limbs, carry)
    }
    top := limbs[len(limbs)-1] // 1 <= top < 10^9
    for top >= 10 {
        top /= 10
    }
    c[top]++
}
return c
```

对于$N = 10^5$，各计数为$30102$、$17611$、$12492$、$9692$、$7919$、$6695$、$5797$、$5116$和$4576$，与上面列表中的$10^5 \log_{10}(1 + 1/d)$对照。测试将各位与 Go 的`math/big`在$N = 2000$时逐一对照，并将两种方法在$N = 10^5$时相互对照。对数法有一个陷阱。对于$n = 1, 2, 3$，$2^n$本身就是一个一位数，因此$s$恰好等于$\log_{10} d$，而舍入可能使$10^s$略低于$d$。对于$4 \le n \le 10^5$，小数部分与$\log_{10} d$的距离从不到$1.66 \times 10^{-6}$，远大于约$10^{-11}$的舍入误差。

同样的论证还能证明更多结论。具有无理旋转数的圆周同胚（@def:rotn-circle-homeomorphism）未必与旋转共轭，第 6 章中 Denjoy 的例子说明了这一点。但它的平均值仍然表现良好。

::: theorem thm:erg-circle-homeo (圆周同胚)
具有无理旋转数$\rho$的圆周同胚$f$是唯一遍历的。
:::

::: proof
设$h$为@thm:rotn-poincare的半共轭，满足$h \circ f = R_\rho \circ h$，并设$J$是$f$的遍历积分。对$\psi \in C(\mathbb{S})$，令$K(\psi) = J(\psi \circ h)$。则$K$为正，$K(1) = 1$，且$K(\psi \circ R_\rho) = J(\psi \circ h \circ f) = K(\psi)$。由@thm:erg-rotation得$K(\psi) = \int_0^1 \psi \, dt$。

还需要把给定的$\varphi \in C(\mathbb{S})$夹在两个函数$\psi \circ h$之间。纤维$h^{-1}(t)$是孤立的点或闭弧，所以只有可数多个纤维是弧。固定$\varepsilon > 0$，取$\delta > 0$，使得当$x$与$y$相距不到$\delta$时，有$|\varphi(x) - \varphi(y)| < \varepsilon$。取$m \ge 2$，再取$c$，使点$s_j = c + j/m$（$0 \le j < m$）的纤维$\{x_j\}$都是单点。由于$h$有非减的提升，弧$[s_j, s_{j+1}]$的原像是从$x_j$到$x_{j+1}$的弧$I_j$。这$m$条弧覆盖圆周，且只在端点相交，所以长度超过$\delta$的弧少于$1/\delta$条。

设$M_j^+$和$M_j^-$分别是$\varphi$在$I_j$上的最大值和最小值。则$M_j^+ - M_j^- < \varepsilon$，只有少于$1/\delta$个$j$例外；在这些指标处，它至多为$2\|\varphi\|$。取分片线性的$\psi^+$，它在$[s_j + \eta, s_{j+1} - \eta]$上等于$M_j^+$，在$s_j$处等于$\max(M_{j-1}^+, M_j^+)$，其中$\eta > 0$取得足够小，使$\int_0^1 \psi^+ \, dt \le \frac1m \sum_j M_j^+ + \frac\varepsilon2$。于是$\psi^+ \ge M_j^+$在$[s_j, s_{j+1}]$上成立，因此$\psi^+ \circ h \ge \varphi$在每个$I_j$上成立，即处处成立。类似地，由$M_j^-$构造$\psi^-$，使$\psi^- \circ h \le \varphi$。由$J$的正性，
$$ \int_0^1 \psi^- \, dt \le J(\varphi) \le \int_0^1 \psi^+ \, dt , \qquad \int_0^1 (\psi^+ - \psi^-) \, dt \le \varepsilon + \frac{2\|\varphi\|}{m \delta} + \varepsilon . $$
当$m$足够大时，右边小于$3\varepsilon$。这个界与$J$无关，所以$J(\varphi)$被唯一确定。
:::

对于旋转本身，每个轨道访问弧段$[a, b)$的频率为$b - a$（由@sec:erg-weyl），误差由偏差控制。取黄金$\alpha$，$x = 0$，$N = 10^5$时，$N D_N^* = 2.6133$，所以该弧段得到它应有的份额$10^5 (b - a)$，最多相差$5.23$个点。

::: check chk:erg-applications
1. 哪个首位数字属于$2^{10}$？$10 \log_{10} 2 \bmod 1$落在哪个区间？
2. 序列$3^n$满足本福德定律吗？$10^n$呢？
3. 在证明@thm:erg-circle-homeo时，为何只有可数多个纤维$h^{-1}(t)$是弧？
:::
