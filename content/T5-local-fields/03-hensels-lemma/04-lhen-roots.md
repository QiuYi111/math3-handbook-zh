---
title: 根
---

对于根而言，我们有T2的更强形式，其中导数可以位于$\mathfrak{m}$。它在每一个完备域上成立，证明相同。

::: proposition prop:lhen-newton (牛顿法) {lean="none: Mathlib has the statement only for the p-adic integers"}
设$K$为完备的，$f \in \mathcal{O}[x]$与$a \in \mathcal{O}$满足
$$ \lvert f(a) \rvert < \lvert f'(a) \rvert^2 . $$ {#eq:lhen-newton}
则$f(x)$恰有一个根$\xi \in \mathcal{O}$，满足$\lvert \xi - a \rvert < \lvert f'(a) \rvert$。它满足$\lvert \xi - a \rvert = \lvert f(a)/f'(a) \rvert$和$\lvert f'(\xi) \rvert = \lvert f'(a) \rvert$。令$t = \lvert f(a) \rvert/\lvert f'(a) \rvert^2$。序列$a_0 = a$，$a_{n + 1} = a_n - f(a_n)/f'(a_n)$有定义，且$\lvert \xi - a_n \rvert \leq \lvert f'(a) \rvert\,t^{2^n}$。
:::

::: proof
@thm:padl-hensel的证明用到关于$\mathbb{Z}_p$的三个事实：强三角不等式、完备性，以及展开式
$$ f(x + h) = f(x) + f'(x)h + g h^2 , \qquad g \in \mathcal{O} \text{ for } x, h \in \mathcal{O} . $$ {#eq:lhen-taylor}
这三个事实对$\mathcal{O}$都成立。展开式来自二项式定理，且不会除以$2$。所以该证明可以逐字照搬。
:::

若$\bar a$是$\bar f$的单根，则$\lvert f'(a) \rvert = 1$且$\lvert f(a) \rvert < 1$。所以$k$中的一个单根恰好提升为$\mathcal{O}$中的一个根。条件@eq:lhen-newton依赖于$a$，而一个更好的$a$可以在第一个不满足时满足它。

::: example ex:lhen-newton-cubic (用牛顿法求三次方程的根)
对于$P(x) = x^3 + x^2 - 2x + 8$在$\mathbb{Z}_2$上，我们有$P'(x) = 3x^2 + 2x - 2$。

| $a$ | $P(a)$ | $P'(a)$ | $t$ | 根，模$256$ | $\lvert \xi - a \rvert$ |
| --- | --- | --- | --- | --- | --- |
| $0$ | $8$ | $-2$ | $\frac12$ | $44$ | $\frac14$ |
| $1$ | $8$ | $3$ | $\frac18$ | $169$ | $\frac18$ |
| $2$ | $16$ | $14$ | $\frac14$ | $42$ | $\frac18$ |

所以三个根都存在，且$0$和$2$足以区分两个偶根。起点$a = 4$有$P(4) = 80$和$P'(4) = 54$，因此$t = \frac14$，并再次给出根$44$。起点$a = 6$给出根$42$。@fig:lhen-newton给出正确数字的个数。
:::

::: figure fig:lhen-newton {fig=t5-lhen-newton width=0.95}
牛顿迭代对$P(x)$的正确数字个数$v_2(\xi - a_n)$，起点分别为$0$，$1$和$2$。圆点是精确值，空心标记是@prop:lhen-newton所保证的数字。从$1$起，方法优于保证值，因为@eq:lhen-taylor中$h^2$的系数在那里是偶数。
:::

## 单位根

::: proposition prop:lhen-roots-of-unity (阶与$p$互素的单位根) {lean="none: the proof needs Hensel's lemma over a general local field, which this library has not stated yet"}
设$K$是一个局部域，其剩余域有$q$个元素且特征为$p$。方程$x^{q - 1} = 1$在$K$中有$q - 1$个解，每个非零类模$\mathfrak{m}$对应一个解。这些解都是$K$中的单位根，其阶与$p$互素。
:::

::: proof
一个解的绝对值为$1$，因此它位于$\mathcal{O}$中。$f(x) = x^{q - 1} - 1$的约化具有$k^\times$的所有$q - 1$元素作为根。每个根都是单根，因为$f'(a) = (q - 1)a^{q - 2} \equiv -a^{q - 2}$是单位元。由@prop:lhen-newton可知，每个根恰好对应一个提升。

现在设$\zeta^n = 1$，其中$n$与$p$互素。元素$\zeta^{q - 1}$是$x^n - 1$的根，且模$\mathfrak{m}$下为$1$。元素$1$是约化相同的根。导数$nx^{n - 1}$在$1$处是单位，所以由@prop:lhen-newton中的唯一性，两个根相等。由此得到$\zeta^{q - 1} = 1$。
:::

所以$\mathbb{Q}_p$包含阶为$p - 1$的单位根，而$\mathbb{F}_q((t))$包含阶为$\mathbb{F}_q$的单位根。第四章用这些根构成一个数字系统，即Teichmüller代表元。该命题没有讨论阶为$p$的单位根。域$\mathbb{Q}_2$包含$-1$，且在特征$p$下不存在阶为$p$的元素，因为$x^p - 1 = (x - 1)^p$。

## 幂

::: proposition prop:lhen-powers (靠近$1$的元素是幂) {lean="none: this library has the statement only for the p-adic integers"}
设$K$是完备的，设$m \geq 1$是$K$中不是$0$的整数。若$\lvert u - 1 \rvert < \lvert m \rvert^2$，则存在唯一的$v \in K$满足$v^m = u$和$\lvert v - 1 \rvert < \lvert m \rvert$。它满足$\lvert v - 1 \rvert = \lvert u - 1 \rvert/\lvert m \rvert$。因此，对于非平凡的绝对值，$m$次幂群$K^{\times m}$在$K^\times$中是开集。
:::

::: proof
我们有$\lvert m \rvert \leq 1$，所以$u \in \mathcal{O}$。将@prop:lhen-newton应用于$f(x) = x^m - u$和$a = 1$，取$f(1) = 1 - u$和$f'(1) = m$。若$y = z^m \neq 0$，则所有满足$\lvert u - 1 \rvert < \lvert m \rvert^2$的$yu$所成的圆盘只包含$m$次幂。
:::

如果$p$不能整除$m$，则$\lvert m \rvert = 1$成立，且$1 + \mathfrak{m}$中的每一个元素都是$m$次幂。@fig:lhen-powers展示了$p$整除$m$的两种情形。如果$K$的特征整除$m$，该命题可能不成立。在$\mathbb{F}_p((t))$中，$p$次幂是$t^p$中的各项序列，若$p$不能整除$n$，则$1 + t^n$不是$p$次幂。

::: figure fig:lhen-powers {fig=t5-lhen-powers width=0.95}
$\mathbb{Z}_2$模$16$的单位，以及$\mathbb{Z}_3$模$27$的单位。表格中填满的单元格是$\mathbb{Z}_2$中的平方数和$\mathbb{Z}_3$中的立方数。粗线框表示$\lvert u - 1 \rvert < \lvert 2 \rvert_2^2$和$\lvert u - 1 \rvert < \lvert 3 \rvert_3^2$中的圆盘，其中@prop:lhen-powers有根。
:::

::: example ex:lhen-fourth-power (17 是 $\mathbb{Q}_2$ 中的一个四次方数)
这里 $\lvert 17 - 1 \rvert_2 = \frac1{16} = \lvert 4 \rvert_2^2$，所以 @prop:lhen-powers与 $m = 4$不适用。两步即可成立。对于 $m = 2$，条件是 $\lvert u - 1 \rvert_2 < \frac14$。因此 $17 = w^2$与 $\lvert w - 1 \rvert_2 = \frac1{16} : \frac12 = \frac18$。这又小于 $\frac14$，所以 $w = v^2$和 $17 = v^4$。其中一个这样的 $v$是 $45$模 $64$。数 $5$在 $\mathbb{Q}_2$中不是平方数，因为奇数的平方是 $1$模 $8$。它有 $\lvert 5 - 1 \rvert_2 = \frac14 = \lvert 2 \rvert_2^2$，所以命题中的严格不等式无法减弱。
:::

::: check chk:lhen-roots
1. 对于哪些初始值$a = 0, 1, 2, 3$，$f(x) = x^2 - x + 4$在$\mathbb{Z}_2$上满足@eq:lhen-newton？它们对模$4$的根是什么？
2. 在$t^2 + 1$处完备化的域，$\mathbb{F}_3(t)$中包含多少个阶与$p$互素的单位根？
3. 设$K$是一个局部域，其剩余域为$\mathbb{F}_4$。$1 + \mathfrak{m}$中的每一个元素都是立方数吗？每一个单位都是立方数吗？
:::
