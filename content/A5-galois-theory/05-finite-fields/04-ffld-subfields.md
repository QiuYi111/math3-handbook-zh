---
title: 子域
---

$\mathbb{F}_4$和$\mathbb{F}_8$都包含$\mathbb{F}_2$。$\mathbb{F}_{16}$包含$\mathbb{F}_4$吗？包含$\mathbb{F}_8$吗？这由次数决定，答案非常简单。

## 有限域的子域

::: theorem thm:ffld-subfields (有限域的子域)
设$p$为质数，$n \geq 1$。

1. 如果$E$是$\mathbb{F}_{p^n}$的子域，则$E$有$p^m$个元素，其中$m$整除$n$。
2. 对于每个能整除$n$的$m$，域$\mathbb{F}_{p^n}$恰好有一个含$p^m$个元素的子域，即
$$ \{a \in \mathbb{F}_{p^n} : a^{p^m} = a\} . $$
:::

::: proof
1. $E$包含素域$\mathbb{F}_p$，且$E$是有限的，因此$E$有$p^m$个元素，其特征为$m = [E : \mathbb{F}_p]$。根据塔法则，$n = [\mathbb{F}_{p^n} : E] \cdot m$，所以$m$整除$n$（@cor:fext-degree-divides）。
2. 设$m$整除$n$，即$n = mk$。则$p^m - 1$整除$p^n - 1 = (p^m)^k - 1$，商为$s = 1 + p^m + \dots + p^{m(k-1)}$。在恒等式$y^s - 1 = (y - 1)(1 + y + \dots + y^{s-1})$中取$y = x^{p^m - 1}$，可知多项式$x^{p^m - 1} - 1$整除$x^{(p^m - 1)s} - 1 = x^{p^n - 1} - 1$。所以$x^{p^m} - x$整除$x^{p^n} - x$。

由@prop:ffld-roots-xq可知，$x^{p^n} - x$在$\mathbb{F}_{p^n}$上分裂，且根互不相同。因此它的因式$x^{p^m} - x$在$\mathbb{F}_{p^n}$中有$p^m$个互不相同的根。如同@thm:ffld-existence的证明一样，这些根构成一个含$p^m$个元素的子域$E$。

为了说明唯一性，设$E'$是含$p^m$个元素的任意子域。对$E'$应用@prop:ffld-roots-xq，则$E'$中每个元素都是$x^{p^m} - x$的根，因此$E' \subseteq E$。两者的元素个数都是$p^m$，所以$E' = E$。
:::

::: lean thm:ffld-subfields
:::

所以$\mathbb{F}_{16}$包含$\mathbb{F}_2$和$\mathbb{F}_4$，不包含$\mathbb{F}_8$，因为3不能整除4。在@ex:ffld-f16中，子域$\mathbb{F}_4$是方程$a^4 = a$的解集：这些解是$0$以及阶整除3的元素，即$1$、$\alpha^5 = \alpha^2 + \alpha$和$\alpha^{10} = \alpha^2 + \alpha + 1$。你可以验证$\alpha^5$是$x^2 + x + 1$的根，这正是$\mathbb{F}_4 \setminus \mathbb{F}_2$中的元素应当满足的。

在阶为$p^n - 1$的循环群$\mathbb{F}_{p^n}^\times$中，子域$\mathbb{F}_{p^m}$给出阶为$p^m - 1$的唯一子群。若$\alpha$生成$\mathbb{F}_{p^n}^\times$，则$\alpha^{(p^n - 1)/(p^m - 1)}$生成$\mathbb{F}_{p^m}^\times$。对$\mathbb{F}_4 \subset \mathbb{F}_{16}$，指数为$15/3 = 5$。

## 形状相同的两个格

该定理把$\mathbb{F}_{p^n}$的子域与$n$的因数一一对应。这种对应保持包含关系：$\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^{m'}}$包含于$\mathbb{F}_{p^n}$当且仅当$m$整除$m'$。所以子域格的形状与$n$的因数格相同（@fig:ffld-lattices）。

::: figure fig:ffld-lattices {fig=a5-ffld-lattices width=0.95}
左图：$\mathbb{F}_{2^{12}}$的六个子域，从底部的$\mathbb{F}_2$到顶部的$\mathbb{F}_{4096}$，两个域之间有包含关系且中间没有别的域时，就连一条线。右图：12的因数1、2、3、4、6、12，每一对整除关系中间没有别的因数时，就连一条线。两个图形状相同。
:::

在格中，$\mathbb{F}_{p^a}$与$\mathbb{F}_{p^b}$在$\mathbb{F}_{p^n}$中的交集是$\mathbb{F}_{p^{\gcd(a, b)}}$，包含两者的最小子域是$\mathbb{F}_{p^{\operatorname{lcm}(a, b)}}$。因此$\mathbb{F}_{16} \cap \mathbb{F}_{64} = \mathbb{F}_4$包含于$\mathbb{F}_{2^{12}}$，$\mathbb{F}_8$与$\mathbb{F}_{16}$的复合域是整个$\mathbb{F}_{2^{12}}$。

第六章将在子域旁边再画一幅图：自同构群的子群。对$\mathbb{F}_{p^n}$，这个群是阶为$n$的循环群（@sec:ffld-frobenius）。阶为$n$的循环群的子群也与$n$的因数对应，但上下颠倒。

## 映射的幂的不动点

子域$\mathbb{F}_{p^m}$是映射$a \mapsto a^{p^m}$的不动点集合。不动点集合对每一个$m$都有定义，不仅限于$n$的除数。

::: example ex:ffld-fixed-points (4096元域中映射 a ↦ a^(2^m) 的不动点)
在$\mathbb{F}_{2^{12}}$中，$a^{2^5} = a$的解就是$x^{32} - x$落在该域中的根。它们是同态$\operatorname{Fr}^5$的不动点，因此构成一个子域$E$。$\operatorname{Fr}^5$和$\operatorname{Fr}^{12}$在$E$上都是恒等映射，且$1 = 5 \cdot 5 - 2 \cdot 12$。所以$\operatorname{Fr} = (\operatorname{Fr}^5)^5 \circ (\operatorname{Fr}^{12})^{-2}$在$E$上也是恒等映射。因此$E = \mathbb{F}_2$，只有$0$和$1$满足$a^{32} = a$。一般地，$a^{2^m} = a$在$\mathbb{F}_{2^{12}}$中的解构成$\mathbb{F}_{2^{\gcd(m, 12)}}$。程序包`gf`统计了$m = 1, 2, 3, 4, 5, 6, 8$和$12$的解的个数。
:::

::: check chk:ffld-subfields
1. 列出$\mathbb{F}_{3^{6}}$的所有子域，并画出它们的格。
2. 在$\mathbb{F}_{2^{12}}$中，$\mathbb{F}_8 \cap \mathbb{F}_{64}$是什么？$\mathbb{F}_4$与$\mathbb{F}_8$的复合域又是什么？
3. 在@ex:ffld-f16的$\mathbb{F}_{16}$中，证明$\alpha^{10}$是$x^2 + x + 1$的另一个根。
:::
