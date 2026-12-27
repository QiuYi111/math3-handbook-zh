---
title: 具有二阶点的弱莫德利定理
---

对$\mathbb{Q}$上的每条椭圆曲线$E$，$E(\mathbb{Q})/2E(\mathbb{Q})$的有限性是**弱莫德尔定理**。本节在$E$有；一个有理阶为 2 的点时证明该定理。所用的工具是$E$与另一条曲线之间的一对映射，每个映射都把乘以 2 的工作量减半。

## 曲线及其伙伴

设$T = (x_T, 0)$是模型@eq:mord-integral上的二阶有理点。平移$x \mapsto x + x_T$将$T$移到$(0, 0)$，且保持整数系数，因为$x_T$是首一整数三次多项式$f$的有理根，因而为整数。所以可假设$E$是
$$ y^2 = x^3 + ax^2 + bx , \qquad b(a^2 - 4b) \neq 0 , $$ {#eq:mord-two-torsion}
具有 $T = (0, 0)$。其判别式为 $\Delta = 16b^2(a^2 - 4b)$。伴侣曲线是
$$ \bar{E} : \ y^2 = x^3 + \bar{a}x^2 + \bar{b}x , \qquad \bar{a} = -2a , \quad \bar{b} = a^2 - 4b . $$
它具有相同的形状，带有$\bar{T} = (0, 0)$和$\bar{a}^2 - 4\bar{b} = 16b$。所以$\bar{b}(\bar{a}^2 - 4\bar{b}) \neq 0$，而$\bar{E}$是一条椭圆曲线。

::: proposition prop:mord-two-isogeny (2-同构及其对偶)
设$K$为特征不同于2的域，设$E$和$\bar{E}$如上所述，且满足$a, b \in K$。由$\phi(O) = \phi(T) = \bar{O}$、$\psi(\bar{O}) = \psi(\bar{T}) = O$定义$\phi : E(K) \to \bar{E}(K)$和$\psi : \bar{E}(K) \to E(K)$，其余情况见下文。
$$ \phi(x, y) = \Bigl(\frac{y^2}{x^2}, \frac{y(x^2 - b)}{x^2}\Bigr) , \qquad \psi(\bar{x}, \bar{y}) = \Bigl(\frac{\bar{y}^2}{4\bar{x}^2}, \frac{\bar{y}(\bar{x}^2 - \bar{b})}{8\bar{x}^2}\Bigr) . $$
然后：

（a）$\phi$和$\psi$是群的同态；

（b）$\psi \circ \phi$是$E(K)$上的乘以2运算，且$\phi \circ \psi$是$\bar{E}(K)$上的乘以2运算；

（c）$\ker \phi = \{O, T\}$和$\ker \psi = \{\bar{O}, \bar{T}\}$。
:::

::: proof
唯一的仿射点满足$x = 0$是$T$，因此这些公式是合理的。代入$\bar{x} = y^2/x^2 = x + a + b/x$。然后
$$ (\bar{x} - a)^2 - 4b = \Bigl(x - \frac{b}{x}\Bigr)^2 = \frac{(x^2 - b)^2}{x^2} , $$
并且 $\bar{x}^3 + \bar{a}\bar{x}^2 + \bar{b}\bar{x} = \bar{x}((\bar{x} - a)^2 - 4b) = y^2(x^2 - b)^2/x^4$。这是 $\bar{y}^2$，所以 $\phi(P)$在 $\bar{E}$上。

*第(c)部分.* 一个仿射点$P \neq T$对应一个仿射点，因此$\ker \phi = \{O, T\}$。同样的结论也适用于$\psi$。

*（a）部分中关于$\phi$的证明。* 由@exr:glaw-collinear-sum可知，只需证明当$\phi(P_1) + \phi(P_2) + \phi(P_3) = \bar{O}$成立时，$P_1$、$P_2$、$P_3$是同一直线上的三个点（计重数）。共有三种情况。

(i) 过$O$的直线。它们给出$P + (-P) + O$和$O + O + O$。映射$\phi$是奇的，因为$y$中的$\bar{x}$是偶的，而$\bar{y}$是奇的。所以$\phi(-P) = -\phi(P)$。

(ii) 直线 $y = \lambda x$ 与 $T$。另外两个点满足 $x^2 + (a - \lambda^2)x + b = 0$，因此 $x_1x_2 = b$，且两者都有 $\bar{x} = \lambda^2$。由于 $\bar{y} = (y/x)(x - b/x) = \lambda(x_1 - x_2)$ 在第一个点处成立，故 $\phi(P_2) = -\phi(P_1)$。

(iii) 直线 $y = \lambda x + \nu$ 与 $\nu \neq 0$。$x_i$ 是根。
$$ x^3 + (a - \lambda^2)x^2 + (b - 2\lambda\nu)x - \nu^2 , $$
所以 $x_1x_2x_3 = \nu^2 \neq 0$。代入 $u_i = y_i/x_i = \lambda + \nu/x_i$。将 $x = \nu/(u - \lambda)$ 代入后表明 $u_i$ 是方程的根。
$$ g(u) = \nu u^3 - (b + \lambda\nu)u^2 + (2b\lambda - a\nu)u + (a\lambda\nu - b\lambda^2 - \nu^2) . $$
现在 $\phi(P_i) = (u_i^2, u_i(x_i - b/x_i))$。将 $\bar{\lambda} = (\lambda\nu - b)/\nu$ 和 $\bar{\nu} = (\nu^2 - a\lambda\nu + b\lambda^2)/\nu$ 相加。利用 $g(u_i) = 0$，可得计算结果 $u_i(x_i - b/x_i) = \bar{\lambda}u_i^2 + \bar{\nu}$。因此，三点 $\phi(P_i)$ 共线于直线 $\bar{y} = \bar{\lambda}\bar{x} + \bar{\nu}$。它们的 $\bar{x}$ 是方程 $G(\bar{x}) = \bar{x}^3 + \bar{a}\bar{x}^2 + \bar{b}\bar{x} - (\bar{\lambda}\bar{x} + \bar{\nu})^2$ 的根（含重数），因为
$$ \nu^2\,G(u^2) = -g(u)\,g(-u) = \nu^2 \prod_i (u^2 - u_i^2) . $$
所以$\phi(P_i)$是位于$\bar{E}$上的一条直线上的三个点，它们的和是$\bar{O}$。

*第（a）部分对应$\psi$。* 将该构造应用于$\bar{E}$。它给出一个映射到$y^2 = x^3 + 4ax^2 + 16bx$，且可接受的变化$(x, y) \mapsto (x/4, y/8)$将这条曲线变为$E$。复合映射是$\psi$，是若干同态的复合。

*第（b）部分。* 在@eq:mord-two-torsion上加倍得到$x(2P) = (x^2 - b)^2/(4y^2)$，由切线公式可知。这些公式也给出$x(\psi(\phi(P))) = \bar{y}^2/(4\bar{x}^2) = (x^2 - b)^2/(4y^2)$。$y$坐标也一致：两者相等。
$$ \frac{(x^2 - b)(x^4 + 2ax^3 + 6bx^2 + 2abx + b^2)}{8y^3} $$
使用了$y^2 = x^3 + ax^2 + bx$之后，点$O$、$T$以及具有$y = 0$的点分别移至$O$两侧。对$\bar{E}$进行相同的计算得到$\phi \circ \psi = 2$。
:::

映射$\phi$是$E$的*2-同构*，而$\psi$是它的对偶。第五章利用它们计算秩，第九章将它们置于同构的一般理论之中（@fig:mord-isogeny）。

::: figure fig:mord-isogeny {fig=t4-mord-isogeny width=0.95}
从$E : y^2 = x^3 - x$到$\bar{E} : y^2 = x^3 + 4x$的2-同构$\phi$，及其逆同构$\psi$返回实点。点$P = (2, \sqrt{6})$映射到$\phi(P) = (\tfrac32, \tfrac54\sqrt{6})$，点$\psi$将其映射到$2P$，伴随$x = \tfrac{25}{24}$。映射$\phi$将$T = (0, 0)$送到$\bar{O}$，映射$\psi$将$\bar{T}$送到$O$。
:::

## 映射到平方类的函数

写$\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$表示非零有理数对平方的商群。每个类中恰好包含一个无平方因子整数，因此这些类是$\pm 1, \pm 2, \pm 3, \pm 5, \pm 6, \dots$。每个元素的阶为1或2。

::: proposition prop:mord-alpha-hom (映射 alpha)
设$E$为@eq:mord-two-torsion除以$\mathbb{Q}$，且设$\Gamma = E(\mathbb{Q})$和$\bar{\Gamma} = \bar{E}(\mathbb{Q})$。定义$\alpha : \Gamma \to \mathbb{Q}^\times/\mathbb{Q}^{\times 2}$如下：
$$ \alpha(O) = 1 , \qquad \alpha(T) = b , \qquad \alpha(x, y) = x \quad \text{for } x \neq 0 , $$
每一项取模平方。则$\alpha$是一个同态，其核是$\psi(\bar{\Gamma})$。
:::

::: proof
模平方类的阶为1或2，且$\alpha(-P) = \alpha(P)$。因此由@exr:glaw-collinear-sum可知，只需证明$\alpha(P_1)\alpha(P_2)\alpha(P_3) = 1$对一条直线上的三个点成立。过$O$的直线产生$P, -P, O$，其乘积为$x^2$，或产生$T, T, O$，其乘积为$b^2$。一条直线$y = \lambda x$与$E$再次相交于两点，其乘积为$x_1x_2 = b \neq 0$，故乘积为$b \cdot b$。一条直线$y = \lambda x + \nu$与$\nu \neq 0$不经过$T$，且$x_1x_2x_3 = \nu^2$。在所有情况下，乘积均为平方数。

对于核，$\psi(\bar{x}, \bar{y})$的第一个坐标是$(\bar{y}/2\bar{x})^2$，是一个平方数。它等于$T$当且仅当$\bar{y} = 0$和$\bar{x}^2 + \bar{a}\bar{x} + \bar{b} = 0$，其判别式为$16b$，因此此时$b$是一个平方数。反之，设$\alpha(P) = 1$。若$P = T$，则$b = w^2$和$\psi(a + 2w, 0) = T$。若$P = (x, y)$且$x = w^2$和$w \neq 0$，令
$$ \bar{x} = 2w^2 + a + \frac{2y}{w} , \qquad \bar{y} = 2w\bar{x} . $$
一个关于$y^2 = x^3 + ax^2 + bx$的计算表明$(\bar{x}, \bar{y})$位于$\bar{E}$和$\psi(\bar{x}, \bar{y}) = (x, y)$上。这里$\bar{x} \neq 0$，因为$\bar{x} = 0$将导致$a^2 = 4b$。
:::

对$\bar{E}$进行相同的构造可得$\bar{\alpha} : \bar{\Gamma} \to \mathbb{Q}^\times/\mathbb{Q}^{\times 2}$，其核为$\phi(\Gamma)$。

::: proposition prop:mord-alpha-image (alpha 的像)
在@prop:mord-alpha-hom中取$a, b \in \mathbb{Z}$。$\alpha(\Gamma)$中的每一个类，都可以写成$d$，其中$d$是整除$b$的平方自由整数，符号可正可负。因此$\alpha(\Gamma)$至多有$2^{k + 1}$个元素，其中$k$是整除$b$的素数个数。
:::

::: proof
对于$O$和$T$，这一结论成立。设$P = (x, y)$满足$x \neq 0$，并按@lem:mord-shape记$x = m/e^2$和$y = n/e^3$。$x$的类等于$m$的类，因此设$d$为$m$的无平方部分，且$m = dM^2$。将方程乘以$e^6$，得到
$$ n^2 = m(m^2 + ame^2 + be^4) . $$
设$p$是整除$d$但不整除$b$的素数。则$p$整除$m$的奇次幂且不整除$e$。因此$p$不整除$m^2 + ame^2 + be^4 \equiv be^4$模$p$。于是$p$在$n^2$中的指数为奇数，这是不可能的。所以$d$的每一个素因子都整除$b$。
:::

证明还说明了如何搜索像。对每个候选值$d$，取$m = dM^2$。于是方程变为
$$ N^2 = dM^4 + aM^2e^2 + \frac{b}{d}e^4 , $$ {#eq:mord-quartic}
以及满足$M \neq 0$和$e > 0$的整数解，便给出点$(dM^2/e^2, dMN/e^3)$，且$\alpha = d$。

::: algorithm alg:mord-alpha (通过搜索求 alpha 的像)
输入：整数$a$和$b$，满足$b(a^2 - 4b) \neq 0$，以及搜索上界$B$。
1. $\text{hit} \gets \{1, b\}$模平方，即$O$和$T$的类
2. 对$b$的每个无平方因子因数$d > 0$，以及每个符号$\pm d$：
3. 对$1 \leq M, e \leq B$：若@eq:mord-quartic有整数解$N$，就把$d$加入 hit
4. 返回 hit
:::

搜索漏掉的候选值仍可能在像中，只是对应的点超出了上界。第五章加入局部检验，可以证明某些候选值不在像中。

```go file=examples/T4/height/alpha.go region=alpha
// Image finds the classes d among the candidates that alpha hits, by the
// points O, T and a search for N^2 = d M^4 + a M^2 e^2 + (b/d) e^4 with
// 1 <= M, e <= bound, which gives the point (d M^2/e^2, d M N/e^3).
func Image(E *ellcurve.Curve[*big.Rat], bound int64) ([]int64, error) {
    a, b, err := TwoIsogenyForm(E)
    if err != nil {
        return nil, err
    }
    hit := []int64{1, Squarefree(big.NewRat(b, 1))}
    for _, d := range Candidates(b) {
        for M := int64(1); M <= bound && !slices.Contains(hit, d); M++ {
            for e := int64(1); e <= bound; e++ {
                N2 := d*M*M*M*M + a*M*M*e*e + (b/d)*e*e*e*e
                if N := isqrt(N2); N >= 0 && N*N == N2 {
                    hit = append(hit, d)
                    break
                }
            }
        }
    }
    slices.Sort(hit)
    return slices.Compact(hit), nil
}
```

## 弱定理与指数公式

::: theorem thm:mord-weak (带二阶点的弱莫德尔定理)
设$E$为@eq:mord-two-torsion，且$a, b \in \mathbb{Z}$。则$E(\mathbb{Q})/2E(\mathbb{Q})$有限，并且
$$ [\Gamma : 2\Gamma] \leq |\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})| . $$
:::

::: proof
由$\psi(\phi(P)) = 2P$，得$2\Gamma = \psi(\phi(\Gamma)) \subseteq \psi(\bar{\Gamma}) \subseteq \Gamma$，因此$[\Gamma : 2\Gamma] = [\Gamma : \psi(\bar{\Gamma})]\,[\psi(\bar{\Gamma}) : \psi(\phi(\Gamma))]$。根据@prop:mord-alpha-hom和同构定理，第一个因子是$|\alpha(\Gamma)|$。映射$\psi$把$\bar{\Gamma}$满射到$\psi(\bar{\Gamma})$，并把$\phi(\Gamma)$满射到$2\Gamma$，所以第二个因子至多为$[\bar{\Gamma} : \phi(\Gamma)] = |\bar{\alpha}(\bar{\Gamma})|$。由@prop:mord-alpha-image，两个像都有限。
:::

现在，$\mathbb{Q}$上任何带二阶有理点的曲线都满足莫德尔定理。把曲线化成@eq:mord-two-torsion的形式。由@prop:mord-finite-height和@thm:mord-height-lemmas，朴素高度具有@thm:mord-descent中的性质（a）到（c），而@thm:mord-weak给出（d）。

@thm:mord-weak的界少算了一个因子，精确计数能把它补回来。用$\Gamma[2]$表示满足$2P = O$的点$P$。

::: proposition prop:mord-index-formula (指数公式)
设$E$为@eq:mord-two-torsion，其中$a, b \in \mathbb{Z}$，秩为$r$。若$a^2 - 4b$是完全平方，则取$\varepsilon = 1$；否则取$\varepsilon = 2$。则
$$ [\Gamma : 2\Gamma] = \frac{|\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|}{\varepsilon} , \qquad 2^r = \frac{|\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|}{4} . $$
:::

::: proof
如同@thm:mord-weak的证明，有$[\Gamma : 2\Gamma] = |\alpha(\Gamma)|\,[\psi(\bar{\Gamma}) : \psi(\phi(\Gamma))]$。映射$\bar{\Gamma} \to \psi(\bar{\Gamma})/\psi(\phi(\Gamma))$是满射，其核为$\phi(\Gamma) + \{\bar{O}, \bar{T}\}$。因此，第二个因子是$|\bar{\alpha}(\bar{\Gamma})|$除以 1 或 2，取决于$\bar{T}$是否属于$\phi(\Gamma)$。又对$x^2 + ax + b$的有理根$x \neq 0$，有$\bar{T} = \phi(x, 0)$，这样的根存在当且仅当$a^2 - 4b$是完全平方。由此得到第一个公式。

对于第二个公式，写$\Gamma \cong \mathbb{Z}^r \times F$，其中$F$有限。则$\Gamma/2\Gamma \cong (\mathbb{Z}/2\mathbb{Z})^r \times F/2F$。在有限群$F$上，乘以 2 的核与余核大小相同，所以$|F/2F| = |\Gamma[2]|$。二阶点是$T$，以及$x^2 + ax + b$的根，所以$|\Gamma[2]| = 4/\varepsilon$。因此$2^r \cdot 4/\varepsilon = |\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|/\varepsilon$。
:::

::: example ex:mord-x3-minus-2x (一条秩为 1 的曲线)
取$y^2 = x^3 - 2x$，于是$a = 0$，$b = -2$。$\alpha$的候选值是$\pm 1$和$\pm 2$。四个值都出现：$\alpha(T) = -2$、$\alpha(-1, 1) = -1$和$\alpha(2, 2) = 2$。配对曲线是$\bar{E} : y^2 = x^3 + 8x$。对于$\bar{x} < 0$，值$\bar{x}(\bar{x}^2 + 8)$为负，不可能是$\bar{y}^2$，所以类$-1$和$-2$被漏掉。类$\bar{\alpha}(\bar{T}) = 8 = 2$被搜到。因此$|\alpha(\Gamma)| = 4$，$|\bar{\alpha}(\bar{\Gamma})| = 2$，$2^r = 4 \cdot 2/4 = 2$。秩为 1。
:::

这里$a^2 - 4b = 8$不是完全平方，所以$\varepsilon = 2$，$[\Gamma : 2\Gamma] = 8/2 = 4$。$\alpha$在$y^2 = x^3 - x$上的像见@fig:mord-alpha。

::: figure fig:mord-alpha {fig=t4-mord-alpha width=0.9}
$y^2 = x^3 - x$上的映射$\alpha$。四个有理点$O$、$(0, 0)$、$(1, 0)$和$(-1, 0)$分别映到类$1$和$-1$。候选类是$b = -1$的因数$\pm 1$的类；其他类，例如$\pm 2$和$\pm 3$，不可能被搜到。
:::

::: check chk:mord-weak
1. 计算$\phi(-1, 1)$在$y^2 = x^3 - 2x$上的值，并验证它位于$\bar{E}$上。
2. 当$b = 6$时，列出$\alpha$的候选值。
3. 在$y^2 = x^3 - 2x$上，为什么$\alpha(2, 2)\,\alpha(-1, 1) = \alpha(T)$？
:::
