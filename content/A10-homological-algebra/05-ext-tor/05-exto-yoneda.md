---
title: 更长的扩张
---

## 长度为 n 的扩张

$\operatorname{Ext}^2$中的元素描述的是什么？Yoneda 的答案是一个更长的正合序列@yoneda1954。

::: definition def:exto-yoneda (Yoneda 扩张) {lean="none: Mathlib has no Yoneda extensions of length n"}
设 $n \geq 1$。$A$ 被 $B$ 扩张的长度为 $n$ 的 **Yoneda 扩张**是一个正合序列
$$ X\colon \quad 0 \to B \to X_{n-1} \to \cdots \to X_1 \to X_0 \to A \to 0 . $$ {#eq:exto-yoneda}
态射$X \to X'$是复形之间的态射，它在$A$和$B$上都是恒等映射。若存在一条（方向任意的）态射链把长度为$n$的两个扩张连接起来，就称它们*等价*。
:::

对于$n \geq 2$，内项可以不同，尽管存在态射。所以我们需要链。

将 $X$ 分解为关于 $0 \leq j < n$ 的短正合序列 $0 \to K_{j+1} \to X_j \to K_j \to 0$，其中 $K_0 = A$ 且 $K_n = B$。每个短正合序列都有一个连接态射 $\operatorname{Ext}^j(A, K_j) \to \operatorname{Ext}^{j+1}(A, K_{j+1})$。*类* $c(X) \in \operatorname{Ext}^n(A, B)$ 是 $1_A$ 在全部 $n$ 个连接态射下的像。对于 $n = 1$，它是 @def:exto-class。

::: lemma lem:exto-yoneda-class (较长扩张的类) {lean="none: the statement uses Yoneda extensions of length n, which Mathlib does not have"}
设$P \to A$是一个投射分解，$\varphi\colon P \to X$由$j < n$范围内的$\varphi_j\colon P_j \to X_j$以及$\varphi_n\colon P_n \to B$组成，它们与微分以及到$A$的映射都可交换。则$c(X) = \varepsilon_n[\varphi_n]$，其中$\varepsilon_n = (-1)^{n(n+1)/2}$。
:::

::: proof
这样的$\varphi$由@thm:resl-comparison保证存在。令$\bar\varphi_j\colon P_j \to K_j$为$\varphi_j$与$X_j \to K_j$的复合。则$\bar\varphi_0 = \varepsilon$且$\bar\varphi_n = \varphi_n$。余循环$\bar\varphi_j \in \operatorname{Hom}^j(P, K_j)$可提升为$\varphi_j \in \operatorname{Hom}^j(P, X_j)$，且$d(\varphi_j) = (-1)^{j+1}\varphi_jd = (-1)^{j+1}\bar\varphi_{j+1}$。因此连接态射将$[\bar\varphi_j]$映到$(-1)^{j+1}[\bar\varphi_{j+1}]$。对$j = 0, \dots, n - 1$，符号的乘积为$\varepsilon_n$。
:::

::: theorem thm:exto-yoneda (米田) {lean="none: the statement uses Yoneda extensions of length n, which Mathlib does not have"}
对于$n \geq 1$，映射$X \mapsto c(X)$是从$A$被$B$扩张的长度为$n$的扩张的等价类到$\operatorname{Ext}^n(A, B)$的双射。
:::

::: proof
一个态射$X \to X'$将$K_j$的序列映射到$K'_j$的序列。因此由自然性得$c(X) = c(X')$。

*满射。* 设$h\colon P_n \to B$满足$hd_{n+1} = 0$。设$K = \operatorname{im} d_n \subseteq P_{n-1}$，且$h = \bar hd_n$满足$\bar h\colon K \to B$。按@eq:exto-pushout的做法，令$S = (B \oplus P_{n-1})/\{(\bar hk, -k) : k \in K\}$，并令$X(h)$为
$$ 0 \to B \to S \to P_{n-2} \to \cdots \to P_0 \to A \to 0 . $$ {#eq:exto-xh}
这里$S \to P_{n-2}$是$[b, x] \mapsto d_{n-1}x$；若$n = 1$，则是从$\varepsilon x$到$A$的映射。正合性的理由相同。$P_j$在$j \leq n - 2$上的恒等映射、映射$x \mapsto [0, x]$和$h$构成一个提升，因此$c(X(h)) = \varepsilon_n[h]$。

*单射。* 首先，设$X$是任意长度为$n$的扩张，带有提升$\varphi$，且$h = \varphi_n$。对$j \leq n - 2$的映射$\varphi_j$以及映射$S \to X_{n-1}$（$[b, x] \mapsto b + \varphi_{n-1}x$）构成态射$X(h) \to X$。它是良定义的，因为$\varphi_{n-1}$在$K$上等于$\bar h$。所以$X$等价于$X(h)$。

现在设 $c(X) = c(X')$。则 $h' - h = gd_n$ 对某个 $g\colon P_{n-1} \to B$ 成立。映射 $[b, x] \mapsto [b - gx, x]$ 将 $(\bar hk, -k)$ 映到 $[\bar hk + gk, -k] = [\bar h'k, -k] = 0$。因此它给出一个态射 $X(h) \to X(h')$，该态射在 $B$ 上以及所有 $P_j$ 上是恒等的。故 $X$、$X(h)$、$X(h')$ 和 $X'$ 等价。
:::

因此，长度为$n$的扩张的类（当它们构成集合时）可以用来定义$\operatorname{Ext}^n$，适用于既没有投射对象也没有内射对象的阿贝尔范畴。

## 拼接与乘积

设$X$是$A$被$B$扩张的长度为$p$的扩张，$Y$是$B$被$C$扩张的长度为$q$的扩张，二者在$B$处相接。*拼接*$Y \circ X$是
$$ 0 \to C \to Y_{q-1} \to \cdots \to Y_0 \to X_{p-1} \to \cdots \to X_0 \to A \to 0 , $$ {#eq:exto-splice}
其中$Y_0 \to X_{p-1}$是$Y_0 \to B \to X_{p-1}$在@fig:exto-splice中的复合。它是正合的，长度为$p + q$。

::: figure fig:exto-splice {fig=a10-exto-splice width=0.95}
两个短正合序列的拼接。经过$B$的彩色复合把它们拼成一个有两个内项的正合序列。每个长度为$n$的扩张都是$n$个短正合序列的拼接。
:::

分解给出第二个乘积。设$P \to A$和$Q \to B$为投射分解。由@thm:exto-ext-balance和@cor:resl-complex-projective，
$$ \operatorname{Ext}^p(A, B) = \operatorname{Hom}_{\mathsf{K}}(P, B[p]) \cong \operatorname{Hom}_{\mathsf{K}}(P, Q[p]), \qquad \operatorname{Ext}^q(B, C) = \operatorname{Hom}_{\mathsf{K}}(Q, C[q]) . $$ {#eq:exto-product-groups}

::: definition def:exto-yoneda-product (Yoneda 积) {lean="none: the definition is left to a later pass, with the results that use it"}
设$\alpha \in \operatorname{Ext}^p(A, B)$和$\beta \in \operatorname{Ext}^q(B, C)$，其中$\tilde\alpha\colon P \to Q[p]$在$\alpha$上。**Yoneda 积**$\beta\alpha \in \operatorname{Ext}^{p+q}(A, C)$是$\beta[p]\,\tilde\alpha\colon P \to Q[p] \to C[p + q]$的类。
:::

::: proposition prop:exto-yoneda-product (Yoneda 积的性质) {lean="none: the proof is long and is left to a later pass"}
1. 乘积在两个因数上都是可加的，并且是结合的，$1_A$和$1_B$是单位元。
2. 对于$A$被$B$扩张的扩张$X$，以及$B$被$C$扩张的扩张$Y$，有$c(Y \circ X) = c(Y)\,c(X)$，不带符号。
:::

@exr:exto-yoneda-product要求证明。因此$\operatorname{Ext}_R^\ast(A, A) = \bigoplus_n \operatorname{Ext}_R^n(A, A)$是一个分次环，是$A$的*Ext 代数*。当$p = 0$或$q = 0$时，乘积分别是@sec:exto-extensions的映射$b_\ast$或$a^\ast$。

## 两个Ext代数

::: example ex:exto-algebras (两个环上的域)
设$k$是一个域，其中$x$以$0$的方式作用。

1. *在 $R = k[x]$ 上。* 分解 $R \xrightarrow{x} R$ 给出 $\operatorname{Ext}_R^0(k, k) = \operatorname{Ext}_R^1(k, k) = k$，并在更高次给出 $0$。$\operatorname{Ext}_R^1$的一个生成元$\xi$是$0 \to k \to k[x]/(x^2) \to k \to 0$的类。这里$\xi^2 = 0$，因为$\operatorname{Ext}_R^2(k, k) = 0$。所以，Ext 代数是$k[\xi]/(\xi^2)$。
2. *在 $R = k[x]/(x^2)$ 上。* $k$的分解中$P_n = R$，且所有映射都是$x$（@prop:proj-periodic）。所以$\operatorname{Hom}(P_n, k) = k$，且所有映射都是$0$，并且对每个$n \geq 0$都有$\operatorname{Ext}_R^n(k, k) = k$。设$\xi$是$0 \to k \to R \to k \to 0$的类。$n$ 份的拼接是
$$ 0 \to k \to R \xrightarrow{\ x\ } R \to \cdots \xrightarrow{\ x\ } R \to k \to 0 , $$ {#eq:exto-periodic-splice}
共$n$项$R$。$P_0, \dots, P_{n-1}$的恒等映射与增广映射$P_n \to k$构成一个提升。所以$\xi^n = \varepsilon_n[P_n \to k] \neq 0$。Ext 代数是多项式环$k[\xi]$。
:::

所以两个环各自给出的 Ext 代数看起来像另一个。这是 Koszul 对偶的第一个例子。环$k[x]/(x^3)$不同（@exr:exto-truncated）。

::: check chk:exto-yoneda
1. 设$X$是长度为$2$的扩张，其映射$X_1 \to X_0$为$0$。$X_1$和$X_0$是什么？$c(X)$是什么？
2. 在 $\mathbb{Z}$ 上，每个长度为 $2$ 的扩张都等价于 $0 \to B \xrightarrow{1} B \xrightarrow{0} A \xrightarrow{1} A \to 0$。为什么？
3. 在$\mathbb{Z}/4$上，写一个由$\mathbb{Z}/2$扩张$\mathbb{Z}/2$的长度为$2$的扩张，使其类不是$0$。
:::
