---
title: 除法多项式
---

点$2P$满足$x(2P) = \phi_2/\psi_2^2$，依据是@eq:tors-double-x。这是以$P$的坐标为变量的多项式之比，其中$\phi_2$和$\psi_2$的定义见下文。对$nP$也有同样的公式，而分母$\psi_n$恰好在阶整除$n$的点处为零。本节用递推来构造它们。

## 递推关系

本节中$a$和$b$是未知量，且$f = x^3 + ax + b$。关于$x$和$y$的多项式取模$y^2 - f$，因此每一个都可以写成$g_0(x) + y\,g_1(x)$。

::: definition def:tors-division-polynomial (除法多项式)
**除法多项式** $\psi_n$ 的 $y^2 = x^3 + ax + b$ 是在 $\mathbb{Z}[a, b, x, y]$ 中的多项式，对 $y^2 - f$ 取模，由 $\psi_0 = 0$、$\psi_1 = 1$、$\psi_2 = 2y$、$\psi_3$ 给出，如 @eq:tors-psi3 所示。
$$ \psi_4 = 4y\,(x^6 + 5ax^4 + 20bx^3 - 5a^2x^2 - 4abx - 8b^2 - a^3) , $$
以及分别对$m \geq 2$和$m \geq 3$
$$ \psi_{2m+1} = \psi_{m+2}\psi_m^3 - \psi_{m-1}\psi_{m+1}^3 , \qquad \psi_{2m} = \frac{\psi_m}{2y} \left( \psi_{m+2}\psi_{m-1}^2 - \psi_{m-2}\psi_{m+1}^2 \right) . $$ {#eq:tors-recursion}
此外，对$n \geq 1$有$\phi_n = x\psi_n^2 - \psi_{n+1}\psi_{n-1}$。
:::

除以$2y$是整除：每个$\psi_n$的系数都是整数[@silverman2009，习题 3.7]。在域$K$中，若$2 \neq 0$成立，代入数$a$、$b$，$\psi_n(P)$是曲线在点$P$处的取值。

对于$n = 2$，定义给出$\phi_2 = 4xy^2 - \psi_3 = 4xf - \psi_3 = x^4 - 2ax^2 - 8bx + a^2$。这是@eq:tors-double-x的分子，所以$x(2P) = \phi_2/\psi_2^2$。

::: proposition prop:tors-division-recursion (除法多项式的性质)
设 $n \geq 1$。

1. 对奇数$n$，$\psi_n$只是$x$的多项式，最高次项为$n x^{(n^2 - 1)/2}$。对偶数$n$，$\psi_n = y\,g_n(x)$，其中$g_n$的最高次项为$n x^{(n^2 - 4)/2}$。
2. 设$K$是特征为 0 的域，$E : y^2 = x^3 + ax + b$是$K$上的椭圆曲线。对$n \geq 2$，$E(\overline{K})$中的点$P \neq O$在$E[n]$中，当且仅当$\psi_n(P) = 0$。
3. 沿用第 2 部分中的$K$和$E$，设$P \in E(K)$，且$P \neq O$、$nP \neq O$成立。则$x(nP) = \phi_n(P)/\psi_n(P)^2$。
:::

::: proof
第 1 部分由@eq:tors-recursion对$n$作归纳推出，@exr:tors-psi-degree完成了这一步。第 2 部分对$n = 2$和$n = 3$的情形就是@prop:tors-order-two和@prop:tors-order-three-flex；第 3 部分对$n = 2$就是@eq:tors-double-x。一般情形我们不证明。它的证明是对$n$的归纳，用到加法公式，可参考[@silverman2009，习题 3.7]。下面程序包中的测试`TestPhiAgainstMultiples`在五条曲线上用精确分数检查了$n \leq 8$时的第 3 部分。
:::

## 复数域上的 n 阶 torsion

$E[n]$在$\mathbb{C}$上有多少个点？取一个格$\Lambda$及其曲线$y^2 = 4x^3 - g_2x - g_3$。由@prop:ell-torus-curve，映射$\Phi$是从$\mathbb{C}/\Lambda$到这条曲线的双射；由@eq:ell-group-law，它是群同构。

所以$E[n]$对应于满足$nz \in \Lambda$的$z$（@fig:tors-division，左），即对应于$\tfrac1n\Lambda/\Lambda$。取$\Lambda$的一组基$\omega_1$、$\omega_2$，这些点就是满足$0 \leq i, j < n$的点$(i\omega_1 + j\omega_2)/n$。因此
$$ E[n] \cong \mathbb{Z}/n\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z} , \qquad \#E[n] = n^2 . $$
代换$y = 2y'$将格曲线化为短形式$y'^2 = x^3 - \tfrac14 g_2x - \tfrac14 g_3$。第 8 章证明，$\mathbb{C}$上的每个短形式都以这种方式来自一个格，因此这个计数对$\mathbb{C}$上的每条椭圆曲线都成立。

::: figure fig:tors-division {fig=t4-tors-division width=0.95}
左图：正方形环面上的九个点$(k + l\mathrm{i})/3$，其中$0 \leq k, l \leq 2$，它们是$E[3]$的像。右图：对于$y^2 = x^3 - x$，画出$\psi_3 = 3x^4 - 6x^2 - 1$和$f = x^3 - x$（虚线）的图像。在$\psi_3$的两个实根中，只有$x_0 \approx 1.468$使$f(x_0) > 0$成立，它给出两个阶为 3 的实点。
:::

次数与这个计数相符。对奇数$n$，$E[n]$中除$O$外的点满足$y \neq 0$，因为它们的阶是奇数。所以$\psi_n$的$(n^2 - 1)/2$个根每个给出两个点，再加上$O$，共得$n^2$个点。对偶数$n$，$g_n$的$(n^2 - 4)/2$个根给出$n^2 - 4$个点，再加上三个阶为 2 的点和$O$，共得$n^2$个点。这个计数要求根互不相同，这由第 2 部分和§$\#E[n] = n^2$推出。

取$y^2 = x^3 - x$（@fig:tors-division）。它的群$E[2]$是$O$、$(0, 0)$和$(\pm 1, 0)$，且都有理数。它的$\psi_3 = 3x^4 - 6x^2 - 1$的根为$x^2 = 1 \pm 2/\sqrt{3}$。只有$x_0 = \sqrt{1 + 2/\sqrt3}$给出实点，约为$(1.468, \pm 1.302)$。没有有理根，所以$E(\mathbb{Q})[3] = \{O\}$。对$y^2 = x^3 + 1$，上一节得到$E(\mathbb{Q})[2]$和$E(\mathbb{Q})[3]$，它们的阶分别为 2 和 3。

## 计算除法多项式

对奇数$n$记$\psi_n = q_n$，对偶数$n$记$\psi_n = y\,q_n$；一旦$a$和$b$是整数，就有$q_n \in \mathbb{Z}[x]$。在@eq:tors-recursion中，含偶数个（非零，重数计入）偶指标因子的每个乘积带$y^2$或$y^4$，它们变为$f$或$f^2$。对奇数$m = 2k + 1$，当$k$为偶数时，因子$f^2$落在第一个乘积上；当$k$为奇数时，落在第二个乘积上。

::: algorithm alg:tors-division (整数环上的除法多项式)
输入整数 $a$, $b$ 和 $n \geq 4$。
1. $f \gets x^3 + ax + b$; $q_0, \dots, q_4 \gets 0, 1, 2, \psi_3, \psi_4/y$
2. 对$m = 5, \dots, n$：$k \gets \lfloor m/2 \rfloor$
3. 如果$m$是奇数且$k$是偶数：$q_m \gets f^2 q_{k+2}q_k^3 - q_{k-1}q_{k+1}^3$
4. 如果$m$是奇数且$k$是奇数：$q_m \gets q_{k+2}q_k^3 - f^2 q_{k-1}q_{k+1}^3$
5. 如果$m$是偶数：$q_m \gets q_k(q_{k+2}q_{k-1}^2 - q_{k-2}q_{k+1}^2)/2$
6. 返回$q_0, \dots, q_n$。
:::

对偶数$m$，括号内任一乘积乘以$\psi_k$后都带$y^2$，$2y\psi_m$也是如此。因此因子$y^2$可以约去，只剩下除以 2。程序包`torsion`用大整数运行该算法。

```go file=examples/T4/torsion/division.go region=division
// Psi returns q_0, ..., q_n for y^2 = f(x) = x^3 + ax + b, where the
// division polynomial is psi_m = q_m for m odd and psi_m = y q_m for m even.
// It runs the recursion of the text with y^2 replaced by f.
func Psi(a, b int64, n int) []Poly {
    f := P(b, a, 0, 1)
    q := []Poly{P(), P(1), P(2), P(-a*a, 12*b, 6*a, 0, 3),
        mul(P(4), P(-8*b*b-a*a*a, -4*a*b, -5*a*a, 20*b, 5*a, 0, 1))}
    for m := len(q); m <= n; m++ {
        k := m / 2
        if m%2 == 1 { // psi_{2k+1} = psi_{k+2} psi_k^3 - psi_{k-1} psi_{k+1}^3
            u := mul(q[k+2], q[k], q[k], q[k])
            v := mul(q[k-1], q[k+1], q[k+1], q[k+1])
            if k%2 == 0 { // psi_{k+2} and psi_k carry the factor y
                u = mul(u, f, f)
            } else {
                v = mul(v, f, f)
            }
            q = append(q, sub(u, v))
        } else { // 2y psi_{2k} = psi_k (psi_{k+2} psi_{k-1}^2 - psi_{k-2} psi_{k+1}^2)
            u := mul(q[k+2], q[k-1], q[k-1])
            v := mul(q[k-2], q[k+1], q[k+1])
            q = append(q, half(mul(q[k], sub(u, v))))
        }
    }
    return q[:n+1]
}
```

在$y^2 = x^3 + 1$上，该程序给出$q_3 = 3x^4 + 12x$和$q_4 = 4x^6 + 80x^3 - 32$。测试验证$q_n$对于$n \leq 9$具有部分1中的次数和首项系数。

::: check chk:tors-division
1. $\psi_5$作为$x$的多项式，其次数是多少？
2. 为何$\psi_2 = 2y$恰好在阶为2的点处消失？
3. $E[5]$在$\mathbb{C}$上有多少个点？其中有多少个点属于$O$，或满足$y = 0$？
:::
