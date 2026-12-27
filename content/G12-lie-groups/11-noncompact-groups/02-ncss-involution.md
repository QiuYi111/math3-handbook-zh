---
title: Cartan 对合
---

实矩阵可以写成反对称部分与对称部分之和。映射$\theta X = -X^T$在第一部分上是$1$，在第二部分上是$-1$，并且是$\mathfrak{sl}(n, \mathbb{R})$的自同构。我们在每个半单代数$\mathfrak{g}$上寻找这样的映射。Killing 形式说明了“对称”的含义。

::: definition def:ncss-cartan-involution (Cartan 对合)
$\mathfrak{g}$的一个 **Cartan 对合**是一个满足$\theta^2 = 1$的自同构$\theta$，使得对称形式
$$ \kappa_\theta(X, Y) = -\kappa(X, \theta Y) $$ {#eq:ncss-kappa-theta}
是正定的。它的特征子空间是 $\mathfrak{k} = \{X : \theta X = X\}$ 和 $\mathfrak{p} = \{X : \theta X = -X\}$。
:::

::: lean def:ncss-cartan-involution
:::

形式$\kappa_\theta$是对称的，因为自同构保持$\kappa$（@prop:kill-iso）。恒等映射是 Cartan 对合，当且仅当$\kappa$是负定的。此时$\mathfrak{p} = 0$。由@thm:lhaa-compact-algebra可知，这正是紧致李代数的情形。

::: lemma lem:ncss-brackets (两部分) {lean="none: the proof is long and is left to a later pass"}
设$\theta$是$\mathfrak{g}$的一个 Cartan 对合。

1. $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$，加上$[\mathfrak{k}, \mathfrak{k}] \subseteq \mathfrak{k}$，$[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$和$[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$。
2. $\kappa$在$\mathfrak{k}$上是负定的，在$\mathfrak{p}$上是正定的，且在$\kappa(\mathfrak{k}, \mathfrak{p}) = 0$上。
3. $\operatorname{ad} X$的转置是$\kappa_\theta$，即$-\operatorname{ad}\theta X$。因此$\operatorname{ad} X$对于$X \in \mathfrak{k}$是反对称的，对于$X \in \mathfrak{p}$是对称的。
4. $\theta$保持每个简单理想$\mathfrak{g}$，且它在理想上是$1$当且仅当该理想是紧致的。
:::

::: proof
1\. 写出$X = \frac12(X + \theta X) + \frac12(X - \theta X)$。各括号关系由$\theta[X, Y] = [\theta X, \theta Y]$得到。

2\. 在$\mathfrak{k}$上，有$\kappa = -\kappa_\theta$；在$\mathfrak{p}$上，有$\kappa = \kappa_\theta$。对于$X \in \mathfrak{k}$和$Y \in \mathfrak{p}$，数$\kappa(X, Y) = \kappa(\theta X, \theta Y) = -\kappa(X, Y)$是$0$。

由$\kappa$的不变性可得$\kappa_\theta([X, Y], Z) = -\kappa([X, Y], \theta Z) = \kappa(Y, [X, \theta Z]) = \kappa(Y, \theta[\theta X, Z]) = \kappa_\theta(Y, -[\theta X, Z])$。

4\. 设$\mathfrak{s}$为单理想。则$\theta\mathfrak{s}$也是单理想。若它不是$\mathfrak{s}$，则$\kappa(\mathfrak{s}, \theta\mathfrak{s}) = 0$（@thm:kill-simple-ideals），于是$\kappa_\theta = 0$在$\mathfrak{s}$上，矛盾。若$\theta = 1$在$\mathfrak{s}$上成立，则$\kappa$在该处是负定的。反之，设$\kappa$在$\mathfrak{s}$上是负定的。由第2部分可知，$\mathfrak{s}$中没有$X \ne 0$满足$\theta X = -X$，所以在$\mathfrak{s}$上$\theta = 1$。
:::

对于矩阵，有一个关于$\theta$的公式。

::: proposition prop:ncss-star (矩阵代数) {lean="none: the proof is long and is left to a later pass"}
设$\mathfrak{g} \ne 0$是复$n \times n$矩阵的实李代数，中心为$0$，且包含$X^*$，其中每个$X$。则$\mathfrak{g}$是半单的，且$\theta X = -X^*$是 Cartan 对合。
:::

::: proof
映射$\theta$是$\mathfrak{g}$的自同构，因为$-[X, Y]^* = [X^*, Y^*]$。在$\mathfrak{g}$上使用内积$\langle X, Y \rangle = \operatorname{Re}\operatorname{tr}(XY^*)$。则$\langle [X, Y], Z \rangle = \operatorname{Re}\operatorname{tr}(XYZ^* - YXZ^*) = \langle Y, [X^*, Z] \rangle$，所以$\operatorname{ad} X^*$是$\operatorname{ad} X$的转置。因此$-\kappa(X, \theta X) = \operatorname{tr}(\operatorname{ad} X\,(\operatorname{ad} X)^T)$是$\operatorname{ad} X$在标准正交基下各元素平方之和。它为正，除非$X$位于中心$0$。所以$\kappa$是非退化的，$\mathfrak{g}$是半单的（@thm:kill-cartan-semisimple），并且$\kappa_\theta$是正定的。
:::

::: example ex:ncss-involutions (两个对合)
1. 在$\mathfrak{sl}(2, \mathbb{R})$中写出$X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix}$。由@prop:kill-sl-n
$$ \kappa(X, X) = 4\operatorname{tr}(X^2) = 8(x^2 + y^2 - z^2) . $$ {#eq:ncss-kappa-sl2}
这里$\mathfrak{k}$是$z$轴，$\mathfrak{p}$是平面$z = 0$（@fig:ncss-involution）。锥面$\kappa = 0$内任何另一条直线，连同它关于$\kappa$的正交平面，属于另一个 Cartan 对合。
2. 复代数$\mathfrak{sl}(n, \mathbb{C})$也是实代数。其中$\mathfrak{k} = \mathfrak{su}(n)$，且$\mathfrak{p} = i\,\mathfrak{su}(n)$是迹为$0$的埃尔米特矩阵空间。
:::

::: figure fig:ncss-involution {fig=g12-ncss-involution width=0.62}
坐标@eq:ncss-kappa-sl2中的代数$\mathfrak{sl}(2, \mathbb{R})$，以及锥面$\kappa(X, X) = 0$。直线$\mathfrak{k}$位于锥面内，那里$\kappa < 0$。平面$\mathfrak{p}$与它只交于$0$。
:::

## 存在性 {#sec:ncss-existence}

$\mathfrak{g}$的复化有一个紧实形式（@thm:ccls-compact-form）。我们转动这个形式，直到它与$\mathfrak{g}$相符。

::: theorem thm:ncss-exists (Cartan 对合的存在性) {lean="none: the proof needs the compact real form of a complex Lie algebra, which this library has not stated yet"}
每个实半单李代数$\mathfrak{g} \ne 0$都有 Cartan 对合。
:::

*计划：* $\mathfrak{g}$ 和紧致形式给出 $\mathfrak{g}_{\mathbb{C}}$ 的两个共轭 $\sigma$ 和 $\tau$。若它们可交换，则 $\tau$ 保持 $\mathfrak{g}$，且为对合。若不可交换，则其乘积 $N = \sigma\tau$ 不是自身的逆。它是自伴算子，且是 $N^2$ 的根，可修复 $\tau$。

::: proof
*两个共轭。* 设 $\mathfrak{l} = \mathfrak{g}_{\mathbb{C}}$。它的基灵型是 $\kappa$ 的复双线性延拓，我们记为 $\kappa$。它非退化，所以 $\mathfrak{l}$ 是半单的。对 $X, Y \in \mathfrak{g}$，设 $\sigma(X + iY) = X - iY$。由 @thm:ccls-compact-form，存在一个实子代数 $\mathfrak{u}$，满足 $\mathfrak{l} = \mathfrak{u} \oplus i\mathfrak{u}$，且 $\kappa$ 在其上负定。对 $U, V \in \mathfrak{u}$，设 $\tau(U + iV) = U - iV$。这两个映射都是反线性的，保持括号，且平方为 $1$。若 $\omega$ 是其中之一，则 $\operatorname{ad}\omega x = \omega\operatorname{ad} x\,\omega$，所以 $\kappa(\omega x, \omega y) = \overline{\kappa(x, y)}$。形式 $\langle x, y \rangle = -\kappa(x, \tau y)$ 是埃尔米特型的，且 $\langle U + iV, U + iV \rangle = -\kappa(U, U) - \kappa(V, V)$。所以它是正定的。

*算子 $N$。* 映射 $N = \sigma\tau$ 是 $\mathfrak{l}$ 的复线性自同构，且 $N^{-1} = \tau\sigma$。它是自伴的：$\langle Nx, y \rangle = -\kappa(Nx, \tau y) = -\kappa(x, \tau\sigma\tau y) = \langle x, Ny \rangle$。所以存在 $\mathfrak{l}$ 的一组基 $x_1, \dots, x_m$，满足 $Nx_i = \lambda_ix_i$，其中 $\lambda_i \ne 0$ 为实数。对 $t \in \mathbb{R}$，设 $P^t$ 是满足 $P^tx_i = |\lambda_i|^{2t}x_i$ 的线性映射。则 $P^sP^t = P^{s + t}$，$P^1 = N^2$，且 $P^t$ 与 $N$ 可交换。

*$P^t$ 是自同构。* 设 $[x_i, x_j] = \sum_k c_{ijk}x_k$。应用 $N$：若 $c_{ijk} \ne 0$，则 $\lambda_i\lambda_j = \lambda_k$。所以 $|\lambda_i|^{2t}|\lambda_j|^{2t} = |\lambda_k|^{2t}$，且 $P^t[x_i, x_j] = [P^tx_i, P^tx_j]$。

*用 $\sigma$ 和 $\tau$ 作共轭。* 我们有 $\tau N\tau = \tau\sigma = N^{-1}$ 和 $\sigma N\sigma = \tau\sigma = N^{-1}$。所以 $\tau$ 和 $\sigma$ 把 $N^2$ 对应特征值 $\mu > 0$ 的特征空间映到对应 $\mu^{-1}$ 的特征空间。因此 $\tau P^t\tau = P^{-t}$ 和 $\sigma P^t\sigma = P^{-t}$。

*修复后的共轭。* 设 $\tau' = P^{1/4}\tau P^{-1/4}$。这是紧实形式 $P^{1/4}\mathfrak{u}$ 的共轭。由于 $\tau P^{-1/4} = P^{1/4}\tau$，得 $\tau' = P^{1/2}\tau$。因此 $\sigma\tau' = \sigma P^{1/2}\tau = P^{-1/2}N$ 且 $\tau'\sigma = P^{1/2}\tau\sigma = P^{1/2}N^{-1}$。两者相等，因为 $N^2 = P$。所以 $\tau'$ 与 $\sigma$ 可交换，且保持 $\mathfrak{g} = \{x : \sigma x = x\}$。设 $\theta$ 是 $\tau'$ 在 $\mathfrak{g}$ 上的限制，它是满足 $\theta^2 = 1$ 的自同构。对 $\mathfrak{g}$ 中的 $X \ne 0$，令 $y = P^{-1/4}X$。则 $-\kappa(X, \theta X) = -\kappa(P^{1/4}y, P^{1/4}\tau y) = \langle y, y \rangle > 0$。
:::

## 唯一性 {#sec:ncss-uniqueness}

同样的技巧，现在用在 $\mathfrak{g}$ 内部，来比较两个卡坦对合。

::: theorem thm:ncss-conjugate (卡坦对合是共轭的) {lean="none: the proof is long and is left to a later pass"}
设 $\theta$ 和 $\theta'$ 是 $\mathfrak{g}$ 的卡坦对合。存在 $X \in \mathfrak{g}$，使得对 $\varphi = e^{\operatorname{ad} X}$ 有 $\theta' = \varphi\theta\varphi^{-1}$。
:::

::: proof
*算子。* 设$N = \theta'\theta$，于是$N^{-1} = \theta\theta'$。同上，$\kappa_\theta(NY, Z) = -\kappa(Y, \theta\theta'\theta Z) = \kappa_\theta(Y, NZ)$。所以$N$在$\mathfrak{g}$中有特征向量基，并且同上得到$\mathfrak{g}$的自同构$P^t$，满足$P^1 = N^2$。$P^t$在$t = 0$处的导数$D$是一个导子，于是$D = \operatorname{ad} Z$，其中$Z \in \mathfrak{g}$（@thm:kill-derivations-inner），并且$P^t = e^{t\operatorname{ad} Z}$。设$X = \frac14Z$和$\varphi = P^{1/4} = e^{\operatorname{ad} X}$。

交换的对合。$\theta$和$\theta'$将$N$共轭到$N^{-1}$，因而也将$P^t$共轭到$P^{-t}$。故得$\theta'' = \varphi\theta\varphi^{-1} = P^{1/2}\theta$。现在$\theta'\theta'' = P^{-1/2}N$和$\theta''\theta' = P^{1/2}N^{-1}$相等。所以$\theta''$和$\theta'$可交换，且均为卡坦对合。

*它们相等。* 若不相等，则存在向量 $Y \ne 0$，其中一个把它映成 $1$，另一个把它映成 $-1$。第一个说明 $\kappa(Y, Y) < 0$，第二个说明 $\kappa(Y, Y) > 0$。这矛盾，所以 $\theta' = \theta''$。
:::

所以维数 $\dim\mathfrak{k}$ 和 $\dim\mathfrak{p}$ 只依赖于 $\mathfrak{g}$，并且由 @lem:ncss-brackets，它们是 $\kappa$ 的符号差。

::: corollary cor:ncss-compact-forms (紧实的实形式是共轭的。) {lean="none: the proof needs the conjugacy of Cartan involutions, which this library has not stated yet"}
设 $\mathfrak{u}_1$ 和 $\mathfrak{u}_2$ 是复半单李代数 $\mathfrak{l} \ne 0$ 的紧实形式。存在 $x \in \mathfrak{l}$，使得 $e^{\operatorname{ad} x}\mathfrak{u}_1 = \mathfrak{u}_2$。
:::

::: proof
把 $\mathfrak{l}$ 看作实李代数，记为 $\mathfrak{l}_{\mathbb{R}}$。一个复线性映射在 $\mathbb{R}$ 上的迹，是它在 $\mathbb{C}$ 上迹的实部的两倍。所以 $\mathfrak{l}_{\mathbb{R}}$ 的基灵型是 $2\operatorname{Re}\kappa$。它非退化。代数 $\mathfrak{u}_j$ 是紧的，中心为 $0$，所以 $\kappa$ 在其上负定（@thm:lhaa-compact-algebra）。设 $\tau_j$ 是 $\mathfrak{l}$ 关于 $\mathfrak{u}_j$ 的共轭。它是 $\mathfrak{l}_{\mathbb{R}}$ 的自同构，满足 $\tau_j^2 = 1$，且对 $x \ne 0$ 有 $-2\operatorname{Re}\kappa(x, \tau_jx) > 0$，这如同 @thm:ncss-exists 的证明。所以 $\tau_1$ 和 $\tau_2$ 是 $\mathfrak{l}_{\mathbb{R}}$ 的卡坦对合。由 @thm:ncss-conjugate，有 $\tau_2 = \varphi\tau_1\varphi^{-1}$，其中 $\varphi = e^{\operatorname{ad} x}$，于是 $\mathfrak{u}_2$，即 $\tau_2$ 的不动点集，等于 $\varphi\mathfrak{u}_1$。
:::

::: check chk:ncss-involution
1. 求 $\mathfrak{k}$ 和 $\mathfrak{p}$ 对 $\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$ 的值。
2. 证明映射 $X \mapsto DXD$（其中 $D = \operatorname{diag}(1, -1)$）是 $\mathfrak{sl}(2, \mathbb{R})$ 的对合，但不是卡坦对合。
:::
