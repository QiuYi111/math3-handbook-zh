---
title: 自由群
---

$a$和$b$中的约简词组成一个群：两个约简词相乘，就是把一个写在另一个后面，然后约简。这个群除了字母与其配对相消的规则以外，不满足其他规则。所以，在其中成立的任何规则，在任何群里都成立；任何把$a$和$b$映入一个群的映射，都能延拓成一个同态。

## 定义

::: definition def:pres-free-group (自由群)
设$S$为一个集合。$S$上的**自由群**$F(S)$是$S$中约简词组成的集合，其乘法为$u \cdot v = \operatorname{red}(u v)$。当$S = \{a_1, \dots, a_k\}$时，我们也写作$F_k$，并称$k$为$F_k$的秩。
:::

::: proposition prop:pres-free-is-group (自由群是一个群)
$F(S)$是一个群。它的单位元是空词，$x_1 \cdots x_n$的逆是$x_n^{-1} \cdots x_1^{-1}$。
:::

::: proof
对约简词$u, v, w$，$(u \cdot v) \cdot w = \operatorname{red}(\operatorname{red}(u v) w)$和$u \cdot (v \cdot w) = \operatorname{red}(u \operatorname{red}(v w))$都是词$u v w$的约简形式。由@thm:pres-reduced-unique，它们相等。空词$1$满足$1 \cdot u = u \cdot 1 = u$。对$u = x_1 \cdots x_n$，词$x_1 \cdots x_n x_n^{-1} \cdots x_1^{-1}$从中间往外约简为$1$，按另一种次序相乘的词也是如此。
:::

我们把$s \in S$与长度为1的词$s$等同起来，于是$S \subseteq F(S)$。这样，约简词$x_1 \cdots x_n$就是$F(S)$中的乘积$x_1 \cdot x_2 \cdots x_n$，所以$S$生成$F(S)$。从现在起，我们省略点号，用$uv$表示$F(S)$中的乘法。

*一个字母。* 单个字母$a$构成的约简词是$a^n$，其中$n \in \mathbb{Z}$，因为$a$和$a^{-1}$不能同时出现在一个约简词中。其乘积为$a^m a^n = a^{m+n}$。所以由$a^n \mapsto n$得$F_1 \cong \mathbb{Z}$。

*两个字母。* 在$F_2$中，元素$ab$和$ba$是不同的约简词，所以$F_2$不是阿贝尔群。元素$a$的阶是无限的，除$1$外的每个元素也是如此（@exr:pres-torsion-free）。

## 凯莱图是一棵树

画出$F_2$以$a$和$b$为生成元的凯莱图（@def:cos-cayley-graph）。每个顶点$w$有四个邻居：$wa$、$wa^{-1}$、$wb$和$wb^{-1}$。从$1$出发、从不直接往回走的路径读出一个约简词，路径的终点就是这个词所表示的元素。两个不同的约简词表示两个不同的元素。所以一条不往回走的路径永远不会回到已经走过的顶点，图中没有圈。由@prop:cos-cayley-connected，图是连通的，因此它是一棵树，如@fig:pres-opening所示。对$F_k$也一样：它的凯莱图是一棵树，每个顶点有$2k$个邻居。

## 泛性质

::: theorem thm:pres-universal (泛性质)
设$G$是一个群，设$f : S \to G$是任意映射。存在唯一的同态$\varphi : F(S) \to G$，使得对所有$s \in S$都有$\varphi(s) = f(s)$。
:::

::: proof
把$f$延拓到所有字母：令$f(s^{-1}) = f(s)^{-1}$。对任意词$w = x_1 \cdots x_n$，在$G$中令$\Phi(w) = f(x_1) \cdots f(x_n)$。一次基本约简删去某个$x x^{-1}$，而$f(x) f(x^{-1}) = e$在$G$中成立，所以它不改变$\Phi(w)$。因此$\Phi(w) = \Phi(\operatorname{red}(w))$。令$\varphi$是$\Phi$在约简词上的限制，则
$$ \varphi(u v) = \Phi(\operatorname{red}(u v)) = \Phi(u v) = \Phi(u) \Phi(v) = \varphi(u) \varphi(v), $$
所以$\varphi$是一个同态，且具有$\varphi(s) = f(s)$。两个在$S$上一致的同态，在由$S$生成的群上也一致，该群是$F(S)$。
:::

这个定理说明：$F(S)$在$S$的元素之间没有在任何群中都不成立的关系。例如，$a b a^{-1} b^{-1} \neq 1$在$F_2$中成立；当$a \mapsto (1\ 2)$和$b \mapsto (1\ 3)$时，它在$S_3$中对应$(1\ 2)(1\ 3)(1\ 2)(1\ 3) \neq e$。

::: proposition prop:pres-every-group (每个群都是某个自由群的商群)
设$G$是由子集$T$生成的群。则$G \cong F(T)/N$对$N$的正规子群$F(T)$成立。特别地，由$k$个元素生成的每个群都是$F_k$的商群。
:::

::: proof
由@thm:pres-universal可知，存在同态$\varphi : F(T) \to G$满足$\varphi(t) = t$。它的像是包含$T$的子群，因此它的像是$G$。由第一同构定理（@thm:hom-first-isomorphism），$G \cong F(T)/\ker \varphi$。
:::

## 秩

$F_2$与$F_3$同构吗？答案是否定的，数一数同态的个数即可证明。

::: proposition prop:pres-rank (秩是明确定义的)
若对有限集$S$和$T$有$F(S) \cong F(T)$，则$|S| = |T|$。
:::

::: proof
由@thm:pres-universal可知，同态$F(S) \to \mathbb{Z}/2$与映射$S \to \mathbb{Z}/2$一一对应，这样的同态共有$2^{|S|}$个。同构$\alpha : F(S) \to F(T)$给出从同态$F(T) \to \mathbb{Z}/2$到同态$F(S) \to \mathbb{Z}/2$的双射$\psi \mapsto \psi \circ \alpha$。因此$2^{|S|} = 2^{|T|}$和$|S| = |T|$。
:::

第二个证明用到交换化。$F(S)$的交换化是自由阿贝尔群$\mathbb{Z}^{|S|}$（@exr:pres-abelianize-free），且同构群的交换化也同构。由@thm:fab-rank-invariant，$\mathbb{Z}^n$的秩是确定且良定义的。同样的想法说明，$F_k$不能由少于$k$个元素生成：有$m$个生成元的群，到$\mathbb{Z}/2$的同态至多有$2^m$个。

::: check chk:pres-free-group
1. 计算$F_2$中的$(a b^{-1})(b a^2)$和$(a b)^{-1}$。
2. 设$\varphi : F_2 \to \mathbb{Z}/6$是具有$\varphi(a) = 2$和$\varphi(b) = 3$的同态。求$\varphi(a^3 b a^{-1} b)$。$\varphi$是否是满射？
3. $F_3$的凯莱图中，距离$1$为 2 的顶点有多少个？
:::
