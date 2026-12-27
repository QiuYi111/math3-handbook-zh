---
title: 自由且遗忘
---

自由对象是生成元集合所能给出的最一般的对象。本节把自由群的泛性质写成同态集之间的双射，并验证该双射是自然的。自由阿贝尔群、自由模和多项式环都遵循同样的模式。

## 自由群

设$S$是一个集合。自由群$F(S)$是由字母$s$和$s^{-1}$（$s \in S$）构成的约化词所组成的群（A3，第11章）。每个字母都是长度为1的词，因此存在一个映射
$$ \eta_S \colon S \to U(F(S)), \qquad s \mapsto s , $$
其中$U \colon \mathsf{Grp} \to \mathsf{Set}$是遗忘函子。由@ex:fnt-free可知，$F$是函子$\mathsf{Set} \to \mathsf{Grp}$：映射$u \colon S' \to S$给出同态$F(u)$，该同态将每个字母$s'$替换为$u(s')$并进行约简。

A3证明了自由群的泛性质（@thm:pres-universal）：对群$G$和映射$f \colon S \to G$，存在唯一的同态$\bar f \colon F(S) \to G$，使得对所有$s \in S$都有$\bar f(s) = f(s)$。现在我们把它看成关于两个同态集的陈述。集合$\mathsf{Grp}(F(S), G)$包含同态$F(S) \to G$，集合$\mathsf{Set}(S, U(G))$包含从$S$到$G$的底层集合的所有映射。

::: proposition prop:adj-free-group (自由群表现为同态集之间的双射)
对每个集合$S$和每个群$G$，映射
$$ \varphi_{S, G} \colon \mathsf{Grp}(F(S), G) \to \mathsf{Set}(S, U(G)), \qquad h \mapsto U(h) \circ \eta_S , $$
是双射。它对$S$和$G$都是自然的：对映射$u \colon S' \to S$和同态$k \colon G \to G'$，
$$ \varphi_{S', G'}(k \circ h \circ F(u)) = U(k) \circ \varphi_{S, G}(h) \circ u . $$
:::

::: proof
映射$U(h) \circ \eta_S$把$s$送到$h(s)$，所以它是$h$在字母上的限制。由@thm:pres-universal，每个映射$f \colon S \to U(G)$都恰好是一个同态$\bar f$的限制。因此$\varphi_{S, G}$是满射，因为$f = \varphi_{S, G}(\bar f)$；它是单射，因为限制相同的两个同态相等。

为验证自然性，设$s' \in S'$。同态$F(u)$把字母$s'$送到字母$u(s')$。所以
$$ (k \circ h \circ F(u))(s') = k(h(u(s'))) = \big(U(k) \circ \varphi_{S, G}(h) \circ u\big)(s') , $$
这两个映射$S' \to U(G')$一致。
:::

::: lean prop:adj-free-group
:::

@fig:adj-free展示了$S = \{a, b\}$和$G = S_3$之间的双射。设$\varphi(a) = (1\,2)$，$\varphi(b) = (1\,2\,3)$，并设$\bar\varphi$是由这些值确定的同态。我们按A3的约定从右到左复合置换。所以$\bar\varphi(ab) = (1\,2)(1\,2\,3) = (2\,3)$，因为$1 \mapsto 2 \mapsto 1$，$2 \mapsto 3 \mapsto 3$，$3 \mapsto 1 \mapsto 2$。同样，$\bar\varphi(ba) = (1\,3)$，$\bar\varphi(b^2) = (1\,3\,2)$。$S_3$的每个元素都是某个值，所以$\bar\varphi$是满射。

这个双射给出了同态的计数。映射$\{a, b\} \to S_3$就是$S_3$中两个元素组成的有序对，所以有$6^2 = 36$个同态$F(\{a, b\}) \to S_3$。一般地，从$n$个字母生成的自由群到有限群$G$的同态有$|G|^n$个。

## 为何自然性很重要

两个同态集之间的双射本身说明不了什么：大小相同的两个集合之间总有双射。双射$\varphi$之所以有用，是因为它不依赖于选择。@prop:adj-free-group中的等式说明，我们可以在做$\varphi$之前或之后改变生成元集合或目标群，得到的结果相同。

下面是在$G$中运用自然性的一个例子。设$h \colon F(S) \to G$是同态，$k \colon G \to G'$是同态。那么$k \circ h$是在字母上取值为$k(h(s))$的同态。对$S$的自然性说明，对生成元也一样。对子集的包含$u \colon S' \to S$，$h \circ F(u)$是$h$在由$S'$生成的子群上的限制，它在字母上的取值就是$h$在这些字母上的取值。

自然性还确定了这个双射。由米田引理（@cor:yon-covariant），自然双射$\mathsf{Grp}(F(S), -) \cong \mathsf{Set}(S, U(-))$由$1_{F(S)}$的像决定。这个像是$\eta_S$，即把每个字母送到自身的映射。@sec:adj-definition说明这就是伴随的单位。

## 另外三种自由对象

只要对象有某种"基"，同样的证明就适用。每种情况下，遗忘函子$U$都有一个反方向的自由函子$F$。从集合$S$到$U(Y)$的映射都能以唯一的方式扩充为从$F(S)$到$Y$的态射。

::: example ex:adj-free-three (自由阿贝尔群、自由模与多项式环)
1. *自由阿贝尔群。* 对集合$S$，令$\mathbb{Z}^{(S)}$为由在有限集外为零的函数$S \to \mathbb{Z}$组成的群，其基为$e_s$（@ex:fnt-free）。当$S$有限时，它就是有$|S|$个元素的基的自由阿贝尔群（A3，@def:fab-free-abelian）。对阿贝尔群$A$，同态$h \colon \mathbb{Z}^{(S)} \to A$由值$h(e_s)$决定，而且任意一组值都能取到。因此$h \mapsto (s \mapsto h(e_s))$是双射$\mathsf{Ab}(\mathbb{Z}^{(S)}, A) \cong \mathsf{Set}(S, U(A))$。
2. *自由模。* 设$R$是一个环。模$R^{(S)}$是以$(e_s)_{s \in S}$为基的自由模。由A4，@thm:modh-free-universal，一个$R$-线性映射$R^{(S)} \to N$与$(n_s)$这样的一族$N$中的元素是一回事。因此$\mathsf{Mod}_R(R^{(S)}, N) \cong \mathsf{Set}(S, U(N))$。第1部分是$R = \mathbb{Z}$的情形。
3. *多项式环。* 设$A$是交换环。由A4，@prop:pring-universal（其中$R = \mathbb{Z}$），环同态$\mathbb{Z}[x] \to A$由$x$的像决定，而且每个可能的像都能取到，因为交换环同态$\mathbb{Z} \to A$是唯一的。所以$\mathsf{CRing}(\mathbb{Z}[x], A) \cong \mathsf{Set}(\{x\}, U(A))$。对$n$归纳可知，$n$个变元的多元多项式环也成立：$\mathsf{CRing}(\mathbb{Z}[x_1, \dots, x_n], A) \cong \mathsf{Set}(\{x_1, \dots, x_n\}, U(A))$。对任意集合$S$，令$\mathbb{Z}[S]$为以诸元$x_s$（$s \in S$）为变元的多项式环。每个多项式只涉及有限多个变元，所以有限情形给出$\mathsf{CRing}(\mathbb{Z}[S], A) \cong \mathsf{Set}(S, U(A))$。

每种情况下，双射都是限制到生成元上，自然性的验证与@prop:adj-free-group相同。
:::

还有一种情形是自由幺半群。对集合$S$，令$S^\ast$为由$S$中的字母组成的有限词$s_1 s_2 \cdots s_n$的集合，以空字为单位元，以拼接为乘法。幺半群同态$h \colon S^\ast \to M$必须把$s_1 \cdots s_n$送到$h(s_1) \cdots h(s_n)$，而且任意的值$h(s)$都能按这个公式给出一个同态。所以$\mathsf{Mon}(S^\ast, M) \cong \mathsf{Set}(S, U(M))$。这里不需要约化，因为没有逆元可以消去。

## 没有自由形式的对象

并非每个遗忘函子都有自由函子。由集合$S$生成的域会是一个域$K(S)$带有一个映射$S \to K(S)$，使得每个到域$L$的映射$S \to L$都恰好扩充为一个域同态$K(S) \to L$。取$S = \varnothing$。那么$K(\varnothing)$到每个域都恰好有一个同态。域同态是单射，并且保持特征。所以$K(\varnothing)$同时映入$\mathbb{F}_2$和$\mathbb{Q}$，而它们的特征分别是$2$和$0$。这是不可能的，因此从域到集合的遗忘函子没有自由函子。@sec:adj-preserves给出了这类的一般检验。

::: check chk:adj-free
1. 从$3$个字母生成的自由群到$\mathbb{Z}/2$有多少个同态？从自由阿贝尔群$\mathbb{Z}^3$到$\mathbb{Z}/2$有多少个同态？
2. 设$\varphi(a) = (1\,2)$和$\varphi(b) = (1\,2\,3)$，如@fig:adj-free所示。计算$\bar\varphi(a b a^{-1})$。
3. 设$u \colon \{c\} \to \{a, b\}$把$c$送到$b$。描述同态$F(u) \colon F(\{c\}) \to F(\{a, b\})$，并用@prop:adj-free-group计算@fig:adj-free中$\bar\varphi$所对应的$\varphi(\bar\varphi \circ F(u))$。
:::
