---
title: 消元
---

基底@eq:grob-cubic-lex中含有$y^3 - z^2$，这是不含$x$的方程。我们要证明：字典序下的 Gröbner 基能找出所有这种方程。

::: definition def:grob-elimination-ideal (消元理想)
设$I$是$P = k[x_1, \dots, x_n]$的理想，并设$0 \le l < n$。$I$的第$l$个**消元理想**为$I_l = I \cap k[x_{l + 1}, \dots, x_n]$。它是$k[x_{l + 1}, \dots, x_n]$的理想，且$I_0 = I$。
:::

::: lean def:grob-elimination-ideal
:::

::: theorem thm:grob-elimination (消元)
设$G$是$I$关于字典序$x_1 > x_2 > \dots > x_n$的 Gröbner 基，并设$0 \le l < n$。则$G_l = G \cap k[x_{l + 1}, \dots, x_n]$是$I_l$关于字典序$x_{l + 1} > \dots > x_n$的 Gröbner 基。若$G$是约化的，则$G_l$也是约化的。
:::

::: proof
称$x_{l + 1}, \dots, x_n$为后一组变量。在字典序中，含$x_1, \dots, x_l$中某一个变量的单项式，都大于只含后一组变量的单项式。因此，若$\mathrm{LM}(g)$只含后一组变量，则$g$的所有项都只含后一组变量，且$g \in k[x_{l + 1}, \dots, x_n]$。

集合$G_l$有限，由$I_l$中的非零元素组成。设$f \in I_l$非零。由于$f \in I$，存在$\mathrm{LM}(g)$，满足$g \in G$，且整除$\mathrm{LM}(f)$。因此$\mathrm{LM}(g)$只含后一组变量，且$g \in G_l$。这说明$G_l$是$I_l$的 Gröbner 基。@def:grob-reduced的条件对$G$成立，因而对子集$G_l$也成立。
:::

::: lean thm:grob-elimination
:::

证明只用到字典序的一个性质，@exr:grob-elimination用它研究了其他序。一般地，分次序不具有这一性质。

::: algorithm alg:grob-eliminate (消元)
输入：整数`l`，满足$0 \le l < n$；以及$k[x_1, \dots, x_n]$中多项式的一个列表`fs`，满足$k = \mathbb{Q}$。输出：$I_l$的约化字典序 Gröbner 基，其中$I$由`fs`生成。

```go file=examples/A7/groebner/groebner.go region=eliminate
// Eliminate returns the reduced lex Gröbner basis of the elimination ideal
// of the polynomials without the first l variables.
func Eliminate(l int, fs []Poly) []Poly {
    var out []Poly
    for _, g := range Order(Lex).Reduced(fs) {
        if degree(g[0].E[:l]) == 0 {
            out = append(out, g)
        }
    }
    return out
}
```
:::

## 由参数表示得到方程

设$p, q \in k[t]$。平面曲线由$y = p(t)$、$z = q(t)$给出。哪些多项式$F \in k[y, z]$满足$F(p, q) = 0$？它们构成环同态$k[y, z] \to k[t]$的核，其中$y \mapsto p$，$z \mapsto q$。我们说这个核是一个消元理想：
$$ \{F \in k[y, z] : F(p, q) = 0\} = (y - p,\ z - q) \cap k[y, z] , $$ {#eq:grob-implicit}
其中$(y - p, z - q)$是$k[t, y, z]$的理想。把$y = p$和$z = q$代入右端的元素$F$。生成元变为$0$，因此$F(p, q) = 0$。反之，模这个理想，可以用$p$替换$y$，用$q$替换$z$，所以对每个$F \in k[y, z]$，$F - F(p, q)$都在这个理想中。若$F(p, q) = 0$，则$F$也在其中。同样的证明适用于任意多个参数和坐标。

*尖点。* 对$p = t^2$和$q = t^3$，需要求$(y - t^2, z - t^3)$关于字典序$t > y > z$的 Gröbner 基。这相当于运行@fig:grob-buchberger，用$t$代替$x$。因此约化基为
$$ t^2 - y, \qquad ty - z, \qquad tz - y^2, \qquad y^3 - z^2 , $$
和$I_1 = (y^3 - z^2)$。凡是使$t$恒等于0的多项式，都是$y^3 - z^2$的倍式，这些多项式在点$(t^2, t^3)$处都取值为0。@fig:grob-elimination展示了其中的几何含义：忘掉$t$，就是把空间曲线$(t, t^2, t^3)$投影到平面上。这里，这些点充满了这条曲线。$y^3 - z^2$的非零零点$(a, b)$满足$a \ne 0$时，来自$t = b/a$，因为$t^2 = b^2/a^2 = a$且$t^3 = ab/a = b$。如果$a = 0$，那么$b = 0$，$t = 0$就给出了这个点。

::: figure fig:grob-elimination {fig=a7-grob-elimination width=0.65}
空间曲线的坐标为$(t, t^2, t^3)$，变量是$t, y, z$，其中$-1 \le t \le 1$。它在平行于$(y, z)$平面的墙上的影子是尖点$y^3 = z^2$。虚线沿$t$方向，把三个点与它们的影子连起来。
:::

## 解方程

消元法也能解只有有限多个解的方程组。取$\mathbb{Q}$上的$x^2 + y^2 = 5$和$xy = 2$。在字典序下，$x^2 + y^2 - 5$与$xy - 2$的 S-多项式为
$$ y(x^2 + y^2 - 5) - x(xy - 2) = 2x + y^3 - 5y . $$
利用它，算法止于约化基
$$ x + \tfrac{1}{2}y^3 - \tfrac{5}{2}y , \qquad y^4 - 5y^2 + 4 . $$ {#eq:grob-triangular}
第二个元素不含$x$，可分解为$(y^2 - 1)(y^2 - 4)$。因此$y \in \{1, -1, 2, -2\}$。第一个元素对每个$y$给出$x = (5y - y^3)/2$，即$2, -2, 1, -1$。像解线性方程组那样，逐个变量求解，就得到全部四个解。

## 投影

设$K$是含$k$的域。若$(a_1, \dots, a_n) \in K^n$是$I$的公共零点，则$(a_{l + 1}, \dots, a_n)$是$I_l$的公共零点。因此$I$的零点集的投影包含在$I_l$的零点集中。两者未必相等。当$I = (xy - 1)$∈$k[x, y]$时，集合$\{xy - 1\}$是 Gröbner 基，所以由@thm:grob-elimination得$I_1 = (0)$。但$I_1$的零点$y = 0$并不来自$I$的零点，因为$x \cdot 0 = 1$无解。

当$K = \overline{k}$时，不存在包含投影的、更小的$k$上方程的零点集。因为设$F \in k[x_{l + 1}, \dots, x_n]$在投影上为零，则$F$在$I$于$\overline{k}^n$中的零点集上为零。由适用于任意域的强 Nullstellensatz（@sec:nlst-strong），对某个$N \ge 1$，$F^N \in I$。因此$F^N \in I_l$，且$F$在$I_l$的整个零点集上为零。

::: check chk:grob-elimination
1. 在$k[x, y]$中计算$I = (xy - 1, y^2 - 1)$的$I_1$，并由此求出$I$的全部零点。
2. 从$x = t + 1$、$y = t^2$中消去$t$，先手算，再用字典序 Gröbner 基。
3. 设$I = (x^2 - y)$∈$\mathbb{R}[x, y]$。求$I_1$，并求$I$的实零点在$y$轴上的投影。
:::
