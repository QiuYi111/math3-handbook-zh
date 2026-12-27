---
title: 拉格朗日定理
---

子群$H$的陪集把有限群切成大小相同$|H|$的若干块，就像用等大的砖砌成的墙（@fig:cos-lagrange-bricks）。数一数砖块，就得到群论中第一个真正有力的定理。它说明了子群可以有什么样的阶，并用几行就证明了F1中的费马定理和欧拉定理。

::: figure fig:cos-lagrange-bricks {fig=a3-cos-lagrange-bricks width=0.9}
群 $\mathbb{Z}/12$作为陪集的墙。对于 $H = \langle 4 \rangle$，有四行三列；对于 $H = \langle 3 \rangle$，有三行四列。在两种情况下 $12 = [G : H] \cdot |H|$。
:::

::: theorem thm:cos-lagrange (拉格朗日定理)
设$G$为有限群，$H$是$G$的子群，则
$$ |G| = [G : H] \cdot |H| . $$ {#eq:cos-lagrange}
特别地，$H$的阶和$H$的指数都整除$G$的阶。
:::

::: proof
由@prop:cos-cosets-partition可知，$H$的左陪集将$G$划分，且共有$[G : H]$个。由@prop:cos-coset-size知，每个陪集有$|H|$个元素。将各部分的大小相加得$|G| = [G : H] \cdot |H|$。
:::

一个阶为12的群没有阶为5、7、8、9、10或11的子群。在$D_4$中，@fig:cos-opening的子群的阶为1、2、4和8，都是8的约数。该定理并未说明每个约数都对应一个子群；@sec:cos-converse表明这可能不成立。

## 元素的阶

::: corollary cor:cos-order-divides (一个元素的阶整除群的阶。)
设$G$为有限群且$g \in G$。则$\operatorname{ord}(g)$整除$|G|$，且$g^{|G|} = e$。
:::

::: proof
由@prop:cos-cyclic-order可知，子群$\langle g \rangle$有$\operatorname{ord}(g)$个元素，且由@thm:cos-lagrange知，此数目整除$|G|$。写出$|G| = m \operatorname{ord}(g)$。然后$g^{|G|} = (g^{\operatorname{ord}(g)})^m = e$。
:::

::: example ex:cos-orders-s4 ($S_4$中各元素的阶)
$S_4$的24个元素的阶分别为1（一个元素）、2（九个）、3（八个）和4（六个），如@exr:grp-closure-compute所示。所有阶都整除24。没有元素的阶为6、8、12或24，尽管这些阶也整除24。因此$S_4$不是循环群，而推论给出的条件是必要而非充分的。
:::

::: corollary cor:cos-prime-order (素数阶群)
阶为素数$p$的群$G$是循环群，而且除$e$以外的每个元素都能生成它。所以$G \cong \mathbb{Z}/p$。
:::

::: proof
设 $g \neq e$。$\langle g \rangle$的阶整除$p$，且不为1，因此是$p$，且$\langle g \rangle = G$。阶为$p$的循环群同构于$\mathbb{Z}/p$，由@sec:cos-cyclic可知。
:::

所以，在同构意义下，阶为2的群有一个，阶为3的群有一个，阶为5的群有一个，阶为7的群有一个。加上凯利发现的两个阶为4的群和两个阶为6的群（@exr:grp-cayley-1854），就列出了阶小于8的所有群。第12章接着讨论到阶为15。

## 费马与欧拉

模$n$的单位构成阶为$\varphi(n)$的群$U(n)$。在这个群中，拉格朗日定理就是F1中的欧拉定理（@prop:euler-theorem）。

::: corollary cor:cos-euler (欧拉定理)
若$\gcd(a, n) = 1$，则$a^{\varphi(n)} \equiv 1 \pmod{n}$。特别地，若$p$是不整除$a$的素数，则$a^{p-1} \equiv 1 \pmod{p}$。
:::

::: proof
$a$所在的类属于$U(n)$，这是一个阶为$\varphi(n)$的群。由@cor:cos-order-divides可知，它的$\varphi(n)$次幂是单位类$1$。当$p$为素数时，$\varphi(p) = p - 1$，由此得到费马小定理（@thm:fermat-little）。
:::

F1通过用两种方式展开所有单位的乘积，证明了这些定理。群论证明把这一计算隐藏在陪集划分之中。$a$模$n$的阶，即满足$a^k \equiv 1$的最小$k \ge 1$，整除$\varphi(n)$。例如$2$模$11$的阶为$10$，是$\varphi(11) = 10$的约数；而$3$的阶为$5$，因为$3^5 = 243 = 22 \cdot 11 + 1$。

::: check chk:cos-lagrange
1. 一个阶为20的群能否有阶为8的元素？能否有阶为10的子群？
2. 使用@cor:cos-euler求$7^{100}$模15。
3. 一个群的阶是35，且满足$g^5 \neq e$和$g^7 \neq e$。$g$的阶是多少？
:::
