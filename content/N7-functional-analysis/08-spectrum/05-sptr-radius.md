---
title: 谱半径
---

在 A2 中，复矩阵的谱半径$\rho(A)$是特征值模的最大值，盖尔范德公式把它表示为$\lVert A^k \rVert^{1/k}$的极限（@thm:man-gelfand）。本节将该公式推广到复巴拿赫空间$X \ne \{0\}$上的有界算子$T$。由@thm:sptr-closed-bounded和@thm:sptr-nonempty知，$\sigma(T)$是紧集且非空。因此$T$的谱半径
$$ r(T) = \max \{ |z| : z \in \sigma(T) \} , $$
存在，且 $r(T) \le \lVert T \rVert$。我们记作 $r(T)$，因为下面的证明中用字母 $\rho$ 表示半径。

## 算子的多项式

对于具有复系数的多项式$p(z) = c_0 + c_1 z + \dots + c_d z^d$，设$p(T) = c_0 I + c_1 T + \dots + c_d T^d$。$p(T)$的谱由$T$的谱得到。

::: proposition prop:sptr-polynomial-mapping (多项式与谱)
对于每个具有复系数的多项式 $p$，
$$ \sigma(p(T)) = p(\sigma(T)) = \{ p(z) : z \in \sigma(T) \} . $$
:::

::: proof
若$p$为常数$c$，则$p(T) = c I$，且两边均为$\{c\}$，因为$\sigma(T)$非空。设$p$的次数为$d \ge 1$，并固定$w \in \mathbb{C}$。用$c \ne 0$因式分解$p(z) - w = c (z - z_1) \cdots (z - z_d)$。然后
$$ p(T) - w = c \, (T - z_1) \cdots (T - z_d) , $$
且这些因子可交换。若没有$z_j$属于$\sigma(T)$，则每个因子都有有界逆，因而其乘积也有有界逆。那么$w \notin \sigma(p(T))$。

现在设 $z_j \in \sigma(T)$ 对某个 $j$ 成立，且假设 $p(T) - w$ 有有界逆算子 $B$。写成 $p(T) - w = (T - z_j) C = C (T - z_j)$，其中 $C$ 是 $c$ 乘以其余因子的积。则 $(T - z_j)(C B) = I$ 且 $(B C)(T - z_j) = I$。所以 $T - z_j$ 有左逆和右逆。二者相等，且 $T - z_j$ 有有界逆 $C B$，与 $z_j \in \sigma(T)$ 矛盾。因此 $w \in \sigma(p(T))$ 当且仅当存在某个 $z_j \in \sigma(T)$ 使 $p(z_j) = w$ 成立。
:::

::: lean prop:sptr-polynomial-mapping
:::

这是多项式的**谱映射定理**。例如，$\sigma(T^n) = \{ z^n : z \in \sigma(T) \}$。由于$\sigma(T^n)$位于半径为$\lVert T^n \rVert$的圆盘内，每个$z \in \sigma(T)$都有$|z|^n \le \lVert T^n \rVert$。

## Gelfand 的公式

::: theorem thm:sptr-gelfand (Gelfand 的公式)
设$X \ne \{0\}$为复Banach空间，且设$T \in B(X)$。则
$$ r(T) = \lim_{n \to \infty} \lVert T^n \rVert^{1/n} = \inf_{n \ge 1} \lVert T^n \rVert^{1/n} . $$
:::

::: proof
如上所述，$r(T) \le \lVert T^n \rVert^{1/n}$对每个$n \ge 1$成立。因此$r(T) \le \inf_n \lVert T^n \rVert^{1/n} \le \liminf_n \lVert T^n \rVert^{1/n}$。还需证明$\limsup_n \lVert T^n \rVert^{1/n} \le \rho$对每个$\rho > r(T)$成立。

固定 $x \in X$、$f \in X^*$ 和 $n \ge 0$。解析集包含开集 $\Omega = \{ z : |z| > r(T) \}$。在 $\Omega$ 上定义 $h(z) = z^{n+1} f(R(z) x)$。由 @lem:sptr-cauchy-riemann 及乘积法则，$h$ 满足 Cauchy-Riemann 方程在 $\Omega$ 上。设 $r > \lVert T \rVert$ 和 $r > \rho$。对于 $|z| = r$，@eq:sptr-neumann 给出级数
$$ h(z) = \sum_{k=0}^{\infty} f(T^k x) \, z^{n-k} , $$
在圆上一致收敛，因为$|f(T^k x)| \le \lVert f \rVert \lVert T \rVert^k \lVert x \rVert$。函数$z^{n-k}$在圆上的平均值为$1$当$k = n$，且为$0$当$k \ne n$。因此，函数$h$在半径为$r$的圆上的平均值为$f(T^n x)$。

由@lem:sptr-cauchy-riemann的第2部分可知，$h$在半径为$\rho$的圆上的平均值也是$f(T^n x)$。预解式在此圆上连续，因此$C_\rho = \max_{|z| = \rho} \lVert R(z) \rVert$是有限的。于是
$$ |f(T^n x)| \le \rho^{n+1} \max_{|z| = \rho} |f(R(z) x)| \le C_\rho \, \rho^{n+1} \lVert f \rVert \lVert x \rVert . $$
在满足$\lVert f \rVert \le 1$的$f$上取最大值。由@cor:hahn-separates-points的复形式（@exr:hahn-complex-real）可知它为$\lVert T^n x \rVert$，所以$\lVert T^n \rVert \le C_\rho \rho^{n+1}$。于是$\lVert T^n \rVert^{1/n} \le (C_\rho \rho)^{1/n} \rho \to \rho$。
:::

::: lean thm:sptr-gelfand
:::

这是格尔丰德的**谱半径公式**。对于矩阵，它变为@thm:man-gelfand，这兑现了A2第14.6节的承诺。

## 平移与Volterra算子

右移保持范数，因此对每个$n$有$\lVert S^n \rVert = 1$，且$r(S) = 1$。这与$\sigma(S) = \overline{\mathbb{D}}$（@prop:sptr-shift）一致。

::: proposition prop:sptr-volterra ($V$的谱)
$L^2[0, 1]$上的沃尔泰拉算子$V$没有特征值，且$\sigma(V) = \sigma_c(V) = \{0\}$。因此$r(V) = 0$。
:::

::: proof
由@prop:bop-volterra-powers得 $\lVert V^n \rVert \le 1/n!$，进而有 $(1/n!)^{1/n} \to 0$。由@thm:sptr-gelfand得 $r(V) = 0$，所以 $\sigma(V) \subseteq \{0\}$。由@thm:sptr-nonempty得 $\sigma(V) = \{0\}$。@ex:sptr-volterra-no-eigenvalue表明$V$没有特征值。由@prop:bop-volterra-range可知，其值域是稠密的，但不等于整个$L^2[0, 1]$。因此$0 \in \sigma_c(V)$。
:::

::: lean prop:sptr-volterra
:::

这兑现了第三章的承诺：$\lVert V^n \rVert^{1/n}$的极限是$V$的谱半径，$V$的谱是$\{0\}$。@fig:sptr-gelfand比较了估计值$\lVert V^n \rVert^{1/n}$与$\lVert S^n \rVert^{1/n} = 1$。每个$z \ne 0$都属于$V$的预解集。因此，对每个$g$，方程$(z - V) f = g$都有唯一解$f \in L^2[0, 1]$，正像@thm:bop-volterra-inverse用$z = 1/\lambda$求得的那样。

::: figure fig:sptr-gelfand {fig=n7-sptr-gelfand width=0.75}
由离散化的$V$算出的$\lVert V^n \rVert^{1/n}$估计值，其中$n = 1, \dots, 20$（点）、@prop:bop-volterra-powers的界$(1/n!)^{1/n}$（线）和右移的常数估计值$\lVert S^n \rVert^{1/n} = 1$（圆圈）。$V$的估计值趋向$r(V) = 0$，第一个为$\lVert V \rVert = 2/\pi$。
:::

## 幂的估算

该公式提供了一种从矩阵各次幂的范数来估算其谱半径的方法。

::: algorithm alg:sptr-radius (谱半径的估计)
1. 给定一个复数 $m \times m$ 矩阵 $A$ 和一个数 $N$ 次幂
2. 令 $P = A$
3. 对于$n = 1, \dots, N$：返回$e_n = \lVert P \rVert^{1/n}$，其范数为@alg:sptr-resolvent，并将$P$替换为$P A$
:::

```go file=examples/N7/spectrum/spectrum.go region=radius
e := make([]float64, nmax)
p := a
for n := 1; n <= nmax; n++ {
    e[n-1] = math.Pow(Norm(p), 1/float64(n))
    p = Mul(p, a)
}
```

对于$A = \begin{pmatrix} 1/2 & 1 \\ 0 & 1/2 \end{pmatrix}$，谱半径是$\frac12$。估计值为$e_{10} \approx 0.675$、$e_{100} \approx 0.527$和$e_{400} \approx 0.508$。它们下降缓慢，因为$A^n$对角线上方有元素$n \, 2^{1-n}$，且$n^{1/n} \to 1$变化缓慢。

::: check chk:sptr-radius
1. 求右移$T = S$与$T = M$的$\sigma(T^2 + T)$。
2. 设$T$为幂零元，$T^m = 0$对某个$m$成立。求$\sigma(T)$。
3. 用公式求$r(2 S^*)$和$r(M)$，并与第8.3节的谱作比较。
:::
