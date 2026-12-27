---
title: 答案与解法
---

## 自我检测

::: answer chk:grp-symmetries
1. 四个：恒等、绕中心转半圈，以及关于两条过对边中点的轴的反射。转四分之一圈和关于对角线的反射不能把矩形映到自身。
2. $sr$把位置1处的角送到位置4，把位置2处的角送到位置3。它是关于水平轴的反射，在图中是$r^3 s$。
3. 是的。绕字母Z的中心转半圈，Z会映到自身。Z没有反射轴。
:::

::: answer chk:grp-axioms
1. 是的。表中有三行$1 \cdot 1 = 1$、$1 \cdot (-1) = -1$和$(-1) \cdot 1 = -1$、$(-1)(-1) = 1$。恒等元是$1$，每个元素都是自己的逆元。
2. 逆：$0$没有逆元，因为对每个$x$都有$0 \cdot x = 0 \neq 1$。封闭性、结合律和恒等元$1$都成立。
3. 从左边乘以$a^{-1}$，从右边乘以$b^{-1}$：$x = a^{-1} c b^{-1}$。由于群不必是阿贝尔群，因数的顺序是有意义的。
:::

::: answer chk:grp-examples
1. $U(12) = \{1, 5, 7, 11\}$。因为$5^2 = 25$、$7^2 = 49$和$11^2 = 121$模12都同余于$1$，所以每个元素都是它自身的逆元。
2. 不是。两个行列式为$2$的矩阵的乘积，其行列式为$4$（@thm:det-product），所以这个集合不封闭。它也不含单位矩阵。
3. 全都是，因为$1^4 = (-1)^4 = i^4 = (-i)^4 = 1$。它们构成一个群：两个四次单位根的乘积仍是四次单位根，$1$在集合中，逆元分别是$1, -1, -i, i$。
:::

::: answer chk:grp-dihedral
1. 由@eq:grp-dihedral-products，$r^3 s \cdot r^2 = r^{3-2} s = rs$。
2. $r^2$的逆是$r^4$，因为$r^2 r^4 = r^6 = e$。元素$r^2 s$是反射，所以它等于其逆：$(r^2 s)(r^2 s) = r^0 = e$。
3. $e$和$r^2$。旋转$r^a$与$s$可交换，当且仅当$r^a s = s r^a = r^{-a} s$，也就是当$2a \equiv 0 \pmod 4$。反射$r^a s$与$r$不可交换，因为$r \cdot r^a s = r^{a+1} s$和$r^a s \cdot r = r^{a-1} s$。
:::

::: answer chk:grp-permutations
1. 从右到左：$1 \mapsto 1 \mapsto 2$，$2 \mapsto 2 \mapsto 3$，$3 \mapsto 4 \mapsto 4$，$4 \mapsto 3 \mapsto 1$。所以$(1\ 2\ 3)(3\ 4) = (1\ 2\ 3\ 4)$。
2. 每个循环都反向：$(1\ 5\ 3)(2\ 4)$。
3. 程序先做$(1\ 2)$，再做$(2\ 3)$，这是我们的$(2\ 3)(1\ 2)$。它发送$1 \mapsto 2 \mapsto 3$、$3 \mapsto 3 \mapsto 2$和$2 \mapsto 1 \mapsto 1$，所以它是$(1\ 3\ 2)$。
:::

::: answer chk:grp-order
1. $3$的阶是$10/\gcd(10, 3) = 10$，$4$的阶是$10/\gcd(10, 4) = 5$。
2. $\operatorname{lcm}(4, 2) = 4$.
3. $g^4$的阶是$10/\gcd(10, 4) = 5$，$g^5$的阶是$10/\gcd(10, 5) = 2$。
:::

::: answer chk:grp-isomorphic
1. $0 \mapsto e$和$1 \mapsto s$。规则$1 + 1 = 0$对应到$s s = e$。
2. 是的，$3$的幂模7依次是$3, 2, 6, 4, 5, 1$，所以$3$的阶是6。映射$k \mapsto 3^k \bmod 7$是从$\mathbb{Z}/6$到$U(7)$的同构。
3. 都不对。$\mathbb{Z}/8$和$U(15)$是阿贝尔群，而$D_4$不是（@prop:grp-isomorphism-invariants）。
:::

## 练习题

::: solution exr:grp-fill-tables
1. $a$这一行是模3的列表$a, a + 1, a + 2$。逆元是$0 \mapsto 0$、$1 \mapsto 2$、$2 \mapsto 1$。
2. 它们模10的乘积分别是$3 \cdot 3 = 9$、$3 \cdot 7 = 1$、$3 \cdot 9 = 7$、$7 \cdot 7 = 9$、$7 \cdot 9 = 3$、$9 \cdot 9 = 1$，并且$1$乘以任何数都等于这个数。逆元分别是$1 \mapsto 1$、$3 \mapsto 7$、$7 \mapsto 3$、$9 \mapsto 9$。
3. 积分别是 $i^2 = (-i)^2 = -1$、$i(-i) = 1$、$(-1)^2 = 1$、$(-1)i = -i$ 和 $(-1)(-i) = i$。逆元分别是 $1 \mapsto 1$、$-1 \mapsto -1$、$i \mapsto -i$、$-i \mapsto i$。
:::

::: solution exr:grp-test-axioms
1. 不是群：减法不满足结合律，因为$(1 - 2) - 3 = -4$，而$1 - (2 - 3) = 2$。
2. 这是一个群，单位元是$1$，逆元是$1/x$。
3. 不是群：$1 + 1 = 2$，结果不是奇数，因此这个集合不封闭。
4. 不是群：$0$和$2$都没有逆元，因为$0 \cdot x$和$2 \cdot x$模4都是偶数。
5. 这是一个群。注意$a * b = (1 + a)(1 + b) - 1$。若$a \neq -1$且$b \neq -1$，则$(1 + a)(1 + b) \neq 0$，所以集合是封闭的。映射$a \mapsto 1 + a$把$*$变成非零实数的乘积，所以$*$满足结合律，$0$是单位元，$a$的逆元是$1/(1 + a) - 1 = -a/(1 + a)$。
:::

::: solution exr:grp-orders-small
1. 由@prop:grp-order-of-power可知，$k$的阶为$8/\gcd(8, k)$：$0$的阶为1，$4$的阶为2，$2$和$6$的阶为4，$1, 3, 5, 7$的阶为8。
2. $1$的阶是1，$9$的阶是2。$3$的幂是$3, 9, 7, 1$，$7$的幂是$7, 9, 3, 1$，所以它们的阶都是4。$3$的幂给出全部$U(10)$。
:::

::: solution exr:grp-permutation-products
$\sigma\tau = (1\ 2\ 4\ 3)$：$1 \mapsto 1 \mapsto 2$，$2 \mapsto 4 \mapsto 4$，$4 \mapsto 2 \mapsto 3$，$3 \mapsto 3 \mapsto 1$。同样可得$\tau\sigma = (1\ 4\ 2\ 3)$，所以$\sigma\tau \neq \tau\sigma$。接着$\sigma^{-1} = (1\ 3\ 2)$和$(\sigma\tau)^{-1} = (1\ 3\ 4\ 2)$。最后$\tau^{-1}\sigma^{-1} = (2\ 4)(1\ 3\ 2)$对应$1 \mapsto 3 \mapsto 3$、$3 \mapsto 2 \mapsto 4$、$4 \mapsto 4 \mapsto 2$和$2 \mapsto 1 \mapsto 1$，这正是$(1\ 3\ 4\ 2)$。
:::

::: solution exr:grp-roots-of-unity
1. $\zeta^0 = 1$, $\zeta = \tfrac12 + \tfrac{\sqrt3}{2} i$, $\zeta^2 = -\tfrac12 + \tfrac{\sqrt3}{2} i$, $\zeta^3 = -1$, $\zeta^4 = -\tfrac12 - \tfrac{\sqrt3}{2} i$, $\zeta^5 = \tfrac12 - \tfrac{\sqrt3}{2} i$.
2. $\zeta$的阶是6，所以$\zeta^k$的阶是$6/\gcd(6, k)$：$\zeta$和$\zeta^5$的阶是6，$\zeta^2$和$\zeta^4$的阶是3，$\zeta^3$的阶是2，$1$的阶是1。
3. 乘积是$\zeta^2 \zeta^2 = \zeta^4$、$\zeta^2 \zeta^4 = \zeta^6 = 1$和$\zeta^4 \zeta^4 = \zeta^8 = \zeta^2$，所以集合是封闭的。它包含$1$，且$\zeta^2$和$\zeta^4$互为逆元。$\mathbb{C}$中结合律成立。
:::

::: solution exr:grp-table-d4
第$x$行与第$y$列的交点处是$xy$。

| | $e$ | $r$ | $r^2$ | $r^3$ | $s$ | $rs$ | $r^2 s$ | $r^3 s$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $e$ | $e$ | $r$ | $r^2$ | $r^3$ | $s$ | $rs$ | $r^2 s$ | $r^3 s$ |
| $r$ | $r$ | $r^2$ | $r^3$ | $e$ | $rs$ | $r^2 s$ | $r^3 s$ | $s$ |
| $r^2$ | $r^2$ | $r^3$ | $e$ | $r$ | $r^2 s$ | $r^3 s$ | $s$ | $rs$ |
| $r^3$ | $r^3$ | $e$ | $r$ | $r^2$ | $r^3 s$ | $s$ | $rs$ | $r^2 s$ |
| $s$ | $s$ | $r^3 s$ | $r^2 s$ | $rs$ | $e$ | $r^3$ | $r^2$ | $r$ |
| $rs$ | $rs$ | $s$ | $r^3 s$ | $r^2 s$ | $r$ | $e$ | $r^3$ | $r^2$ |
| $r^2 s$ | $r^2 s$ | $rs$ | $s$ | $r^3 s$ | $r^2$ | $r$ | $e$ | $r^3$ |
| $r^3 s$ | $r^3 s$ | $r^2 s$ | $rs$ | $s$ | $r^3$ | $r^2$ | $r$ | $e$ |

这个恒等变换的阶为 1，$r$和$r^3$的阶为 4，$r^2$以及四个反射的阶为 2。
:::

::: solution exr:grp-order-of-power
1. 由@prop:grp-order-of-power：$g^4$的阶为$18/2 = 9$，$g^6$的阶为$18/6 = 3$，$g^9$的阶为$18/9 = 2$，$g^{10}$的阶为$18/2 = 9$。
2. 由@prop:grp-exponent-laws得$(g^{-1})^n = (g^n)^{-1}$，而它等于$e$当且仅当$g^n = e$。所以相同的指数$n$对$g$和$g^{-1}$都成立，最小的也相同。
3. $(hgh^{-1})^n = h g^n h^{-1}$，因为内部的因子$h^{-1} h$相消。并且$h g^n h^{-1} = e$当且仅当$g^n = h^{-1} e h = e$。
:::

::: solution exr:grp-exponent-two
每个元素都等于自己的逆元，所以由@prop:grp-inverse-of-product得$ab = (ab)^{-1} = b^{-1} a^{-1} = ba$。克莱因四元群$V_4$是一个例子。
:::

::: solution exr:grp-square-of-product
如果$G$是阿贝尔群，那么$(ab)^2 = abab = aabb = a^2 b^2$。反过来，如果$abab = aabb$，在左边消去$a$、在右边消去$b$（@prop:grp-cancellation）。这就得到$ba = ab$。
:::

::: solution exr:grp-units-isomorphic
1. $3$在$U(10)$（@exr:grp-orders-small）中的阶为4。因此$k \mapsto 3^k \bmod 10$是从$\mathbb{Z}/4$到$U(10)$的双射，并且$3^{a+b} = 3^a 3^b$。
2. 在两个群中，除了$1$之外的每个元素阶都是2，两个不同的非$1$元素的乘积是第三个元素。因此，将$1$映射到$1$的任意双射都是同构，例如$1 \mapsto 1$、$3 \mapsto 5$、$5 \mapsto 7$、$7 \mapsto 11$。验证一个乘积：$3 \cdot 5 = 15 = 7$模8，以及$5 \cdot 7 = 35 = 11$模12。
3. $\mathbb{Z}/8$有一个阶为8的元素。在$U(16)$中，元素$7, 9, 15$的阶为2，元素$3, 5, 11, 13$的阶为4：例如$3^2 = 9$和$3^4 = 81 = 1$。所以$U(16)$没有阶为8的元素（@prop:grp-isomorphism-invariants）。
:::

::: solution exr:grp-dihedral-reflections
1. 由@eq:grp-dihedral-products得$(r^k s)(r^k s) = r^{k-k} = e$，并且$r^k s \neq e$。
2. 这是@eq:grp-dihedral-products的最后一条法则。它由$s r^b s = r^{-b}$推出，只需把$srs = r^{-1}$应用$b$次。
3. $(rs)s = r$，所以$r$是两个反射的乘积。那么每个$r^k$和每个$r^k s$也是两个反射的乘积。
:::

::: solution exr:grp-closure-compute
1. 程序找出24个元素，也就是$S_4$的全部元素。其中有1个阶为1，9个阶为2，8个阶为3，6个阶为4。
2. 程序找出8个元素：1个阶为1，5个阶为2，2个阶为4。置换$(1\ 3)$是关于经过位置2和4的对角线的正方形反射，所以这个群是$D_4$。
3. 程序找出12个元素：1个阶为1，3个阶为2，8个阶为3。第二章还会以四面体的旋转群的形式遇到这个群。

一个简短的 Go 程序：

```text
r := perm.MustParse("(1 2 3 4)", 4)
t := perm.MustParse("(1 2)", 4)
g := cayley.Closure(perm.Identity(4), []perm.Perm{r, t}, perm.Mul, perm.Perm.Key)
fmt.Println(g.Order(), g.OrderProfile())
```
:::

::: solution exr:grp-cancellation-group
1. 在$G$中固定$a$。映射$x \mapsto xa$由右消去律是单射，又因为$G$是有限集，所以它是满射。同样，$x \mapsto ax$也是满射。选取$e$使$ae = a$成立。对任意$b$，可写成$b = ya$；于是$be = yae = ya = b$，所以$e$是右单位元。再看$ee = e$，又有$b(eb) = (be)b = bb$，所以由左消去律得$eb = b$。至于逆元，选取$c$使$bc = e$成立。于是$(cb)c = c(bc) = c = ec$，由右消去律得$cb = e$。
2. 正整数在加法下满足结合律，也有左右消去律，但没有单位元。整数$n \geq 0$有单位元$0$，但$1$没有逆元。
:::

::: solution exr:grp-cube-rotations
1. 一个旋转可以将一个给定的面放到六个面中的任意一个上，然后围绕该面的轴线以四种方式转动它。这些$6 \cdot 4 = 24$个位置都不同，且每一个都来自一次旋转。
2. 面：3 条轴，每条轴分别旋转$90$度和$270$度（6 个 4 阶旋转）以及$180$度（3 个 2 阶旋转）。顶点：4 条轴，每条轴分别旋转$120$度和$240$度（8 个 3 阶旋转）。棱：6 条轴，每条轴旋转$180$度（6 个 2 阶旋转）。再加上恒等变换，共$1 + 6 + 3 + 8 + 6 = 24$个。
3. 立方体有 1 个阶为 1、9 个阶为 2、8 个阶为 3 和 6 个阶为 4 的元素，和 $S_4$的数目相同。@prop:grp-isomorphism-invariants的不变量也一致。这并不能证明这两个群同构。事实上它们是同构的：每个旋转都置换立方体的四条长对角线，这个映射是同构，此处不予证明。
:::

::: solution exr:grp-bracketings
1. 在$a_1 a_2 \cdots a_n$的一种加括号方式中，最后一次乘积把因子分成$a_1 \cdots a_k$和$a_{k+1} \cdots a_n$，其中某个$k$满足$1 \leq k \leq n - 1$。这两部分可以分别以$b_k$和$b_{n-k}$种方式加括号。
2. $b_3 = 2$，$b_4 = 5$，所以$b_5 = 5 + 2 + 2 + 5 = 14$，$b_6 = 14 + 5 + 4 + 5 + 14 = 42$。这些是卡塔兰数。
:::

::: solution exr:grp-gl2-f2
1. 第一列可以是三个非零向量中的任意一个。第二列不能是第一列的倍数，因此它是位于$\{0, \text{first column}\}$之外的$4 - 2 = 2$个向量。这样得到$3 \cdot 2 = 6$个可逆矩阵。它们是
$$ \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} . $$
2. 可逆的$A$把非零向量一对一地映射到非零向量，因此它置换三个非零向量。把这个置换记作$\varphi(A)$。由于$(AB)v = A(Bv)$，所以$\varphi(AB) = \varphi(A)\varphi(B)$。如果$\varphi(A)$是单位元，那么$A$固定$(1, 0)$和$(0, 1)$，所以$A = I$。因此$\varphi$是一对一的。两个群都只有六个元素，所以$\varphi$是双射，也是同构。
:::

::: solution exr:grp-cayley-1854
1. 假设$g$的阶为3，设$h$是第四个元素。则$gh$不是$e$、$g$、$g^2$或$h$：这些情况会得到$h = g^2$、$h = e$、$h = g$或$g = e$。这是不可能的。因此，除$e$外，每个元素的阶为2或4。若有一个元素的阶为4，则其幂会填满$G$和$G \cong \mathbb{Z}/4$。否则，对所有$g$有$g^2 = e$。对于两个不同于$e$的元素$a \neq b$，$ab$不是$e$、$a$或$b$，所以它是第三个元素。这是$V_4$的表。
2. 若$g$的阶为5，且$h$是第六个元素，则$gh$是$h$或$g$的幂，但两者皆不可能。若$g$的阶为4，其余两个元素为$h$和$k$，则$gh = k$和$g^2 h$不是$g$的幂，也不是$h$，也不是$k = gh$。因此阶数为1、2、3或6。若除$e$外所有元素的阶均为2，则$G$是阿贝尔群（由@exr:grp-exponent-two可知）。对于$a \neq b$不同于$e$的情况，集合$\{e, a, b, ab\}$是封闭的，而对于$c$在集合之外的情况，$\{c, ca, cb, cab\}$将产生四个新元素。这样总共会有8个元素，过多。
3. 如果$G$有一个阶为6的元素，则$G \cong \mathbb{Z}/6$。否则取$a$阶为3的元素和$b \notin \{e, a, a^2\}$。由消去法可知，$b$、$ab$和$a^2 b$互不相同，且不是$a$的幂，因此它们是其余三个元素。现在$b^2$不是$b$、$ab$或$a^2 b$，否则$b$将是$a$的幂。若$b^2 = a$或$b^2 = a^2$，则$b$的阶为6。所以$b^2 = e$。同样地，$ba$是$ab$或$a^2 b$。若$ba = ab$，则$ab$的阶为6。若$ba = a^2 b$，则表与$S_3$相同，只是将$a = (1\ 2\ 3)$和$b = (1\ 2)$互换，因为$(1\ 2)(1\ 2\ 3) = (1\ 3\ 2)(1\ 2)$。凯利在[@cayley1854]中列出了阶为6的两个表。
:::
