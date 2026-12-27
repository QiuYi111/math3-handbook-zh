---
title: 弗罗贝尼乌斯自同构
---

在A4中，我们已经见过特征为$p$的环同态——弗罗贝尼乌斯映射$\operatorname{Fr}(a) = a^p$。在有限域上，它不止于此：它是一个自同构，而且它的各次幂给出了全部自同构。

## 自同构群是循环群

::: definition def:ffld-frobenius (弗罗贝尼乌斯自同构)
设$q = p^n$。$\mathbb{F}_q$的**弗罗贝尼乌斯自同构**是映射$\operatorname{Fr} : \mathbb{F}_q \to \mathbb{F}_q$，即$\operatorname{Fr}(a) = a^p$。
:::

::: lean def:ffld-frobenius
:::

这个名称马上就有了依据。$\operatorname{Fr}$是环同态，依据是@prop:idom-frobenius-hom。它是单射，因为域的同态都是单射（@prop:fext-hom-injective）。有限集到自身的单射一定是满射。由费马小定理，它固定$\mathbb{F}_p$中的每个元素。所以$\operatorname{Fr}$属于$\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)$。这也是有限域都是完美域的原因（@thm:sepn-perfect-fields）。

::: theorem thm:ffld-galois-cyclic (有限域的自同构)
设$q = p^n$。群$\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)$是阶为$n$的循环群，由$\operatorname{Fr}$生成。更一般地，若$m$整除$n$，则$\operatorname{Aut}(\mathbb{F}_{p^n}/\mathbb{F}_{p^m})$是阶为$n/m$的循环群，由$\operatorname{Fr}^m$生成。
:::

::: proof
幂$\operatorname{Fr}^k$是映射$a \mapsto a^{p^k}$。由@prop:ffld-roots-xq, $\operatorname{Fr}^n(a) = a^{p^n} = a$对所有$a$成立，因此$\operatorname{Fr}^n$是恒等映射。如果$\operatorname{Fr}^k$对某个$0 < k < n$是恒等映射，那么所有$p^n$元素都是$x^{p^k} - x$至多有$p^k$个根。所以$\operatorname{Fr}$的阶恰好为$n$.

另一方面，$\mathbb{F}_q$是$x^q - x$的分裂域，其根互不相同。由@thm:splf-aut-bound得$\lvert\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)\rvert \leq [\mathbb{F}_q : \mathbb{F}_p] = n$。$n$次幂的$\operatorname{Fr}$填满该群。

对于第二个命题，一个自同构固定$\mathbb{F}_{p^m}$当且仅当它在所有$a \in \mathbb{F}_{p^m}$上与$\operatorname{Fr}^k$关于$a^{p^k} = a$相等，即与$m \mid k$相等。最后一步成立，因为$\operatorname{Fr}$在$\mathbb{F}_{p^m}$上的阶为$m$，这是将第一个命题应用于$\mathbb{F}_{p^m}$所得的结果。$\operatorname{Fr}$的幂次中满足$m \mid k$的部分构成由$\operatorname{Fr}^m$生成的子群，其阶为$n/m$。
:::

::: lean thm:ffld-galois-cyclic
:::

所以 $\lvert\operatorname{Aut}(\mathbb{F}_q/\mathbb{F}_p)\rvert = [\mathbb{F}_q : \mathbb{F}_p]$，且由 @prop:sepn-aut-equality可知扩张 $\mathbb{F}_q/\mathbb{F}_p$是正规且可分的。我们也可以直接看出这一点：$\mathbb{F}_q$是一个分裂域，且 $\mathbb{F}_p$是完美域。第六章会将这样的扩张称为伽罗瓦扩张，本定理说明其伽罗瓦群是 $\mathbb{Z}/n\mathbb{Z}$。

::: example ex:ffld-frob-f9 (弗罗贝尼乌斯映射就是九元域上的共轭)
在$\mathbb{F}_9 = \mathbb{F}_3[i]$中，映射$\operatorname{Fr}(a + bi) = (a + bi)^3 = a^3 + b^3i^3 = a - bi$，因为$a^3 = a$，$b^3 = b$，还有$i^3 = -i$。所以$\operatorname{Fr}$就是复共轭，它的不动域是$\mathbb{F}_3$。群$\operatorname{Aut}(\mathbb{F}_9/\mathbb{F}_3)$有两个元素，即恒等映射和共轭，这与$\operatorname{Aut}(\mathbb{C}/\mathbb{R})$相同。
:::

## 共轭

一个元素的共轭是其最小多项式的其他根。在有限域上，它们是该元素在$\operatorname{Fr}$的幂作用下的像。

::: proposition prop:ffld-conjugates (共轭与弗罗贝尼乌斯映射) {lean="none: the proof is long and is left to a later pass"}
设$a \in \mathbb{F}_{p^n}$，并设$d$是使$a^{p^k} = a$成立的最小$k \geq 1$。那么：

1. 元素$a, a^p, a^{p^2}, \dots, a^{p^{d-1}}$互不相同；
2. $a$在$\mathbb{F}_p$上的最小多项式是$g = (x - a)(x - a^p)\cdots(x - a^{p^{d-1}})$，次数为$d$；
3. $\mathbb{F}_p(a) = \mathbb{F}_{p^d}$，且$d$整除$n$。
:::

::: proof
1. 若对某些$0 \leq i < j < d$，有$a^{p^i} = a^{p^j}$，则利用$\operatorname{Fr}^n = \mathrm{id}$应用$\operatorname{Fr}^{n - i}$。这得到$a = a^{p^{j-i}}$，其中$0 < j - i < d$，与$d$的选取矛盾。
2. $\operatorname{Fr}$循环置换$g$的$d$个根，因为$\operatorname{Fr}(a^{p^{d-1}}) = a^{p^d} = a$。所以对$g$的每个系数作用$\operatorname{Fr}$，得到的仍是同样这些因式的乘积，只是顺序不同，结果还是$g$。被$\operatorname{Fr}$固定的系数是$x^p - x$的根，所以属于$\mathbb{F}_p$。因此$g \in \mathbb{F}_p[x]$且$g(a) = 0$，从而$a$的最小多项式$m$整除$g$。反过来，每个$a^{p^i}$都是$m$的根，因为$m(a^{p^i}) = \operatorname{Fr}^i(m(a)) = 0$。所以$m$含有$g$的全部$d$个互不相同的根，故$m = g$。
3. 由@thm:fext-degree-minpoly，$[\mathbb{F}_p(a) : \mathbb{F}_p] = \deg g = d$。所以$\mathbb{F}_p(a)$有$p^d$个元素，由@thm:ffld-subfields，$d$整除$n$。
:::

这个命题解释了@ex:splf-kronecker-f2。在$\mathbb{F}_2$上，若$\beta$是不可约三次多项式$x^3 + x + 1$的一个根，则它的共轭元是$\beta^2$和$\beta^4$。在有限域上，添入不可约多项式的一个根，就添入了它的全部根。

::: example ex:ffld-orbits-f16 (弗罗贝尼乌斯在十六元域上的轨道)
在$\mathbb{F}_{16}$的@ex:ffld-f16中，$\operatorname{Fr}(\alpha^k) = \alpha^{2k}$，其中指数对15取模。这些轨道通过把指数加倍得到：
$$ \{0\},\ \{1\},\ \{\alpha^5, \alpha^{10}\},\ \{\alpha, \alpha^2, \alpha^4, \alpha^8\},\ \{\alpha^3, \alpha^6, \alpha^{12}, \alpha^9\},\ \{\alpha^7, \alpha^{14}, \alpha^{13}, \alpha^{11}\} . $$
由@prop:ffld-conjugates可知，它们关于$\mathbb{F}_2$的极小多项式为$x$、$x + 1$、$x^2 + x + 1$、$x^4 + x + 1$、$x^4 + x^3 + x^2 + x + 1$和$x^4 + x^3 + 1$。对于$\alpha^3$的轨道：它的阶为5，因此它是$(x^5 - 1)/(x - 1)$的根。对于$\alpha^7 = \alpha^{-8}$的轨道：$x^4 + x + 1$的根的逆元是反转多项式的根$x^4 + x^3 + 1$。@fig:ffld-frobenius画出了这六个循环。
:::

::: figure fig:ffld-frobenius {fig=a5-ffld-frobenius width=0.95}
Frobenius 自同构 $a \mapsto a^2$把$\mathbb{F}_{16}$的十六个元素看成排列，用$\alpha$的指数来书写。它有两个不动点0和1，一个长度为2的循环，以及三个长度为4的循环。前三个循环共同构成子域$\mathbb{F}_4$。每个循环都是$\mathbb{F}_2$上一个不可约多项式的根的集合。
:::

每个轨道的长度都整除4，长度为1或2的轨道构成$\mathbb{F}_4$。长度为2的轨道是$\mathbb{F}_4 \setminus \mathbb{F}_2$，而$\operatorname{Fr}^2$固定它的每个元素。这与@thm:ffld-galois-cyclic一致：$\operatorname{Fr}^2$生成$\operatorname{Aut}(\mathbb{F}_{16}/\mathbb{F}_4)$，其阶为2。

::: check chk:ffld-frobenius
1. 求 $\operatorname{Fr}$ 在 $\mathbb{F}_8$ 上对 @ex:ffld-f8 的轨道，以及每个元素关于 $\mathbb{F}_2$ 的最小多项式。
2. 在$\mathbb{F}_9$中，哪些元素被$\operatorname{Fr}$固定？$1 + i$在$\mathbb{F}_3$上的极小多项式是什么？
3. $\operatorname{Fr}$在$\mathbb{F}_{3^{4}}$上的阶是多少？$\operatorname{Fr}^2$的不变域是什么？
:::
