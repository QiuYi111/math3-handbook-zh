---
title: 机器发现的不良素数
---

## 整数上的曲线

设$g \in \mathbb{Z}[x, y]$且$X = \operatorname{Spec}\mathbb{Z}[x, y]/(g)$。若$g$模$p$不是常数，则素数$p$上的纤维是$\mathbb{F}_p$上由$g = 0$定义的曲线。若纤维$X_p$在$\mathbb{F}_p$上不是相对维数为$1$的光滑曲线，则称素数$p$对$g$是*坏的*。由@thm:smo-regular和@lem:smo-minor知，$p$是坏的，当且仅当$g$、$\partial g/\partial x$和$\partial g/\partial y$在$\overline{\mathbb{F}}_p$中有公共零点。这也包括$p$整除$g$的情形。在好素数$X$上方，每个点处都有$\mathbb{Z}$光滑。若整数上由$\mathbb{Q}$定义的曲线也光滑，则由$g$、$\partial g/\partial x$和$\partial g/\partial y$生成的理想包含一个不等于$0$的整数。因此坏素数只有有限多个，且$X$在$\operatorname{Spec}\mathbb{Z}$的其余点构成的这个开集上光滑，相对维数为$1$。

零点所在的域可能比$\mathbb{F}_p$大。因此，仅检验坐标为$\mathbb{F}_p$中元素的所有点是不够的。我们用线性代数。设$g$关于$y$首一，次数为$e \ge 1$。对环$K$，环$K[x, y]/(g)$是$K[x]$上的自由模，基为$1, y, \dots, y^{e - 1}$。对$h \in K[x, y]$，令$M(h)$为乘以$h$的$e \times e$矩阵。其行列式是结式$\operatorname{Res}_y(g, h)$。由@eq:talg-adjugate知，它在$K[x, y]/(g)$中是$h$的倍数，因此属于理想$(g, h)$。

::: algorithm alg:smo-bad-primes (仿射平面曲线的不良素数)
*输入：*$g \in \mathbb{Z}[x, y]$，关于$y$首一。*输出：*$g$的所有坏素数，每个坏素数附上它在$\overline{\mathbb{F}}_p$上奇点的$x$坐标，这些坐标作为某个多项式的根给出；或“无解”。

1. 计算$\mathbb{Z}[x]$中的$R_1 = \det M(\partial g/\partial y)$和$R_2 = \det M(\partial g/\partial x)$。
2. 计算$N = \operatorname{Res}_x(R_1, R_2) \in \mathbb{Z}$。如果某个$R_i$是常数$c \neq 0$，就取$N = c$。否则，如果其中有$0$，就取$N = 0$。如果$N = 0$，则停止并给出“无解”。
3. 对每个整除$N$的素数$p$：在$\mathbb{F}_p[x]$上通过列运算把$e \times 2e$矩阵$(M(\partial g/\partial y) \mid M(\partial g/\partial x))$化为三角矩阵。设$D_p$为其对角线的乘积。若$D_p$不是$\mathbb{F}_p[x]$的单位，则$p$是坏的，且$D_p$的根就是$x$坐标。当$D_p = 0$时，每个$x$都是根。
:::

*为什么这是对的。* 数$N$位于$\mathbb{Z}[x]$的理想$(R_1, R_2)$中，所以它位于$(g, \partial g/\partial y, \partial g/\partial x)$中。如果$p$是坏的，那么$N$在公共零点处为$0$，并且$p$整除$N$。现在固定$p$。矩阵的列生成$\mathbb{F}_p[x, y]/(g)$中$\partial g/\partial x$和$\partial g/\partial y$的理想。所以余核是$Q = \mathbb{F}_p[x, y]/(g, \partial g/\partial x, \partial g/\partial y)$。列运算不会改变它。$\operatorname{Spec} Q$的点就是奇点。当且仅当三角矩阵在该处不可逆，也就是当且仅当$D_p = 0$在该处成立时，$Q$在$x$的某个值上的纤维不是$0$。

在`examples/G13/smooth/`步中，第3步是函数`Singular`，而第1至第3步就是这个函数：

```go file=examples/G13/smooth/smooth.go region=bad
// Bad returns D_p for each bad prime p of the curve g = 0, where g is monic in y. The answer false means "no answer".
func Bad(g Curve) (map[int][]int, bool) {
    N := resultant(det(g.matrix(g.dy())), det(g.matrix(g.dx())))
    if N.Sign() == 0 {
        return nil, false
    }
    bad := map[int][]int{}
    for _, p := range primes(N) {
        if D := Singular(g, p); len(D) != 1 { // D is not a constant, or it is 0 and has length 0
            bad[p] = D
        }
    }
    return bad, true
}
```

即使一般纤维是光滑的，如果$R_1$和$R_2$有一个共同根，而它的取值使$y$有两个不同的值，答案“无解”也可能出现。换一下坐标通常有帮助。

## 两条三次曲线

::: example ex:smo-bad-primes (素数 $2$ 和 $37$)
1. 设 $g = y^2 - x^3 + x$。则 $M(2y) = \begin{pmatrix} 0 & 2(x^3 - x) \\ 2 & 0 \end{pmatrix}$ 和 $M(1 - 3x^2)$ 是单位矩阵的倍数。所以 $R_1 = -4(x^3 - x)$ 和 $R_2 = (3x^2 - 1)^2$。程序求得 $\lvert N \rvert = 4096 = 2^{12}$。在 $p = 2$ 处，矩阵的列是 $0$、$0$，以及 $(x + 1)^2$ 乘以单位矩阵的列。所以 $D_2 = (x + 1)^4$，而 $2$ 与点 $(1, 0)$ 不兼容，如 @ex:smo-good-reduction 所示。
2. 设 $g = y^2 + y - x^3 + x$。现在 $\partial g/\partial y = 2y + 1$ 且 $R_1 = -(4x^3 - 4x + 1)$。函数 $4x^3 - 4x + 1$ 在 $3x^2 - 1$ 的零点处的值为 $1 \pm 8/(3\sqrt{3})$，其乘积为 $1 - 64/27 = -37/27$。这解释了程序的结果 $\lvert N \rvert = 37^2$。因此 $37$ 是唯一的候选，而 $D_{37}$ 的唯一根是 $5$。对于 $x = 5$，我们需要 $2y + 1 = 0$，所以 $y = 18$。确实，$3 \cdot 5^2 - 1 = 74$、$2 \cdot 18 + 1 = 37$ 和 $18^2 + 18 - 5^3 + 5 = 222 = 6 \cdot 37$ 都是 $0$ 模 $37$。素数 $2$ 是合适的，因为 $2y + 1 = 1$ 模 $2$（@fig:smo-bad-primes）。
:::

::: figure fig:smo-bad-primes {fig=g13-smo-bad-primes width=0.95}
$y^2 + y = x^3 - x$的点，其坐标属于$\mathbb{F}_p$，对应五个素数。该曲线在$p = 2, 3, 5, 7$处光滑。对于$p = 37$，程序找出奇点$(5, 18)$。
:::

该算法处理仿射曲线。无穷远点呢？第二条曲线的射影闭包是$y^2z + yz^2 = x^3 - xz^2$。对于$z = 0$，我们得到$x = 0$，因此在每个素数上有一个点$(0 : 1 : 0)$。在图表$y = 1$中，方程是$z + z^2 - x^3 + xz^2 = 0$，对$z$求导得$1$，在$(0, 0)$处成立。因此该点在每个素数上都是光滑的。对每个方程$y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$，同样的论证成立，因为含$a_1, \dots, a_6$的项不会改变线性部分$z$。对于这类曲线，射影曲线的不良素数就是仿射曲线的不良素数。对于其他曲线，则必须检验包含无穷远点的图表。

::: check chk:smo-computing
1. 手动找出$y^2 = x^3 + 1$的坏素数。
2. 该算法对$g = y - x^5$给出什么结果？
3. 求$x^2 + y^2 = 1$在仿射平面中的坏素数，以及它的射影闭包的坏素数。
4. 在$\mathbb{Q}$上作代换$x = 4X$和$y = 8Y$，代入$y^2 = x^3 - x$。求一个在$\mathbb{Z}$上的方程，使新坐标在$\mathbb{F}_2$上光滑。它的射影闭包在$\mathbb{F}_2$上会怎样？能不能有另一个在$\mathbb{Z}$上的三次形式，它在$\mathbb{Q}$上给出相同的射影曲线，并且在$\mathbb{F}_2$上光滑？要证明“不能”，需要什么？
:::
