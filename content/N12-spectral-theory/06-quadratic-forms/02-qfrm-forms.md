---
title: 二次型
---

::: definition def:qfrm-form (半双线性形式)
设$Q$是$\mathcal{H}$的稠密子空间。以$Q(q) = Q$为**形式定义域**的**半双线性形式**是映射$q : Q \times Q \to \mathbb{C}$，它对第一个变量反线性、对第二个变量线性。若$q(u, v) = \overline{q(v, u)}$，则它是对称的；若对所有$u \in Q$有$q(u) \ge m \lVert u \rVert^2$，其中$q(u) = q(u, u)$，则它被$m \in \mathbb{R}$从下方界定。
:::

本章中，形式是指对称且有下界的半双线性形式。每一个半双线性形式都由其取值$q(u)$确定，由极化恒等式$q(u, v) = \frac14 \sum_{k=0}^{3} i^k q(i^k u + v)$给出。

::: definition def:qfrm-semibounded (半有界算子)
一个对称算子$S$称为**半有界**的，下界为$m$，如果对所有$u \in D(S)$都有$\langle u, S u \rangle \ge m \lVert u \rVert^2$。此时记作$S \ge m$。算子$S$对应的形式是$q_S(u, v) = \langle u, S v \rangle$，其中$Q(q_S) = D(S)$。
:::

对于自伴算子$A$，下界可从谱中读出：$A \ge m$当且仅当$\sigma(A) \subset [m, \infty)$，且
$$ \inf \sigma(A) = \inf \{ \langle x, A x \rangle : x \in D(A), \ \lVert x \rVert = 1 \} . $$ {#eq:qfrm-bottom}
确实 $\langle x, A x \rangle = \int \lambda \, d\mu_x(\lambda)$（@prop:spub-integral）在 $\mu_x$ 上 $\sigma(A)$（@prop:spub-spectrum-support），而对于 $\lambda_0 \in \sigma(A)$，一个在 $E((\lambda_0 - \varepsilon, \lambda_0 + \varepsilon)) \ne 0$ 范围内的单位向量 $x$ 满足 $\langle x, A x \rangle \le \lambda_0 + \varepsilon$。

## 闭形式

设$q$的下界为$m$。内积$\langle u, v \rangle_q = q(u, v) + (1 - m) \langle u, v \rangle$定义在$Q(q)$上，其范数为形式范数
$$ \lVert u \rVert_q = \big( q(u) + (1 - m) \lVert u \rVert^2 \big)^{1/2} \ge \lVert u \rVert . $$
另取下界$m' < m$可得到等价范数，因为$q(u) + (1 - m') \lVert u \rVert^2 \le (1 + m - m') \lVert u \rVert_q^2$。

::: definition def:qfrm-closed (闭形式)
一个有下界的形式 $q$ 称为**闭的半双线性形式**，或简称闭形式，如果 $Q(q)$ 在形式范数下是完备的。
:::

::: definition def:qfrm-form-core (闭合形式，形式核)
一个形式 $q$ 是可闭合的，如果它有一个闭形式 $p$，满足 $Q(q) \subset Q(p)$ 和 $p = q$ 在 $Q(q)$ 上成立。最小的闭形式扩展是闭包 $\bar q$。闭形式 $p$ 的一个子空间 $D \subset Q(p)$ 是其 **形式核心** $p$，当且仅当它在形式范数下稠密于 $Q(p)$。
:::

一个以 $m$ 为下界的形式 $q$ 是可闭合的，当且仅当
$$ u_n \in Q(q) , \quad \lVert u_n \rVert \to 0 , \quad q(u_n - u_k) \to 0 \text{ as } n, k \to \infty \quad \text{imply} \quad q(u_n) \to 0 . $$ {#eq:qfrm-closable}
确实，将$Q(q)$包含于$\mathcal{H}$可推广为一个范数至多为$1$的映射$\iota$，作用在$Q(q)$在范数意义下的完备化$\hat Q$上，而@eq:qfrm-closable说明$\iota$是单射。则$\bar q(\iota x) = \lVert x \rVert_{\hat Q}^2 - (1 - m) \lVert \iota x \rVert^2$在$\iota(\hat Q)$上的闭延拓具有形式核心$Q(q)$，并包含于每一个闭延拓$p$，因为$Q(q)$中的柯西序列在$Q(p)$中收敛。反之，在闭延拓中，形式如@eq:qfrm-closable的序列在$Q(p)$中收敛到其极限$0$，该极限位于$\mathcal{H}$中。

下一个命题说明，闭形式在极限处不会突然上升（@fig:qfrm-closed）。

::: proposition prop:qfrm-lower-semicontinuous (闭合意味着下半连续。)
下界形式$q$是闭的，当且仅当它具有如下性质：若$u_n \in Q(q)$、$u_n \to u$属于$\mathcal{H}$且$L = \liminf q(u_n) < \infty$，则$u \in Q(q)$且$q(u) \le L$。
:::

::: proof
若将$c \lVert u \rVert^2$加到$q$上，两个性质保持不变，因此可假设$q(u) \ge \lVert u \rVert^2$和$\lVert u \rVert_q^2 = q(u)$。

假设该性质成立，并设$(u_n)$在形式范数下是柯西序列。它在$\mathcal{H}$中也是柯西序列，极限为$u$。给定$\varepsilon > 0$，取$N$，使$q(u_k - u_n) \le \varepsilon^2$对所有$k, n \ge N$成立。固定$n \ge N$，当$k \to \infty$时$u_k - u_n \to u - u_n$，所以由该性质得$u - u_n \in Q(q)$和$q(u - u_n) \le \varepsilon^2$。因此$u \in Q(q)$，且在形式范数下$u_n \to u$。

反过来，设$q$闭，$u_n \to u$在$\mathcal{H}$中，且$L < \infty$。取子列，使$q(u_n) \to L$。令$C_N$为$u_n$的凸组合所成的集合，其中$n \ge N$；再令$d_N = \inf \{ \lVert v \rVert_q : v \in C_N \}$。则$d_N$递增到某个$d$，且$d^2 \le L$，因为$d_N^2 \le \inf_{n \ge N} q(u_n)$。取$v_N \in C_N$，使$\lVert v_N \rVert_q^2 \le d_N^2 + 1/N$。对$M \ge N$，中点$\frac12 (v_N + v_M)$属于$C_N$，所以其形式范数至少为$d_N$，而平行四边形法则给出
$$ \lVert v_N - v_M \rVert_q^2 = 2 \lVert v_N \rVert_q^2 + 2 \lVert v_M \rVert_q^2 - 4 \big\lVert \tfrac12 (v_N + v_M) \big\rVert_q^2 \le 2 (d_M^2 - d_N^2) + \tfrac{2}{N} + \tfrac{2}{M} . $$
所以$(v_N)$在形式范数下是柯西序列，并在$Q(q)$中收敛到某个$w$，满足$\lVert w \rVert_q = d$。在$\mathcal{H}$中，$v_N$是点$u_n$的凸组合，且$n \ge N$，所以$\lVert v_N - u \rVert \le \sup_{n \ge N} \lVert u_n - u \rVert \to 0$。因此$w = u$，$u \in Q(q)$，且$q(u) = d^2 \le L$。
:::

::: figure fig:qfrm-closed {fig=n12-qfrm-closed width=0.95}
$q(u_n)$沿$u_n \to u$在$L^2$中趋近的取值，以及$q(u)$。（a）闭形式$\int_0^1 |u'|^2$在$H_0^1(0, 1)$和$u_n = \sin \pi x + \frac1n \sin n\pi x$上的情形：$q(u_n) = \pi^2$对$n \ge 2$成立，且$q(u) = \pi^2/2$。（b）@ex:qfrm-point-form和$u_n = (1 - e^{-n^2 x^2}) e^{-x^2}$的点形式$|u(0)|^2$：$q(u_n) = 0$，而极限取较大的值$1$。
:::

::: example ex:qfrm-point-form (一个在某一空间中可闭合而在另一空间中不可闭合的形式)
$H^1(\mathbb{R})$中的元素是连续的。由@thm:tdis-sobolev-embedding（取$s = 1$），$\sup |u|^2 \le C^2 \lVert u \rVert_{H^1}^2$成立，其中$C^2 = \int (1 + |\xi|^2)^{-1} \, d\xi = \pi$。因此，N8的范数$\lVert u \rVert_{H^1}^2 = \int (1 + |\xi|^2) |\hat u(\xi)|^2 \, d\xi$满足……形式范数的平方$\lVert u' \rVert^2 + \lVert u \rVert^2$等于$\int (1 + 4\pi^2 |\xi|^2) |\hat u|^2$。对此用同样的论证可得常数$\int (1 + 4\pi^2 |\xi|^2)^{-1} \, d\xi = \frac12$；该常数是最优的，当且仅当$e^{-|x|}$时取等号。设$p(u) = |u(0)|^2$。

在$L^2(\mathbb{R})$上取$Q(p) = H^1(\mathbb{R})$时，$p$不可闭：$u_n = e^{-n^2 x^2}$满足$\lVert u_n \rVert^2 = \sqrt{\pi/2} / n \to 0$和$p(u_n - u_k) = 0$，但$p(u_n) = 1$，所以@eq:qfrm-closable不成立。在希尔伯特空间$H^1(\mathbb{R})$中，$p(u) \le \pi \lVert u \rVert_{H^1}^2$，所以$p$是闭的。
:::

::: check chk:qfrm-forms
1. 证明在全体$\mathcal{H}$上、满足$|q(u, v)| \le C \lVert u \rVert \lVert v \rVert$的有界形式$q$是闭合的。
2. 在@fig:qfrm-closed(a)中，求$\lVert u_n - u \rVert$，并验证：在$L^2$中$u_n \to u$，但在形式范数下不成立。
:::
