---
title: 由集合生成的子群与循环群
---

从群中的一个元素$g$出发，不断乘以它自身以及它的逆元。这些幂$g^n$构成一个子群，是包含$g$的最小子群。在$\mathbb{Z}/12$中，$4$的倍数给出$\{0, 4, 8\}$，$5$的倍数给出全部十二个类。本节构建包含任意给定集合的最小子群，并研究由一个元素生成的群。

## 由一个集合生成的子群

::: definition def:cos-generated (由一个集合生成的子群)
设$S$是群$G$的子集。**由$S$生成的子群**，记作$\langle S \rangle$，是$G$的所有包含$S$的子群的交集。当$\langle S \rangle = G$时，我们说$S$生成$G$，$S$的元素称为$G$的[生成元]{.idx}。当$S = \{g_1, \dots, g_k\}$时，我们记作$\langle g_1, \dots, g_k \rangle$。
:::

由@prop:cos-intersection可知，$\langle S \rangle$是一个子群。它包含$S$，并且包含在每一个包含$S$的子群之中，所以它是这样的最小子群。这个描述很简洁，但没有说明其中有哪些元素。下一条命题会说明。

::: proposition prop:cos-words (用生成元写成的词语)
子群$\langle S \rangle$就是所有乘积$s_1^{\epsilon_1} s_2^{\epsilon_2} \cdots s_k^{\epsilon_k}$的集合，其中$k \ge 0$，每个$s_i$都属于$S$，且每个$\epsilon_i$等于$1$或$-1$。当$k = 0$时是空乘积，等于$e$。
:::

::: proof
设$W$为这些乘积的集合，称为$S$中的[词语]{.idx}。每个包含$S$的子群都包含$S$中各元素的逆元以及这些元素的全部乘积，所以包含$W$。因此$W \subseteq \langle S \rangle$。反过来，$W$是一个子群：它包含$e$，两个词语的乘积仍是词语，一个词语的逆是词语$s_k^{-\epsilon_k} \cdots s_1^{-\epsilon_1}$。它包含$S$，所以$\langle S \rangle \subseteq W$。
:::

在有限群中不需要逆元，因为$s^{-1}$是$s$的幂。因此这时$\langle S \rangle$就是$S$中元素的乘积组成的集合，这正是第1章中封闭性所计算的。由@thm:grp-dihedral-elements得$D_n = \langle r, s \rangle$。第1章还得到$S_4$为$\langle (1\ 2\ 3\ 4), (1\ 2) \rangle$。

## 循环群

对于单个元素，词语就是幂：$\langle g \rangle = \{g^n : n \in \mathbb{Z}\}$，因为由@prop:grp-exponent-laws，$g$与$g^{-1}$的任意乘积都是$g$的幂。

::: definition def:cos-cyclic (循环群)
子群$\langle g \rangle$是由$g$生成的**循环子群**。若对$G$中的某个$g$（它是$G$的一个生成元）有$G = \langle g \rangle$，则群$G$是**循环群**。
:::

::: proposition prop:cos-cyclic-order (循环子群的阶)
如果$g$的阶是$n$，则$\langle g \rangle = \{e, g, \dots, g^{n-1}\}$恰好有$n$个元素。如果$g$的阶是无穷的，那么幂$g^k$都互不相同，且$\langle g \rangle$是无穷的。
:::

::: proof
对于有限阶，这是@prop:grp-order-divides：幂$e, g, \dots, g^{n-1}$互不相同，且$g$的每一个幂都是其中的一个。若$g^a = g^b$与$a < b$，则$g^{b-a} = e$，且$g$具有有限阶。所以对于$g$的无限阶，其幂互不相同。
:::

所以“阶”这个名称的两种用法是一致的：$g$的阶就是群$\langle g \rangle$的阶。循环群是阿贝尔群，因为$g^a g^b = g^{a+b} = g^b g^a$。

::: example ex:cos-cyclic-groups (循环群及其他群)
1. $\mathbb{Z} = \langle 1 \rangle = \langle -1 \rangle$是无限的循环群。它只有$1$和$-1$两个生成元，因为$\langle 2 \rangle = 2\mathbb{Z}$不包含$1$。
2. $\mathbb{Z}/n = \langle 1 \rangle$是阶为$n$的循环群。在$\mathbb{Z}/12$中，$\langle 4 \rangle = \{0, 4, 8\}$，$\langle 8 \rangle = \{0, 8, 4\}$，$\langle 5 \rangle = \mathbb{Z}/12$。
3. $U(5) = \langle 2 \rangle$，因为$2$模5的各次幂是$2, 4, 3, 1$。在第1章中，这给出了$U(5) \cong \mathbb{Z}/4$。
4. $U(8) = \{1, 3, 5, 7\}$不是循环群：每个元素的平方等于$1$，因此每个循环子群最多包含2个元素。
5. 当$n \ge 3$时，$D_n$不是循环群，因为它不是阿贝尔群。$V_4$也不是循环群，理由与$U(8)$相同。
:::

每个阶为$n$的循环群都同构于$\mathbb{Z}/n$。如果$G = \langle g \rangle$的阶为$n$，那么由@prop:grp-order-divides，映射$k \mapsto g^k$是从$\mathbb{Z}/n$到$G$的双射，并且由@prop:grp-exponent-laws，它把加法变成乘法。同样，无限循环群同构于$\mathbb{Z}$。所以，在同构意义下，每种阶只有唯一的循环群。

## 循环群的子群

::: theorem thm:cos-subgroups-of-z (整数的子群)
每一个子群$H$ of $\mathbb{Z}$都是$n\mathbb{Z}$，对应唯一的整数$n \ge 0$。
:::

::: proof
若$H = \{0\}$，则$H = 0\mathbb{Z}$。否则$H$包含一个非零整数及其相反数，因此包含一个正整数。设$n$为$H$中最小的正整数；由F1的良序原理，这个最小的正整数存在。所有$n$的倍数都在$H$中，所以$n\mathbb{Z} \subseteq H$。设$a \in H$。由除法算法（@thm:division-algorithm），存在$a = qn + r$满足$0 \le r < n$。于是$r = a - qn$属于$H$，且$r < n$，所以由$n$的选择可知$r = 0$。因此$a \in n\mathbb{Z}$，且$H = n\mathbb{Z}$。整数$n$是唯一的，因为当$n \ge 1$时，它是$n\mathbb{Z}$中最小的正元素。
:::

这个定理再次给出了F1中的贝祖等式。所有和$ax + by$组成的集合$a\mathbb{Z} + b\mathbb{Z}$是$\mathbb{Z}$的子群，所以对某个$d \ge 0$，它是$d\mathbb{Z}$。$a$和$b$的任一公因数整除每个$ax + by$，因此整除$d$；又因为$a$和$b$都在$d\mathbb{Z}$中，$d$整除它们。所以$d = \gcd(a, b)$，且对某些$x$、$y$，有$d = ax + by$。

::: theorem thm:cos-cyclic-subgroups (循环群的子群)
设$G = \langle g \rangle$为阶为$n$的循环群。$G$的每个子群都是循环群，且其阶整除$n$。对$n$的每个正因数$d$，$G$恰有一个阶为$d$的子群，即$\langle g^{n/d} \rangle$。
:::

::: proof
设$H \le G$，并设$I = \{k \in \mathbb{Z} : g^k \in H\}$。由指数律，$I$是$\mathbb{Z}$的子群，并且它包含$n$，因为$g^n = e$。由@thm:cos-subgroups-of-z，存在$m \ge 1$使得$I = m\mathbb{Z}$，并且$m$整除$n$。$H$的每个元素都形如$g^k$，其中$k$在$m\mathbb{Z}$中，所以$H = \langle g^m \rangle$是循环群。由@prop:grp-order-of-power，$g^m$的阶是$n/\gcd(n, m) = n/m$，所以$|H| = n/m$整除$n$。

现在设$d$整除$n$。子群$\langle g^{n/d} \rangle$的阶是$n/(n/d) = d$。若$H$是任意一个阶为$d$的子群，则由第一部分，存在$H = \langle g^m \rangle$满足$n/m = d$，所以$m = n/d$，从而$H$就是同一个子群。
:::

所以，$\mathbb{Z}/12$的子群与12的因数1、2、3、4、6、12一一对应，并且一个子群包含在另一个子群中，当且仅当前者的阶整除后者的阶。@fig:cos-lattice-z12把这两种次序并排画在一起。十二次单位根是单位圆上正十二边形的顶点，它们构成另一个阶为12的循环群。它的子群是1、2、3、4、6和12次单位根，@fig:cos-roots-subgroups把这些子群画成正多边形。

::: figure fig:cos-lattice-z12 {fig=a3-cos-lattice-z12 width=0.85}
$\mathbb{Z}/12$的子群与12的因数。左侧，当$H \le K$中间没有其他子群时，线段从$H$向上连接到$K$；右侧，当$d$整除$e$时，线段从$d$向上连接到$e$。阶为$d$的子群$\langle 12/d \rangle$放在$d$的位置。
:::

::: figure fig:cos-roots-subgroups {fig=a3-cos-roots-subgroups width=0.95}
十二次单位根的阶为2、3、4和6的子群。每个子群都是正多边形，其中一个顶点在$1$处；两个单位根相乘，角度相加。
:::

## 循环群的生成元

::: corollary cor:cos-generators (循环群的生成元)
设$G = \langle g \rangle$的阶为$n$。则$g^k$生成$G$当且仅当$\gcd(n, k) = 1$。因此$G$恰有$\varphi(n)$个生成元，其中$\varphi$是欧拉函数（@def:euler-phi）。
:::

::: proof
元素$g^k$生成$G$当且仅当它的阶为$n$。由@prop:grp-order-of-power，它的阶为$n/\gcd(n, k)$；当且仅当$\gcd(n, k) = 1$时，这个阶等于$n$。在$k = 0, \dots, n-1$中，这样的$k$有$\varphi(n)$个。
:::

$\mathbb{Z}/12$的生成元是$1$、$5$、$7$和$11$，且$\varphi(12) = 4$。按每个元素生成的子群对$\mathbb{Z}/n$的元素分类计数，可得到$\varphi$的公式。

::: proposition prop:cos-phi-sum (对因数求和的欧拉函数)
对每个$n \ge 1$，$\varphi(d)$在$n$的所有因子$d$上的和是$n$。
:::

::: proof
$\mathbb{Z}/n$中的每个元素$x$都生成一个循环子群$\langle x \rangle$，其阶$d$整除$n$。由@thm:cos-cyclic-subgroups，这个子群是阶为$d$的唯一子群$C_d$。所以$\mathbb{Z}/n$的元素分成若干类，每个$d$对应一类，而$d$所在的类就是$C_d$的生成元集合。由@cor:cos-generators，这一类有$\varphi(d)$个元素。把这些类加起来得到$n$。
:::

对于$n = 12$：$\varphi(1) + \varphi(2) + \varphi(3) + \varphi(4) + \varphi(6) + \varphi(12) = 1 + 1 + 2 + 2 + 2 + 4 = 12$。

::: check chk:cos-cyclic
1. 列举$\langle 6 \rangle$和$\langle 9 \rangle$在$\mathbb{Z}/15$中的元素。
2. 哪些元素生成$\mathbb{Z}/8$？
3. $U(9) = \{1, 2, 4, 5, 7, 8\}$是循环的吗？
:::
