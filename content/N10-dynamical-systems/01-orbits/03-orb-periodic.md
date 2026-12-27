---
title: 不动点与周期点
---

最简单的轨道是那些最终回到起点的轨道。不动点保持原地，周期点经过有限步后会返回原处。本节通过观察倍增映射和帐篷映射的图像，手工并借助程序来计算它们的周期点数量。

## 周期点

::: definition def:orb-periodic-point (周期点)
设 $f \colon X \to X$ 和 $n \ge 1$。点 $x$ 是周期为 $n$ 的**周期点**，如果 $f^n(x) = x$。使得 $n$ 成立的最小值称为 $x$ 的**基本周期**。不动点是周期为 $1$ 的周期点。点 $x$ 是**最终周期点**，如果 $f^m(x)$ 对某个 $m \ge 0$ 是周期点。
:::

我们用$\operatorname{Fix}(f)$表示不动点集，用$\operatorname{Per}_n(f) = \operatorname{Fix}(f^n)$表示周期为$n$的周期点集。周期为$n$的点也具有周期$2n, 3n, \ldots$，所以单说“周期”不能确定一个数，而“最小周期”可以。最小周期为$n$的周期点，其轨道是由$n$个点组成的集合，我们称之为$n$-周期轨，也称映射的周期轨道。周期中的每个点都具有相同的最小周期。

::: lemma lem:orb-prime-period
设$x$的最小周期为$k$。则$f^n(x) = x$当且仅当$k$整除$n$，且点$x, f(x), \ldots, f^{k - 1}(x)$互不相同。
:::

::: proof
若$n = qk$，则$f^n(x) = (f^k)^q(x) = x$由@eq:orb-iterates得。反之，设$f^n(x) = x$，并将$n = qk + r$写成$0 \le r < k$。则$x = f^n(x) = f^r(f^{qk}(x)) = f^r(x)$，所以$r = 0$由$k$的选择得出。若$f^i(x) = f^j(x)$且$0 \le i < j < k$，则应用$f^{k - j}$得$f^{k - (j - i)}(x) = x$且$0 < k - (j - i) < k$，这不可能。
:::

素周期为$n$的点的数量由$|\operatorname{Per}_d(f)|$中$d$的$n$的因数决定。若$P_n$表示素周期为$n$的点的数量，则该引理给出
$$ |\operatorname{Per}_n(f)| = \sum_{d \mid n} P_d , $$ {#eq:orb-divisor-sum}
我们可以逐个求解$P_n$一$n$：$P_n$等于$|\operatorname{Per}_n(f)|$减去$P_d$中的$d \mid n$，$d < n$。数论中的莫比乌斯反演公式将解表示为一个和式，$P_n = \sum_{d \mid n} \mu(n/d) |\operatorname{Per}_d(f)|$。

## 倍增映射

$D^n$的图像可以一目了然地看出其周期点。由@eq:orb-iterates，$D^n(x) = 2^n x \bmod 1$。在每个区间$[j/2^n, (j + 1)/2^n)$上（$0 \le j < 2^n$），图像是斜率为$2^n$的线段，从$0$升到$1$。每条线段至多与对角线$y = x$相交一次，除最后一条外都恰好相交一次（@fig:orb-doubling）。

::: proposition prop:orb-doubling-periodic (倍增映射的周期点)
倍增映射$D$在$[0, 1)$上恰好有$2^n - 1$个周期为$n$的周期点。
$$ \frac{k}{2^n - 1} , \qquad k = 0, 1, \ldots, 2^n - 2 . $$
$D$的周期点是$[0, 1)$中分母为奇数的有理数，且这些点在$[0, 1)$中稠密。最终周期点是有理数。
:::

::: proof
$D^n(x) = x$表示对整数$k$有$2^n x - x = k$，因此$x = k/(2^n - 1)$，而$0 \le x < 1$给出$0 \le k \le 2^n - 2$。每个这样的$k$对应一个周期点，不同的$k$对应不同的点。

每个$k/(2^n - 1)$的分母都是奇数。反之，设$x = p/q$，其中$q$为奇数。则$2$在模$q$下可逆，由欧拉定理，对$n = \varphi(q)$有$2^n \equiv 1 \pmod q$。因此$q$整除$2^n - 1$，且$x$形如$k/(2^n - 1)$。固定$n$时，点$k/(2^n - 1)$的间距为$1/(2^n - 1)$，所以周期点稠密。

有理点的轨道始终留在以该分母为分母的有限个分数中，因此是最终周期的。最终周期点$x$对某个$m$和$j$满足$D^m(x) = 2^m x - j$为有理数，所以$x$是有理数。
:::

由@eq:orb-divisor-sum可知，倍增映射的素周期为$n$的点分别有$P_1 = 1$、$P_2 = 3 - 1 = 2$、$P_3 = 7 - 1 = 6$、$P_4 = 15 - 1 - 2 = 12$、$P_5 = 30$和$P_6 = 63 - 1 - 2 - 6 = 54$个。除以$n$后，得到循环的个数：$1, 1, 2, 3, 6, 9$。两个$3$-循环是$\{ \frac17, \frac27, \frac47 \}$和$\{ \frac37, \frac67, \frac57 \}$。在二进制中，周期为$n$的周期点是数字由一个长度为$n$的块重复而成的数，例如$\frac17 = 0.\overline{001}$，而@eq:orb-doubling-binary就是让这个块移动一位。第八章在此基础上展开这一图景。

::: figure fig:orb-doubling {fig=n10-orb-doubling panels=3 width=1.0}
加倍映射$D$、$D^2$以及在$[0, 1)$上的$D^3$的图像，与对角线（虚线）相比。$D^n$的图像有$2^n$条斜率为$2^n$的分支，并在$2^n - 1$个点处与对角线相交：一次在$k / (2^n - 1)$处，$3$次在$7$处。
:::

## 用圈数来计数

帐篷图是连续的，图像由两条线段组成。$T^n$的图像由$2^n$条线段组成，每条线段在长度为$2^{-n}$的区间上，从$0$升到$1$，或从$1$降到$0$。每条线段恰好与对角线相交一次，因此$T$有$2^n$个周期为$n$的周期点。这比$D$多一个，因为对$T$，最后一条线段也与对角线相交。对$n = 1$，这些点是$0$和$\frac23$；对$n = 2$，它们是$0, \frac25, \frac23, \frac45$。

相同的计数适用于区间上每一个分段线性连续映射 $f$。映射 $f$ 的一个“段”（lap）是指 $f$ 为线性的最大区间。在每个段上，函数 $f(x) - x$ 是线性的，因此它要么有一个零点，要么没有零点，要么在整个段上恒为零。零点通过在段端点处计算 $f(x) - x$ 的符号，在精确有理算术中确定。迭代映射 $f^n$ 仍然是分段线性的。映射 $f^n$ 的拐点位于 $f^{n-1}$ 的拐点以及 $f^{n-1}$ 将其映射到 $f$ 拐点的那些点之中。

::: algorithm alg:orb-periodic-count (分段线性映射的周期点)
1. 输入：区间上的一个连续分段线性映射$f$，由其图像的有理坐标折点$(X_i, Y_i)$，$0 \le i \le m$给出，以及一个数$N$
2. 对$n = 1, \ldots, N$：
3. $\quad$若$n > 1$，则复合：$g \leftarrow f \circ g$，其折点在$g$的折点以及$g$取值为$X_i$的点处；否则$g \leftarrow f$
4. $\quad$设$(u_i, v_i)$为$g$的图像的折点，并$d_i \leftarrow v_i - u_i$
5. $\quad$对每个折点：若$d_i = 0$且$d_{i+1} = 0$，则报错停止，因为整个段都是不动点；若$d_i = 0$，计数加$u_i$；若$d_i d_{i+1} < 0$，计数零点$u_i + d_i (u_{i+1} - u_i)/(d_i - d_{i+1})$
6. $\quad$报告计数$c_n = |\operatorname{Per}_n(f)|$
7. 返回$c_1, \ldots, c_N$，以及由@eq:orb-divisor-sum得到的素周期为$n$的点数$P_n$
:::

包`iterate`中类型`PL`的`FixedPoints`方法，用 Go 包`math/big`的有理数完成第 5 步。

```go file=examples/N10/iterate/iterate.go region=fixed
n := len(m.X)
d := make([]*big.Rat, n)
for i := range m.X {
    d[i] = new(big.Rat).Sub(m.Y[i], m.X[i])
}
var out []*big.Rat
for i := 0; i < n; i++ {
    if d[i].Sign() == 0 {
        if i+1 < n && d[i+1].Sign() == 0 {
            return nil, ErrInfinite
        }
        out = append(out, m.X[i])
    }
    if i+1 < n && d[i].Sign()*d[i+1].Sign() < 0 {
        // x = X[i] + d_i (X[i+1] - X[i]) / (d_i - d_{i+1})
        t := new(big.Rat).Sub(m.X[i+1], m.X[i])
        t.Mul(t, d[i])
        t.Quo(t, new(big.Rat).Sub(d[i], d[i+1]))
        out = append(out, t.Add(t, m.X[i]))
    }
}
return out, nil
```

对帐篷映射，测试证实：对$n \le 10$，$T^n$有$2^n$个段、$2^n$个周期为$n$的周期点，素周期为$1$到$6$的点数为$2, 2, 6, 12, 30, 54$。这些数与倍增映射相同，只有$n = 1$例外，多出了$T$的固定点$\frac23$。测试也统计了下部帐篷$x \mapsto \frac32 \min(x, 1 - x)$，它的斜率为$\pm\frac32$，高度为$\frac34$。它的平方有$4$个段和$4$个不动点：$0, \frac{6}{13}, \frac35, \frac{9}{13}$。这些不动点就是$0$和$\frac35$，以及$2$-循环$\{ \frac{6}{13}, \frac{9}{13} \}$。

::: check chk:orb-periodic
1. 列出$D$的六个素周期为$3$的点，并把它们分成循环。
2. $D$有多少个素周期为$7$的循环？
3. 证明$\frac25$和$\frac45$构成帐篷映射的一个$2$-循环。
:::
