---
title: 杉山欧几里得算法
---

欧几里得算法对$a$和$b$运算，产生小多项式$r_i$和$t_i$，满足$r_i \equiv t_i b \pmod a$（@prop:ffc-euclid-degrees）。对于$a = x^{2t}$和$b = S$，当次数足够小时，这便是关键方程的一个解。

::: proposition prop:bwd-sugiyama-unique (关键方程的所有解) {lean="none: rests on thm:bwd-key-equation"}
设 $w \le t$。方程 @eq:bwd-key的解是数对
$$ (A, B) = (h\Lambda, h\Omega) , \qquad h \in \mathbb{F}_q[x] , \quad h \ne 0 , \quad \deg h \le t - w . $$
所以$\deg A$最小的解是$(\Lambda, \Omega)$的常数倍。
:::

::: proof
这些数对是解，因为$\deg(h\Lambda) \le t$和$\deg(h\Omega) < t$。反过来，设$(A, B)$是一个解。则$A\Omega \equiv A \Lambda S \equiv \Lambda B \pmod{x^{2t}}$。$A\Omega$和$\Lambda B$的次数都小于$t + w \le 2t$，所以$A\Omega = \Lambda B$。由@thm:bwd-key-equation知$\Lambda$和$\Omega$互素，因此$\Lambda$整除$A$。记$A = h\Lambda$。则$B = h\Omega$，且$\deg h = \deg A - w \le t - w$。
:::

::: theorem thm:bwd-sugiyama (杉山、笠原、平泽、滑川) {lean="none: rests on prop:ffc-euclid-degrees"}
设$w \le t$且$S \ne 0$。对$r_0 = x^{2t}$和$r_1 = S$运行欧几里得算法@eq:ffc-euclid，在第一个满足$\deg r_i < t$的指标$i$处停止。则$t_i = h\Lambda$和$r_i = h\Omega$，其中$h \ne 0$为常数。
:::

::: proof
次数从$2t$开始下降，最后余式为0，所以指标$i$存在，且$i \ge 1$。由$i$的选取有$\deg r_{i-1} \ge t$。由于$\deg S < 2t$，由@prop:ffc-euclid-degrees得$\deg t_i = 2t - \deg r_{i-1} \le t$和$t_i \ne 0$。由$r_i = s_i x^{2t} + t_i S$得$t_i S \equiv r_i \pmod{x^{2t}}$。所以$(t_i, r_i)$是关键方程的解，再由@prop:bwd-sugiyama-unique知$t_i = h\Lambda$和$r_i = h\Omega$，其中$h \ne 0$。

还需证明$h$为常数。我们有$s_i x^{2t} = r_i - t_i S = h(\Omega - \Lambda S)$。多项式$\Omega - \Lambda S$能被$x^{2t}$整除，因此$h$整除$s_i$。它也整除$t_i$。由@eq:ffc-euclid可知，多项式$s_i t_{i-1} - s_{i-1} t_i$在每一步中仅改变符号。对于$i = 1$，其值为$-1$。所以$s_i$与$t_i$没有正度的公因式，因而$h$为常数。
:::

若$S = 0$和$w \le t$，则由@thm:bwd-pgz得$w = 0$，程序返回$(1, 0)$。@fig:bwd-euclid展示了运行过程。

::: figure fig:bwd-euclid {fig=d5-bwd-euclid width=0.95}
欧几里得算法用于一个长度为$\operatorname{RS}_{32}[31, 15]$的词，在$t = 8$和6个错误的情况下。深色条表示余式的次数$r_i$，浅色条表示$t_i$的次数。该算法在第一个低于8的余式处停止。共有$\deg t_i = 6$个错误。
:::

::: algorithm alg:bwd-sugiyama (用欧几里得算法求定位多项式与求值多项式)
1. 输入：$S \ne 0$，且$\deg S < 2t$
2. $(r, u) \leftarrow (x^{2t}, 0)$ 和 $(r', u') \leftarrow (S, 1)$
3. 当$\deg r' \ge t$时：用$r = Q r' + \rho$做除法，把$(r, u), (r', u')$替换为$(r', u'), (\rho, u - Q u')$
4. 输出$\Lambda = u'$和$\Omega = r'$，允许相差一个公共常数因子
:::

在该程序中，多项式是其系数列表，而`t0`、`t1`代表$u$、$u'$。

```go file=examples/D5/rsdecode/rsdecode.go region=sugiyama
r0, r1 := append(make([]int, 2*t), 1), trim(s) // x^(2t) and S(x)
t0, t1 := []int(nil), []int{1}
for len(r1) > t { // the degree of r1 is at least t
    quo, rem := c.divMod(r0, r1)
    r0, r1 = r1, rem
    t0, t1 = t1, c.subMul(t0, quo, t1)
}
```

::: example ex:bwd-sugiyama (运行示例)
对于$S = 1 + x + 2x^2 + 2x^3$（在$\mathbb{F}_7$上）且$t = 2$，各行如下

| $i$ | $r_i$ | $t_i$ |
| --- | --- | --- |
| 0 | $x^4$ | $0$ |
| 1 | $2x^3 + 2x^2 + x + 1$ | $1$ |
| 2 | $4x^2 + 4$ | $3x + 4$ |
| 3 | $6x + 6$ | $2x^2 + 6$ |

算法在$i = 3$处停止。我们有$t_3 = 6(1 + 5x^2) = 6\Lambda$和$r_3 = 6(1 + x) = 6\Omega$。
:::

带商$Q$的一步花费$O(t (1 + \deg Q))$次运算。由@prop:ffc-euclid-degrees的证明，各商的次数之和为$\deg t_i \le t$。所以算法共需$O(t^2)$次运算。

::: check chk:bwd-sugiyama
1. 设$w \le t$。在一次$t = 5$的运行中，$r_0, r_1, \dots$的次数为$10, 9, 8, 7, 2$。有多少个错误？
2. 停止在第一个次数小于$t$的余式处。多走一步会出什么问题？
:::
