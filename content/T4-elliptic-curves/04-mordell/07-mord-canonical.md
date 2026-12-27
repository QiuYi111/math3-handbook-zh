---
title: 典范高度
---

朴素高度仅在有界误差范围内满足$h(2P) \approx 4h(P)$。涅尔和泰特通过取极限消除了这个误差。结果是一个恰好像平方一样加倍、且与模型无关的高度。

## 极限

设$E$为定义在$\mathbb{Q}$上的椭圆曲线，形式为@eq:mord-integral。@thm:mord-height-lemmas的（b）和（c）部分给出一个常数$c_E = \max(\kappa, \kappa'')$与
$$ |h(2P) - 4h(P)| \leq c_E \quad \text{for all } P \in E(\mathbb{Q}) . $$ {#eq:mord-double-error}
在任何其他具有有理系数的 Weierstrass 模型中，朴素高度与这一高度相差一个有界量，此点已在@lem:mord-shape之前说明。因此，@eq:mord-double-error在所有模型上都成立，且常数$c_E$依赖于模型。

::: definition def:mord-canonical (典范高度)
设$E$是定义在$\mathbb{Q}$上的椭圆曲线，并取某一 Weierstrass 模型的朴素高度$h$。$P \in E(\mathbb{Q})$的**典范高度**为
$$ \hat{h}(P) = \lim_{n \to \infty} \frac{h(2^nP)}{4^n} . $$
:::

它也称为 Néron-Tate 高度。两个模型给出的朴素高度仅相差一个有界量，而除以 $4^n$即可消除这一差异。因此 $\hat{h}$仅依赖于曲线在 $\mathbb{Q}$上的同构类。

::: proposition prop:mord-canonical-quadratic (范数是一个二次型)
设$E$为定义在$\mathbb{Q}$上的椭圆曲线，其中$c_E$如@eq:mord-double-error所述。

(a) 极限$\hat{h}(P)$对每一个$P$及$|\hat{h}(P) - h(P)| \leq c_E/3$都存在。

（b）$\hat{h}(2P) = 4\hat{h}(P)$、$\hat{h}(-P) = \hat{h}(P)$和$\hat{h}(P) \geq 0$。

(c) $\hat{h}(P) = 0$ 当且仅当 $P$ 有有限阶。

(d) $\hat{h}(P + Q) + \hat{h}(P - Q) = 2\hat{h}(P) + 2\hat{h}(Q)$对所有$P, Q$成立。因此$\hat{h}(nP) = n^2\hat{h}(P)$对每个整数$n$成立，且$\langle P, Q \rangle = \hat{h}(P + Q) - \hat{h}(P) - \hat{h}(Q)$是双线性的。
:::

::: proof
(a) 代入 $a_n = h(2^nP)/4^n$。将 @eq:mord-double-error 应用于 $2^nP$，并除以 $4^{n+1}$：
$$ |a_{n+1} - a_n| \leq \frac{c_E}{4^{n+1}} . $$
对于$m > n$，这些步骤的和得到$|a_m - a_n| \leq c_E(4^{-n-1} + 4^{-n-2} + \dots) = c_E/(3 \cdot 4^n)$。所以$(a_n)$是一个柯西序列且收敛。由$n = 0$和$m \to \infty$可得$|\hat{h}(P) - h(P)| \leq c_E/3$。

*第（b）部分。* $2P$的数列是$h(2^{n+1}P)/4^n = 4a_{n+1}$，因此$\hat{h}(2P) = 4\hat{h}(P)$。点$2^nP$和$-2^nP$具有相同的$x$，所以$\hat{h}(-P) = \hat{h}(P)$。每一个$a_n \geq 0$，因此$\hat{h}(P) \geq 0$。

(c) 若$P$有有限阶，则点$2^nP$构成一个有限集合，因此$h(2^nP)$有界且$\hat{h}(P) = 0$。反之，设$\hat{h}(P) = 0$。由(b)知，对每个$k$都有$\hat{h}(2^kP) = 0$，且由(a)知$h(2^kP) \leq c_E/3$。高度不超过$c_E/3$的点只有有限多个，这是由@prop:mord-finite-height应用于$x$所得。所以存在$j < k$使得$2^jP = 2^kP$成立，且$P$有有限阶。

*第（d）部分。* 这需要对朴素高度成立的近似平行四边形法则：$h(P + Q) + h(P - Q) - 2h(P) - 2h(Q)$有界。其证明通过@thm:mord-height-lemmas中的计数方式，在$x(P + Q) + x(P - Q)$和$x(P + Q)\,x(P - Q)$关于$x(P)$与$x(Q)$的公式中完成。我们省略证明，参见[@silverman2009, 第八章第九节]。接受该法则后，将$P$和$Q$替换为$2^nP$和$2^nQ$，除以$4^n$，再取极限$n \to \infty$。误差有界项消失，精确法则随之成立。对$n$进行归纳，结合$Q = P$可得$\hat{h}(nP) = n^2\hat{h}(P)$。配对的双线性性质可通过同一来源中的代数论证得出。
:::

由（d），$\hat{h}$可推广为在$E(\mathbb{Q}) \otimes \mathbb{R} \cong \mathbb{R}^r$上的正定二次型。事实上，在那里它是正定的，这是一个我们不证明的进一步结果[@silverman2009, 第八章第九节]。若$P_1, \dots, P_r$对$E(\mathbb{Q})$模 torsion 生成，则矩阵$(\tfrac12\langle P_i, P_j \rangle)$的行列式是$E$的*调节数*。因子$\tfrac12$使对角项变为$\hat{h}(P_i)$，因此在情形37a中，调节数为$0.0511$。它衡量了有理点格的体积，并出现在贝奇-斯温纳顿-戴尔猜想中。

有些书把朴素高度减半，因为作为$E$上的函数，$x$的次数为 2。它们的典范高度是我们的一半，导子为 37 的曲线对应的是$0.0256$。

## 计算极限

序列$h(2^nP)/4^n$只需要加倍。$2^nP$的位数随$4^n$增长，因此在$n = 12$时，分子约有 372 000 位。采用两种方法可以让计算量保持很小。只需要$x$坐标，而@eq:mord-phi-psi的四次型可以把它加倍。对于长 Weierstrass 形式，将$X = 4x$代入@eq:mord-phi-psi，得到$x(2P) = \Phi(x, 1)/\Psi(x, 1)$，其中
$$ \Phi = X^4 - b_4X^2Z^2 - 2b_6XZ^3 - b_8Z^4 , \qquad \Psi = 4X^3Z + b_2X^2Z^2 + 2b_4XZ^3 + b_6Z^4 . $$
其次，$\Phi(X, Z)$与$\Psi(X, Z)$的公因数整除它们的萨尔维斯特矩阵的行列式$R$，依据@eq:mord-sylvester。因此，取其与较小数值$R$的最大公约数，而不与两个巨大的数值取最大公约数。

::: algorithm alg:mord-canonical (通过倍增计算典范高度)
输入：一个 Weierstrass 方程的整数$a_1, \dots, a_6$，一个点$P \neq O$，以及步数$n$。
1. 由$b_2, b_4, b_6, b_8$计算$\Phi$和$\Psi$，并求行列式$R$
2. 把$X/Z \gets x(P)$化为最简分式，并满足$Z > 0$
3. 对于$k = 0, \dots, n$：
4. 记录 $\log\max(|X|, Z)/4^k$；如果 $Z = 0$，从此记录 0。
5. $(X, Z) \gets (\Phi(X, Z), \Psi(X, Z))$除以它与$R$的最大公因数
6. 返回记录的值
:::

第$k$步的值与$\hat{h}(P)$相差不超过$c_E/(3 \cdot 4^k)$，由（a）的证明可知。

```go file=examples/T4/height/canonical.go region=canonical
// Canonical lists h(2^k P)/4^k for k = 0, ..., n. These tend to the
// canonical height of P, and the error at step k is at most c_E/(3 * 4^k).
func Canonical(E *ellcurve.Curve[*big.Rat], P ellcurve.Point[*big.Rat], n int) ([]float64, error) {
    f, err := Duplication(E)
    if err != nil || !E.OnCurve(P) {
        return nil, ErrNotIntegral
    }
    out := make([]float64, 0, n+1)
    if P.Inf {
        return append(out, make([]float64, n+1)...), nil
    }
    R := f.Resultant()
    X, Z := new(big.Int).Set(P.X.Num()), new(big.Int).Set(P.X.Denom())
    scale := 1.0
    for k := 0; k <= n; k++ {
        if Z.Sign() == 0 { // 2^k P = O, so P has finite order
            out = append(out, 0)
            continue
        }
        h := LogAbs(Z)
        if X.Sign() != 0 && X.CmpAbs(Z) > 0 {
            h = LogAbs(X)
        }
        out = append(out, h/scale)
        X, Z = f.DoubleX(X, Z, R)
        scale *= 4
    }
    return out, nil
}
```

::: example ex:mord-canonical-37a (导子为 37 的曲线上的典范高度)
对于$y^2 + y = x^3 - x$，量为$b_2 = 0$、$b_4 = -2$、$b_6 = 1$和$b_8 = -1$，因此得到$\Phi = X^4 + 2X^2Z^2 - 2XZ^3 + Z^4$和$\Psi = 4X^3Z - 4XZ^3 + Z^4$。它们的行列式是$R = 1369 = 37^2 = \Delta^2$。对于$P = (0, 0)$，值$h(2^nP)/4^n$如下，四舍五入到六位小数。

| $n$ | 0 | 1 | 2 | 3 | 4 | 6 | 8 | 10 | 12 |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $h(2^nP)/4^n$ | 0 | 0 | 0.043322 | 0.050295 | 0.051101 | 0.051101 | 0.051111 | 0.051111 | 0.051111 |

因此$\hat{h}(P) = 0.051111$精确到小数点后六位，更多位数字给出$0.0511114082$。
:::

收敛是不均匀的。数值在三步内保持接近$0.051101$，然后上升到$0.051111$（@fig:mord-canonical）。每一步都加上误差项@eq:mord-double-error除以$4^{n+1}$。

::: figure fig:mord-canonical {fig=t4-mord-canonical width=0.85}
$h(2^nP)/4^n$在$P = (0, 0)$上，于$y^2 + y = x^3 - x$和$0 \le n \le 12$处的值，相对于极限$\hat{h}(P) = 0.0511114$。从$n = 4$开始，每一个值都位于极限$1.1 \times 10^{-5}$附近。
:::

第（d）部分解释了抛物线@fig:mord-height-growth：$h(nP) = \hat{h}(nP) + O(1) = 0.0511\,n^2 + O(1)$，其误差有界于$c_E/3$。

::: check chk:mord-canonical
1. 使用@prop:mord-canonical-quadratic和表格，求出导线37的曲线上$\hat{h}(2P)$和$\hat{h}(3P)$。
2. 设$T$为一个阶为2的点。利用（b）部分及仅此部分，证明$\hat{h}(T) = 0$。
3. 如果朴素高度减半，那么值$0.0511$会怎样？
:::
