---
title: 哪些群？
---

每个有限群都是顺从的：对一切$n$，取$F_n = \Gamma$。群$\mathbb{Z}^d$由@ex:flr-cubes可知是顺从的。下面四个运算可以给出更多的群。

::: proposition prop:flr-closure (四个运算)
设$\Gamma$是一个可数群。

1. 如果$\Gamma$是顺从的，那么每个子群也是顺从的。
2. 如果$\Gamma$是顺从的，那么每个商群$\Gamma / N$也是顺从的。
3. 如果$N$是$\Gamma$的正规子群，并且$N$和$\Gamma / N$都是顺从的，那么$\Gamma$是顺从的。
4. 如果$\Gamma$是顺从子群$\Gamma_1 \subseteq \Gamma_2 \subseteq \cdots$的并集，那么$\Gamma$是顺从的。
:::

::: proof
*第一部分。* 设$m$是$\Gamma$上的不变平均，$H$是一个子群。从每个集合$Hg$中选出一个元素，令$R$为这些元素组成的集合。$\Gamma$中的每个元素都可写成某个$h \in H$和某个$r \in R$的$hr$。对$H$上的有界函数$\varphi$，令$\tilde\varphi(hr) = \varphi(h)$。对$s \in H$，有$\tilde\varphi(shr) = \varphi(sh)$。因此，$\varphi \mapsto m(\tilde\varphi)$是$H$上的不变平均。

*第二部分.* 设$q : \Gamma \to \Gamma / N$为商映射。则$\varphi \mapsto m(\varphi \circ q)$是$\Gamma / N$上的不变平均，因为$(L_{q(s)}\varphi) \circ q = L_s(\varphi \circ q)$。

*第三部分。* 设$m_N$和$m_Q$分别是$N$和$\Gamma / N$上的不变平均。对$\Gamma$上的有界函数$\varphi$，令$\psi(g)$为函数$n \mapsto \varphi(gn)$关于$m_N$的平均值。对$k \in N$，值$\psi(gk)$是$n \mapsto \varphi(gkn)$的平均值，它等于$\psi(g)$，因为$m_N$是不变的。于是$\psi$是$\Gamma / N$上的函数，我们令$m(\varphi) = m_Q(\psi)$。这是线性正值泛函，且$m(1) = 1$。函数$L_s\varphi$对应于$g \mapsto \psi(sg)$，所以$m(L_s\varphi) = m(\varphi)$。

*第四部分。* 有限集合$K \subseteq \Gamma$包含于某个$\Gamma_i$中。定理@thm:flr-folner的第2部分中对$K$和$\varepsilon$所给的集合$F \subseteq \Gamma_i$在$\Gamma$中同样适用。
:::

::: corollary cor:flr-abelian (阿贝尔群)
每一个可数阿贝尔群都是可均的。更一般地，若存在子群$\{1\} = \Gamma_0 \subseteq \Gamma_1 \subseteq \dots \subseteq \Gamma_k = \Gamma$，使得每个$\Gamma_{i-1}$在$\Gamma_i$中都是正规子群，且商群是阿贝尔群，则$\Gamma$是可均的。
:::

::: proof
设$\Gamma = \{g_1, g_2, \dots\}$为阿贝尔群。由$g_1, \dots, g_k$生成的子群是$\mathbb{Z}^k$的商群，因此是可均的。这些子群递增至$\Gamma$。对于第二个命题，应用@prop:flr-closure的第3部分，共$k$次。
:::

## 自由群

::: theorem thm:flr-free (自由群不是可均的。)
由$a$和$b$生成的自由群$F$不是可均的。因此，若一个可数群包含同构于$F$的子群，则该群也不是可均的。
:::

::: proof
设$W(x)$为以字母$x$开头的约化词的集合。由@eq:riem-free-halves（见@fig:flr-free）可知$F = W(a) \cup aW(a^{-1}) = W(b) \cup bW(b^{-1})$。假设$m$是$F$上的不变平均。四个集合$W(a), W(a^{-1}), W(b), W(b^{-1})$互不相交，且$m(W(a^{-1})) = m(aW(a^{-1}))$。所以
$$ 1 \ge m(W(a)) + m(W(a^{-1})) + m(W(b)) + m(W(b^{-1})) \ge m(F) + m(F) = 2 . $$ {#eq:flr-one-two}
这是个矛盾。第二个命题由@prop:flr-closure的第一部分推出。
:::

::: figure fig:flr-free {fig=n16-flr-free width=0.95 panels=2}
二元自由群可表示为两个集合的并集，这两个集合分别由最多四个字母的词组成。左图：$W(a)$（深色）和$aW(a^{-1})$（浅色）。右图：$W(b)$和$bW(b^{-1})$。按$w$，通往$wa$的边向右，通往$wb$的边向上。
:::

这两个并集是对$F$（@def:riem-paradoxical）的一种悖论性分解，且@eq:flr-one-two是@prop:riem-paradox-no-measure。这解释了巴拿赫-塔斯基悖论（@thm:riem-banach-tarski）。根据豪斯多夫定理，空间中某些两个旋转会生成一个自由群。在平面上这种情况不可能发生。设$\Gamma$为平面的可数个等距变换群$x \mapsto Ux + c$。$\Gamma$中的平移构成一个阿贝尔正规子群。商群是正交矩阵群$U$。其旋转部分构成一个阿贝尔正规子群，其商群至多有两个元素。因此$\Gamma$是可度量的（由@cor:flr-abelian）。

::: theorem thm:flr-tarski (塔斯基指出)
一个可数群是可均的，当且仅当它在自身元素的左乘作用下没有悖论分解 [@tarski1938]。
:::

一个方向是@prop:riem-paradox-no-measure。每个不可均的群是否都包含$F$的一个副本？

::: theorem thm:flr-olshanskii (奥尔沙恩斯基指出)
存在一个可数群，它不可均，且没有同构于$F$的子群 [@olshanskii1980]。
:::

## 大球与小边框

::: example ex:flr-lamplighter (灯夫群)
每个整数处有一盏灯。一个元素$(A, k)$由亮着的灯的有限集合$A \subset \mathbb{Z}$和灯夫所在的位置$k$组成。乘积是$(A, k)(B, l) = (A \triangle (B + k), \, k + l)$：第二个元素从第一个元素到达的位置开始执行。单位元是$(\emptyset, 0)$。设$t = (\emptyset, 1)$，$a = (\{0\}, 0)$。则$(A, k)t = (A, k + 1)$是向右移动一步，$(A, k)a = (A \triangle \{k\}, k)$会改变位置$k$处的灯。因此$t$和$a$生成该群（@fig:flr-lamplighter）。

满足$k = 0$的元素构成一个阿贝尔正规子群，商群是$\mathbb{Z}$。因此该群是可均的。一个 Følner 序列是
$$ F_n = \{ (A, k) : -n < k \le 0 , \; A \subseteq [k, k + n) \} , \qquad \lvert F_n \rvert = n \cdot 2^n . $$ {#eq:flr-lamp-folner}
我们有$t(A, k) = (A + 1, k + 1)$。这仅留下$F_n$属于$k = 0$，因此变化的份额是$2 \cdot 2^n / (n \cdot 2^n) = \frac2n$。而$a(A, k) = (A \triangle \{0\}, k)$始终在$F_n$中，因为$0 \in [k, k + n)$。

但是球 $B_{2n}$ 至少包含 $2^n$ 个元素，且这些球不是 Følner 序列（@exr:flr-lamplighter）。
:::

::: figure fig:flr-lamplighter {fig=n16-flr-lamplighter width=0.95}
灯夫群的元素$(\{-2, 0, 3\}, 1)$，以及它右乘$t$和$a$所得的元素。亮着的灯是深色的，三角形表示灯夫的位置。
:::

如果球的增长速度比任意指数函数都慢，那么这些球的一个子列是 Følner 序列（@exr:flr-subexponential）。

::: theorem thm:flr-grigorchuk (格里戈里奇克指出)
存在一个有限生成群，其球的生长速度比半径的任意次幂快，但比任意指数函数慢。它不能通过有限群和阿贝尔群运用@prop:flr-closure[@grigorchuk1985]四种运算构造出来。
:::

::: check chk:flr-groups
1. 所有仅使有限多个数移动的$\mathbb{N}$的置换构成的群是可数的。它是可驯群吗？
2. 计算灯语群中的$t^2 a t^{-3} a$。
:::
