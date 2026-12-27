---
title: 射影空间
---

本节说明，射影空间的每个类都是最低次数的类的幂。

::: theorem thm:cup-projective (射影空间的环) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设 $n \ge 1$。

1. $H^*(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2[\alpha] / (\alpha^{n+1})$，其中$\alpha$的次数为$1$。
2. $H^*(\mathbb{C}P^n) \cong \mathbb{Z}[\alpha] / (\alpha^{n+1})$，其中$\alpha$的次数为$2$。

在两种情况下，包含映射$\mathbb{R}P^{n-1}$或$\mathbb{C}P^{n-1}$都把$\alpha$映到$\alpha$。
:::

这些群是已知的：当$k$为偶数时，$H^k(\mathbb{C}P^n) \cong \mathbb{Z}$从$0$到$2 n$成立；在其他情况下为$0$（@prop:cell-cpn，@prop:coh-free-case）；当$0 \le k \le n$时，$H^k(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2$成立（@prop:coh-rpn）。该定理说明，当$k \le n$时，$\alpha^k$生成$H^{2k}(\mathbb{C}P^n)$；当$k$时，对$\mathbb{R}P^n$也有同样的结论。下面证明第二部分。第一部分用实坐标和$\mathbb{Z}/2$系数进行同样的证明，并且就是@exr:cup-rpn-proof。

## 限制到更小的射影空间

由@prop:cw-projective可知，$\mathbb{C}P^{n-1}$是$\mathbb{C}P^n$的$(2n-2)$-骨架，并且$\mathbb{C}P^n / \mathbb{C}P^{n-1} \cong S^{2n}$。这个对是好的，因此由@prop:exc-good-pair-quotient和@cor:coh-quasi-iso$H^k(\mathbb{C}P^n, \mathbb{C}P^{n-1}) \cong \tilde{H}^k(S^{2n})$，当$k < 2 n$时它就是$0$。于是该对的序列表明，限制映射$H^k(\mathbb{C}P^n) \to H^k(\mathbb{C}P^{n-1})$在$k \le 2 n - 2$时是同构。把这样的映射复合起来，则限制到$\mathbb{C}P^i$上的映射在次数$k \le 2 i$时是同构。

所以，通过对$n$进行归纳，只需证明以下结论：设$n \ge 2$和$1 \le i \le n - 1$，且设$a \in H^{2i}(\mathbb{C}P^n)$和$b \in H^{2n-2i}(\mathbb{C}P^n)$为生成元。则$a \smile b$生成$H^{2n}(\mathbb{C}P^n)$。确实，设$\alpha \in H^2(\mathbb{C}P^n)$限制在$H^2(\mathbb{C}P^{n-1})$的生成元上。限制是环同态，因此由归纳假设可知，$\alpha^k$生成$H^{2k}(\mathbb{C}P^n)$对任意$k \le n - 1$成立。于是$\alpha^n = \alpha \smile \alpha^{n-1}$生成$H^{2n}$，以及$\alpha^{n+1} = 0$，因为$H^{2n+2}(\mathbb{C}P^n) = 0$。当$n = 1$时，情形为$\mathbb{C}P^1 = S^2$，其中$\alpha^2 \in H^4(S^2) = 0$。

## 局部乘积

对拓扑对$(X, A)$和$(Y, B)$，若$A$在$X$中开，且$B$在$Y$中开，则$a \in H^p(X, A; R)$与$b \in H^q(Y, B; R)$的相对叉积为$a \times b = p_1^* a \smile p_2^* b$。由@eq:cup-relative可知，它属于$H^{p+q}(X \times Y, A \times Y \cup X \times B; R)$。

::: lemma lem:cup-local (局部叉积) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$p, q \ge 1$，并设$a$和$b$分别生成$H^p(\mathbb{R}^p, \mathbb{R}^p \setminus 0) \cong \mathbb{Z}$和$H^q(\mathbb{R}^q, \mathbb{R}^q \setminus 0) \cong \mathbb{Z}$。则$a \times b$生成$H^{p+q}(\mathbb{R}^{p+q}, \mathbb{R}^{p+q} \setminus 0) \cong \mathbb{Z}$。
:::

::: proof
设 $S^p = \mathbb{R}^p \cup \{ \infty \}$。集合 $S^p \setminus 0$ 是可缩的，所以 $H^p(S^p, S^p \setminus 0) \to H^p(S^p)$ 是同构。挖去 $\infty$ 得到同构 $H^p(S^p, S^p \setminus 0) \to H^p(\mathbb{R}^p, \mathbb{R}^p \setminus 0)$（@thm:coh-cohomology-axioms）。因此 $a$ 和 $b$ 来自球面的类 $a''$ 和 $b''$，这两个类映到 $H^p(S^p)$ 和 $H^q(S^q)$ 的生成元 $a'$ 和 $b'$。

设 $Z = S^p \times S^q$ 和 $o = (0, 0)$。那么 $a'' \times b'' \in H^{p+q}(Z, Z \setminus o)$。它在 $H^{p+q}(Z)$ 中的像是 $a' \times b'$，由 @thm:cup-kunneth 知它是生成元。它在 $(\mathbb{R}^{p+q}, \mathbb{R}^{p+q} \setminus 0)$ 上的限制是 $a \times b$，而这个限制由闭集 $S^p \vee S^q = Z \setminus \mathbb{R}^{p+q}$ 的挖补定理可知是同构。

还需说明 $H^{p+q}(Z, Z \setminus o) \to H^{p+q}(Z)$ 是同构。空间 $Z$ 是 $S^p \vee S^q$ 加上一个 $(p+q)$-胞腔，而 $o$ 在这个胞腔内。所以 $Z \setminus o$ 形变收缩到 $S^p \vee S^q$，正如 @thm:svk-attach-cell 的证明中那样。由 @prop:cup-wedge、$H^{p+q}(S^p \vee S^q) = 0$ 和 $H^{p+q-1}(Z) \to H^{p+q-1}(S^p \vee S^q)$ 是满射，因为 $a' \times 1$ 和 $1 \times b'$ 限制为两个球面对应的类。对偶空间对 $(Z, Z \setminus o)$ 的序列给出这个结论。
:::

## 证明

设 $X = \mathbb{C}P^n$，点为 $[z_0 : \cdots : z_n]$，并设 $1 \le i \le n - 1$。考虑线性子空间
$$ P = \{ z_{i+1} = \cdots = z_n = 0 \} \cong \mathbb{C}P^i , \qquad Q = \{ z_0 = \cdots = z_{i-1} = 0 \} \cong \mathbb{C}P^{n-i} . $$
它们只在一点 $x = [e_i]$ 相交，在该点处只有 $z_i$ 不为 $0$。设 $A = X \setminus Q$ 和 $B = X \setminus P$ 是开集，且满足 $A \cup B = X \setminus x$。把某些坐标按 $t \in [0, 1]$ 缩放，得到形变收缩：

1. $A$ 到 $\{ z_i = \cdots = z_n = 0 \} \cong \mathbb{C}P^{i-1}$ 上，缩放 $z_i, \ldots, z_n$；
2. $B$ 到 $\{ z_0 = \cdots = z_i = 0 \} \cong \mathbb{C}P^{n-i-1}$ 上，缩放 $z_0, \ldots, z_i$；
3. $X \setminus x$ 到 $\Pi = \{ z_i = 0 \} \cong \mathbb{C}P^{n-1}$ 上，缩放 $z_i$。

设 $U = \{ z_i \ne 0 \} = X \setminus \Pi$。令 $z_i = 1$ 可将 $U$ 与 $\mathbb{C}^n = V \times W$ 等同，其中 $V = \mathbb{C}^i$ 的坐标为 $z_0, \ldots, z_{i-1}$，$W = \mathbb{C}^{n-i}$ 的坐标为其余坐标。那么有 $U \cap A = (V \setminus 0) \times W$、$U \cap B = V \times (W \setminus 0)$ 和 $U \cap (A \cup B) = \mathbb{C}^n \setminus 0$。@eq:cup-relative 的相对上积以及它们的自然性给出交换图
$$ \begin{array}{ccccc} H^{2i}(X) & \times & H^{2n-2i}(X) & \to & H^{2n}(X) \\ \uparrow & & \uparrow & & \uparrow \\ H^{2i}(X, A) & \times & H^{2n-2i}(X, B) & \to & H^{2n}(X, X \setminus x) \\ \downarrow & & \downarrow & & \downarrow \\ H^{2i}(U, U \cap A) & \times & H^{2n-2i}(U, U \cap B) & \to & H^{2n}(U, U \setminus x) \end{array} $$ {#eq:cup-projective-diagram}
限制映射作为竖直映射。我们证明全部六个竖直映射都是同构。于是上排生成元的乘积对应于下排生成元的乘积，而由 @lem:cup-local 知后者是生成元，证明完毕。

*向上的映射。* 由空间对 $(X, A)$ 的序列，映射 $H^{2i}(X, A) \to H^{2i}(X)$ 是同构当且仅当 $H^{2i-1}(A) = H^{2i}(A) = 0$。这成立是因为 $A$ 与 $\mathbb{C}P^{i-1}$ 同伦等价，而后者维数为 $2 i - 2$。由收缩 2 和收缩 3，同样的论证对 $B$ 和 $X \setminus x$ 也成立。

*右侧向下的映射。* 闭集 $\Pi$ 位于开集 $X \setminus x$ 中，所以挖去 $\Pi$ 得到同构。

*左侧向下的映射。* 这里 $\Pi$ 不在 $A$ 中，所以通过 $P$ 来比较。限制给出映射
$$ H^{2i}(X, A) \to H^{2i}(U, U \cap A) \to H^{2i}(U \cap P, U \cap P \setminus x) , $$
它们的复合也是复合 $H^{2i}(X, A) \to H^{2i}(P, P \setminus x) \to H^{2i}(U \cap P, U \cap P \setminus x)$。在第二条路径中，第一个映射是同构。确实，$P \setminus x$ 收缩到 $\mathbb{C}P^{i-1}$ 的一个副本，所以与向上的映射一样，两个群都等于 $H^{2i}(X)$ 和 $H^{2i}(P)$，且到 $P = \mathbb{C}P^i$ 的限制是同构。第二个映射是挖去 $P \cap \Pi$。在第一条路径中，第二个映射是从 $(V \times W, (V \setminus 0) \times W)$ 到 $(V \times 0, (V \setminus 0) \times 0)$ 的限制，它是空间对的同伦等价。所以第一条路径的第一个映射是同构。$B$ 的映射与此相同，只是用 $Q$ 代替 $P$。

@eq:cup-projective-diagram 的最下面一行是 @lem:cup-local 与 $p = 2 i$、 $q = 2 n - 2 i$ 的相对交叉积，沿 $V \times W$ 的投影拉回。这些投影是空间对的同伦等价，因此把生成元映为生成元。

## 推论

这个环比群含有更多信息。空间 $S^2 \vee S^4$ 与 $\mathbb{C}P^2$ 有相同的群，但由 @prop:cup-wedge，其中每个次数为 $2$ 的类的平方都落在 $H^4(S^2) = 0$ 的像中。在 $\mathbb{C}P^2$ 中，平方 $\alpha^2$ 生成 $H^4$，所以这两个空间不同伦等价。

在 $\mathbb{Z}/2$ 上，对 $k \le n$ 而言 $\alpha^k \ne 0$ 成立，所以 $\alpha^n$ 是 $H^n(\mathbb{R}P^n; \mathbb{Z}/2)$ 的生成元。这正是第 10.6 节用到的事实。一个满足 $f^* \alpha = \alpha$ 的映射 $f \colon \mathbb{R}P^m \to \mathbb{R}P^n$ 必须有 $m \le n$：否则在 $\mathbb{R}P^n$ 的环中 $\alpha^{n+1} = 0$，而在 $\mathbb{R}P^m$ 的环中 $f^* \alpha^{n+1} = \alpha^{n+1} \ne 0$。

::: check chk:cup-projective
1. 利用 @thm:cup-projective 求出 $H^*(\mathbb{R}P^5; \mathbb{Z}/2)$ 中所有满足 $\alpha^k \ne 0$ 的 $k$，以及所有满足 $H^k(\mathbb{C}P^3) \ne 0$ 的整数 $k$。
2. 在证明中，设 $n = 2$ 和 $i = 1$，给子空间 $P$、$Q$ 和 $\Pi$ 以及点 $x$ 命名。
3. 证明每个映射$\mathbb{C}P^2 \to \mathbb{C}P^2$都把$\alpha$送到$d \alpha$，其中$d$是某个整数，并把$\alpha^2$送到$d^2 \alpha^2$。
:::
