---
title: 判别式
---

二次式$ax^2 + bx + c$的判别式为$b^2 - 4ac$，如S15所述（@def:qf-discriminant）。若$\alpha_1, \alpha_2$是它的根，则$\alpha_1 + \alpha_2 = -b/a$且$\alpha_1\alpha_2 = c/a$，所以
$$ a^2(\alpha_1 - \alpha_2)^2 = a^2\big((\alpha_1 + \alpha_2)^2 - 4\alpha_1\alpha_2\big) = b^2 - 4ac . $$
判别式是根之差的平方，再经缩放以消去分母。同样的想法对任何次数都适用。

::: definition def:cgal-discriminant (多项式的判别式)
设$K$是域，$f = a\prod_{i=1}^n (x - \alpha_i) \in K[x]$是次数$n \geq 1$的多项式，其根$\alpha_i$在某个分裂域中。令
$$ \delta = \prod_{1 \leq i < j \leq n} (\alpha_i - \alpha_j) . $$
多项式的**判别式**$f$为$\Delta(f) = a^{2n-2}\delta^2$。当$f$明确时，我们将其写作$\Delta$。
:::

::: lean def:cgal-discriminant
:::

判别式为 0 当且仅当有两个根重合，即当$f$不可分时。根的置换至多改变$\delta$的符号，所以$\delta^2$是根的对称多项式。由@cor:splf-symmetric-roots，它是$f/a$的系数的多项式，因此$\Delta(f)$属于$K$。因子$a^{2n-2}$使$\Delta(f)$成为以$f$的系数为变量的整系数多项式。对$n = 2$，由上面的计算得到$b^2 - 4ac$。

## 计算判别式

根值通常未知，因此我们需要一个关于系数的公式。导数可以提供这样的公式。

::: proposition prop:cgal-cubic-formula (导数的判别式)
设$f = a\prod_{i=1}^n (x - \alpha_i)$，其中$n \geq 2$。则
$$ \Delta(f) = (-1)^{n(n-1)/2}\, a^{n-2} \prod_{i=1}^n f'(\alpha_i) = (-1)^{n(n-1)/2}\, \frac{\operatorname{Res}(f, f')}{a} . $$
对三次多项式$x^3 + px + q$，这给出$\Delta = -4p^3 - 27q^2$。对$ax^3 + bx^2 + cx + d$，它给出
$$ \Delta = b^2c^2 - 4ac^3 - 4b^3d - 27a^2d^2 + 18abcd . $$
:::

::: proof
由乘积法则，$f'(\alpha_i) = a\prod_{j \neq i}(\alpha_i - \alpha_j)$。所以$\prod_i f'(\alpha_i) = a^n \prod_{i \neq j}(\alpha_i - \alpha_j)$，这是对有序对的乘积。每个无序对$\{i, j\}$与$i < j$给出两个因子$(\alpha_i - \alpha_j)(\alpha_j - \alpha_i) = -(\alpha_i - \alpha_j)^2$。这样的对共有$n(n-1)/2$个，所以
$$ \prod_i f'(\alpha_i) = (-1)^{n(n-1)/2} a^n \delta^2 , $$
再乘以$a^{n-2}$，就得到第一个公式。由@def:splf-resultant，有$\operatorname{Res}(f, f') = a^{n-1}\prod_i f'(\alpha_i)$，因为$f'$在特征 0 下次数为$n - 1$。由此得到第二个公式。

对于$x^3 + px + q$、@thm:kumm-cubic的第二部分，计算了$\delta^2 = -4p^3 - 27q^2$。对于一般的三次方程，除以$a$，并代入$x = y - b/(3a)$。平移不会改变根的差，结果得到$y^3 + py + q$，其中包含$p = (3ac - b^2)/(3a^2)$和$q = (2b^3 - 9abc + 27a^2d)/(27a^3)$。然后$\Delta = a^4(-4p^3 - 27q^2)$，展开后得到该公式。
:::

::: lean prop:cgal-cubic-formula
:::

结果是萨尔维斯特矩阵的行列式（@exr:splf-sylvester），因此第二个公式通过精确运算计算$\Delta$，而无需求根。该软件包`galoisgroup`正是如此实现的，使用了第2章软件包`symmetric`中的函数`Resultant`。

::: algorithm alg:cgal-discriminant (判别式来自结果式)
1. 输入一个首一的$f \in \mathbb{Z}[x]$，次数为$n \geq 2$
2. $r \gets \operatorname{Res}(f, f')$，通过萨维尔矩阵
3. 如果$n(n-1)/2$是奇数，$r \gets -r$
4. 返回 $r$
:::

```go file=examples/A5/galoisgroup/galoisgroup.go region=discriminant
n := f.Deg()
r := symmetric.Resultant(toRat(f), toRat(Derivative(f))) // prod f'(a_i)
if (n*(n-1)/2)%2 == 1 {
    r.Neg(r) // the sign (-1)^(n(n-1)/2)
}
```

::: example ex:cgal-cubic-discriminants (六个三次曲线)
公式$-4p^3 - 27q^2$给出：

| $f$ | $p$ | $q$ | $\Delta(f)$ |
| --- | --- | --- | --- |
| $x^3 - 3x + 1$ | $-3$ | $1$ | $108 - 27 = 81 = 9^2$ |
| $x^3 - 2$ | $0$ | $-2$ | $-108$ |
| $x^3 - 7x + 7$ | $-7$ | $7$ | $1372 - 1323 = 49 = 7^2$ |
| $x^3 - x - 1$ | $-1$ | $-1$ | $4 - 27 = -23$ |
| $x^3 + x + 1$ | $1$ | $1$ | $-4 - 27 = -31$ |

对于$x^3 + x^2 - 2x - 1$，结合$a = b = 1$、$c = -2$和$d = -1$，通用公式得到$4 + 32 + 4 - 27 + 36 = 49$。
:::

## 判别式的符号

在$\mathbb{R}$上，$\Delta$的符号反映实根的个数。设$f \in \mathbb{R}[x]$的根互异，其中有$s$对非实的复共轭根。在$\delta^2$中，一个因子$(\alpha_i - \alpha_j)^2$的两个根都是实根，因此是正的。一对共轭根$\beta, \overline\beta$给出$(\beta - \overline\beta)^2 = (2i\operatorname{Im}\beta)^2 < 0$。其余因子成共轭对，例如对实根$\gamma$来说，因子为$(\gamma - \beta)^2$和$(\gamma - \overline\beta)^2$，每一对共轭因子的乘积都是正的。所以$\Delta$的符号为$(-1)^s$。

实系数三次方程有$s = 0$个或$s = 1$个实根。所以$x^3 + px + q$在$-4p^3 - 27q^2 > 0$时有三个实根，当它为负时只有一个实根。曲线$4p^3 + 27q^2 = 0$在$(p, q)$平面上是一个尖点，它把这两种情况分开（@fig:cgal-discriminant）。

::: figure fig:cgal-discriminant {fig=a5-cgal-discriminant width=0.8}
三次方程$x^3 + px + q$的$\Delta = -4p^3 - 27q^2$的符号。阴影尖点内部，$\Delta > 0$，有三个实根；尖点外部，$\Delta < 0$，有一个实根。在曲线上有两个根重合。这些点是本章的四个三次方程。$q$轴按$p$轴的一半比例绘制。
:::

## 判别式与交错群

$\delta$的符号比实根的个数包含更多信息。将一个可分$f \in K[x]$的根依次编号为$\alpha_1, \dots, \alpha_n$，使得每个$\sigma \in G = \operatorname{Gal}(f)$都是$\{1, \dots, n\}$的排列，且满足$\sigma(\alpha_i) = \alpha_{\sigma(i)}$。

::: theorem thm:cgal-discriminant-square (判别式决定交错群)
设$K$的特征为0，设$f \in K[x]$是次数为$n \geq 2$的可分多项式，其分裂域为$L$、Galois 群为$G \leq S_n$。则：

1. 对每个$\sigma \in G$都有$\sigma(\delta) = \operatorname{sgn}(\sigma)\,\delta$；
2. $G \subseteq A_n$当且仅当$\Delta(f)$是$K$中的平方元；
3. $G \cap A_n$的不动域是$K(\delta) = K(\sqrt{\Delta(f)})$。
:::

::: proof
1. 将$\sigma$应用于乘积：$\sigma(\delta) = \prod_{i < j}(\alpha_{\sigma(i)} - \alpha_{\sigma(j)})$。每一对无序根在其中恰好出现一次，当$\sigma(i) < \sigma(j)$时以$\delta$的顺序出现，当$\sigma(i) > \sigma(j)$时以相反顺序出现。第二种情况是列表$\sigma(1), \dots, \sigma(n)$的逆序，因而引入一个因子$-1$。所以$\sigma(\delta) = (-1)^{N(\sigma)}\delta$，其中$N(\sigma)$是逆序数，且这等于$\operatorname{sgn}(\sigma)\,\delta$乘以@def:permutation-sign。
2. 根互异，所以$\delta \neq 0$，且在特征0下$\delta \neq -\delta$。由第1部分，$\sigma$固定$\delta$当且仅当$\sigma$是偶置换。$G$的不动域是$K$（@thm:ftgt-galois-equiv），所以$\delta \in K$当且仅当$G \subseteq A_n$。因为$a \in K^\times$，$\Delta = a^{2n-2}\delta^2$在$K$中是平方元当且仅当$\delta^2$也是，而$\delta^2$在$L$中的平方根是$\pm\delta$。所以$\Delta$在$K$中是平方元当且仅当$\delta \in K$。
3. 由第1部分，固定$\delta$的$G$的子群是$G \cap A_n$。由基本定理（@thm:ftgt-fundamental），它的不动域是域$K(\delta)$，且$K(\delta) = K(a^{n-1}\delta) = K(\sqrt\Delta)$。
:::

::: lean thm:cgal-discriminant-square
:::

所以子群$G \cap A_n$在$G$中的指数为1或2，其不变域为$K$或二次域$K(\sqrt\Delta)$。对于@ex:cgal-cubic-discriminants中的三次方程，$x^3 - 3x + 1$群包含于$A_3$，而$x^3 - 2$群不包含。@sec:cgal-cubics完成了这两类情况。

该定理在特征$p \neq 2$下也成立，证明相同；但在特征2下不成立，此时$\delta = -\delta$。

::: check chk:cgal-discriminant
1. 计算$x^3 - 4x + 1$的判别式，并说明它有多少个实数根。
2. 由根$\pm i$和$b^2 - 4ac$计算$\Delta(x^2 + 1)$。
3. 设 $f = x^4 - 2$。在不求根的情况下，用@prop:cgal-cubic-formula证明$\Delta(f) = -2048$。（使用$f'(\alpha) = 4\alpha^3$，所以$\prod f'(\alpha_i) = 4^4(\prod\alpha_i)^3$。）$\operatorname{Gal}(f)$包含于$A_4$中吗？
:::
