---
title: 应用中的阿贝尔群
---

模7的每个单位都是3的幂：
$$ 3^1 = 3, \quad 3^2 = 2, \quad 3^3 = 6, \quad 3^4 = 4, \quad 3^5 = 5, \quad 3^6 = 1 \pmod 7 . $$
所以$U(7)$是6阶循环群。模8时，每个单位$u$都满足$u^2 = 1$，因为$1^2 = 1$、$3^2 = 9$、$5^2 = 25$和$7^2 = 49$模8都等于$1$。所以$U(8)$不是循环群，且$U(8) \cong \mathbb{Z}/2 \times \mathbb{Z}/2$。本节求出每个群$U(n)$的结构。主要工具是元素的最大阶。

## 指数

::: definition def:fab-exponent (指数)
有限群$G$的**指数**是最小的整数$m \geq 1$，使得对每个$g \in G$都有$g^m = e$。在加法记号下，条件是$mg = 0$。
:::

指数是各元素阶的最小公倍数，因为$g^m = e$当且仅当$g$的阶整除$m$（@prop:grp-order-divides）。由拉格朗日定理（@thm:cos-lagrange），每个元素的阶都整除$|G|$，所以指数整除$|G|$。$S_3$的指数是$\operatorname{lcm}(1, 2, 3) = 6 = |S_3|$，但$S_3$中没有6阶元素。对阿贝尔群，这种情况不会发生。

::: proposition prop:fab-exponent-element (指数就是一种阶)
设$G$是有限阿贝尔群，不变因子为$d_1 \mid \dots \mid d_t$。则$G$的指数是$d_t$，且$G$有阶为$d_t$的元素。所以$G$是循环群当且仅当它的指数等于$|G|$。
:::

::: proof
记$G = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$。每个$d_i$都整除$d_t$，所以对每个$g$都有$d_t g = 0$，且指数整除$d_t$。元素$(0, \dots, 0, 1)$的阶为$d_t$，所以指数为$d_t$。当群有一个阶为$|G|$的元素时，它就是循环群，也就是当$d_t = |G|$时。
:::

@exr:fab-exponent-element给出了第二种证明，不依赖结构定理。

## 域中的有限单位群

对素数$p$，群$U(p)$是域$\mathbb{Z}/p$的非零元素在乘法下的群。我们用域$F$上多项式的一个事实：系数在$F$中的$e \geq 1$次多项式，在$F$中至多有$e$个根。

::: proposition prop:fab-field-cyclic (域中的有限子群是循环群)
设$F$是一个域，设$H$是$F$的非零元在乘法下构成的群$F^\times$的有限子群，则$H$是循环群。特别地，对每个素数$p$，$U(p)$都是循环群。
:::

::: proof
这个群$H$是阿贝尔群。设$e$为其指数。每一个$h \in H$都满足$h^e = 1$，因此它是$x^e - 1$的一个根。这个多项式最多有$e$个根，所以$|H| \leq e$。由于$e$整除$|H|$，我们得到$e = |H|$，且$H$由@prop:fab-exponent-element可知是循环群。
:::

$U(p)$的一个生成元称为模$p$的*原根*。证明表明原根是存在的，但并没有找出一个原根。实际上，我们依次尝试$2, 3, \dots$：$a$是原根，当且仅当对每个整除$p - 1$的素数$q$，都有$a^{(p-1)/q} \neq 1$。对于$p = 7$，素数是$2$和$3$，而$3^3 = 6$和$3^2 = 2$，所以$3$是原根，正如开头所述。数$2$不是原根，因为$2^3 = 1$。

## 单位群

由@cor:sdp-units-crt，若$n = 2^a p_1^{a_1} \cdots p_k^{a_k}$且$p_i$是不同的奇素数，则
$$ U(n) \cong U(2^a) \times U(p_1^{a_1}) \times \dots \times U(p_k^{a_k}) . $$
所以只需对素数幂求出$U(p^k)$。群$U(p^k)$有$\varphi(p^k) = p^{k-1}(p - 1)$个元素（@def:euler-phi）。

::: proposition prop:fab-units-structure (模素数幂的单位群)
1. 若$p$是奇素数且$k \geq 1$，则$U(p^k)$是阶为$p^{k-1}(p - 1)$的循环群。
2. $U(2)$是平凡群，$U(4) \cong \mathbb{Z}/2$。对于$k \geq 3$，
   $$ U(2^k) = \langle -1 \rangle \times \langle 5 \rangle \cong \mathbb{Z}/2 \times \mathbb{Z}/2^{k-2} . $$
:::

第1部分的证明需要用到$1 + p$的阶。

::: lemma lem:fab-one-plus-p ($1 + p$的幂)
设$p$为奇素数。对每一个$j \geq 0$，
$$ (1 + p)^{p^j} \equiv 1 + p^{j+1} \pmod{p^{j+2}} . $$
:::

::: proof
当$j = 0$时，两边都是$1 + p$。假设$(1 + p)^{p^j} = 1 + p^{j+1} u$，其中$u \equiv 1 \pmod p$。用二项式定理，把两边都取$p$次幂：
$$ (1 + p^{j+1} u)^p = 1 + p \cdot p^{j+1} u + \binom{p}{2} p^{2j+2} u^2 + \dots + p^{p(j+1)} u^p . $$
因为$p$是奇数，$p$整除$\binom{p}{2} = p(p-1)/2$，所以第三项能被$p^{2j+3}$整除。后面的项都能被$p^{3j+3}$整除。两个指数都至少为$j + 3$。所以，在模$p^{j+3}$时，该幂等于$1 + p^{j+2} u$；在模$p^{j+3}$时，它等于$p^{j+2} u \equiv p^{j+2}$，因为$u \equiv 1 \pmod p$。
:::

::: proof
@prop:fab-units-structure的证明。第一部分。若$k = 1$，则为@prop:fab-field-cyclic。设$k \geq 2$。由@lem:fab-one-plus-p结合$j = k - 1$，得$(1 + p)^{p^{k-1}} \equiv 1 \pmod{p^k}$，并结合$j = k - 2$，得$(1 + p)^{p^{k-2}} \equiv 1 + p^{k-1} \not\equiv 1 \pmod{p^k}$。因此，$1 + p$在$U(p^k)$中的阶整除$p^{k-1}$，但不整除$p^{k-2}$。故为$p^{k-1}$。

设$g$为模$p$的原根，设$m$为$g$在$U(p^k)$中的阶。若$g^m \equiv 1 \pmod{p^k}$，则模$p$也成立，因此$p - 1$整除$m$。由@prop:grp-order-of-power知，$h = g^{m/(p-1)}$在$U(p^k)$中的阶为$p - 1$。元素$h$与$1 + p$的阶$p - 1$和$p^{k-1}$互素，且$U(p^k)$是阿贝尔群，故$h(1 + p)$的阶为$p^{k-1}(p - 1)$（@prop:sdp-order-lcm）。这等于$|U(p^k)|$，所以$U(p^k)$是循环群。

第二部分。$U(2) = \{1\}$，$U(4) = \{1, 3\}$。对于$k \geq 3$，@exr:fab-units-two表明$5$模$2^k$的阶是$2^{k-2}$。$5$的每个幂模4都等于$1$，而模$2^k$恰好有$2^{k-2}$个剩余类满足$1$模4。所以$\langle 5 \rangle$就是这些剩余类组成的集合。单位$-1$模4等于$3$，所以$\langle -1 \rangle \cap \langle 5 \rangle = \{1\}$。这两个子群的乘积有$2 \cdot 2^{k-2} = 2^{k-1} = |U(2^k)|$个元素，并且$U(2^k)$是阿贝尔群。由@thm:sdp-internal-direct，$U(2^k)$是它们的内部直积。
:::

::: corollary cor:fab-units-cyclic ($U(n)$何时是循环的？)
群$U(n)$是循环群，当且仅当$n$是$1$、$2$、$4$、$p^k$或$2p^k$，其中$p$是奇素数，且$k \geq 1$。
:::

::: proof
对这些$n$，由@prop:fab-units-structure知该群是循环群，因为$U(2p^k) \cong U(2) \times U(p^k) \cong U(p^k)$。循环群至多有一个阶为 2 的元素。如果$n$不在列表中，那么要么$8$整除$n$，要么$n = m_1 m_2$，其中$m_1, m_2 \geq 3$互素。在第一种情形中，$U(2^a)$（其中$a \geq 3$）是一个因子，并且它有三个阶为 2 的元素。在第二种情形中，$U(n) \cong U(m_1) \times U(m_2)$，且$-1$在每个因子中都是阶为 2 的元素，因为$m_i \geq 3$。如果$x$和$y$的阶都是 2，那么$(x, 1)$、$(1, y)$和$(x, y)$是乘积中三个阶为 2 的元素。在两种情形中，$U(n)$都不是循环群。
:::

@fig:fab-units把$U(n)$为循环群的那些数$n \leq 60$涂上阴影。随着$n$增大，这样的数越来越少，因为大多数大的$n$都是至少为3的两个互素因子的乘积。

::: figure fig:fab-units {fig=a3-fab-units width=0.8}
这些数字$n \leq 60$。当$U(n)$是循环群时，$n$的单元格被涂色，也就是说，当$n$是$1$、$2$、$4$、$p^k$或$2p^k$时，其中$p$是奇素数。
:::

::: example ex:fab-units (单位群)
1. $U(72) \cong U(8) \times U(9) \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \times \mathbb{Z}/6$。初等因子是$2, 2, 2, 3$，不变因子是$2, 2, 6$，指数是$6$。所以，对每个与72互素的$u$，有$u^6 \equiv 1 \pmod{72}$，这比欧拉定理$u^{24} \equiv 1$更强。
2. $U(100) \cong U(4) \times U(25) \cong \mathbb{Z}/2 \times \mathbb{Z}/20$，指数为20。因此，当$u$与10互质时，$u^{20} \equiv 1 \pmod{100}$成立，且$u^{20}$的最后两位数字是$01$。
3. $U(54) \cong U(2) \times U(27)$是阶为18的循环群。可以验证$5$生成它。
:::

欧拉定理（@prop:euler-theorem）指出$u^{\varphi(n)} \equiv 1 \pmod n$。这些例子表明，$U(n)$的指数通常远小于$\varphi(n)$，而且同样适用。$U(n)$的指数称为$n$的卡迈克尔函数。

::: check chk:fab-applications
1. 求$\mathbb{Z}/4 \times \mathbb{Z}/6 \times \mathbb{Z}/10$的指数，并给出一个具有该阶的元素。
2. 证明$2$是模 11 的一个原根。
3. 将$U(45)$和$U(50)$写成循环群的乘积，并判断其中哪个是循环群。
:::
