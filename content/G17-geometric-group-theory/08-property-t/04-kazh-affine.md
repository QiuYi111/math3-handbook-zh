---
title: 在希尔伯特空间上的作用
---

任何酉表示总是固定向量$0$。非线性的等距作用则未必固定一个点：$\mathbb{Z}$在$\mathbb{R}$上通过$x \mapsto x + k$起作用。本节我们证明：性质（T）是关于不动点的命题。

## 仿射作用

本节中$\mathcal{H}$是*实*希尔伯特空间。复希尔伯特空间也可看作实希尔伯特空间，其内积为$\operatorname{Re}\langle x, y \rangle$，范数相同，此时它的酉算子就是正交算子。形如$x \mapsto Ux + b$的映射（其中$U$是正交算子，$b$是向量）构成$\mathcal{H}$的等距变换群。

::: definition def:kazh-affine-action (仿射等距作用)
$G$在$\mathcal{H}$上的**仿射等距作用**，是从$G$到映射$x \mapsto Ux + b$所构成的群的同态$\alpha$。我们记作
$$ \alpha(g)x = \pi(g)x + b(g) . $$
那么$\pi$是到正交算子群的同态，称为$\alpha$的*线性部分*。函数$b \colon G \to \mathcal{H}$称为它的*余循环*。
:::

由$\alpha(gh)x = \alpha(g)\alpha(h)x$可知，映射$\alpha(g)$构成一个作用，当且仅当$\pi$是同态，并且
$$ b(gh) = b(g) + \pi(g)b(h) \qquad \text{for all } g, h \in G . $$ {#eq:kazh-cocycle}
特别地，$b(1) = 0$。由于$\pi(g)$保持长度，$\|b(gh)\| \leq \|b(g)\| + \|b(h)\|$。因此，如果$b$在有限对称生成集$S$上的取值不超过$r$，那么
$$ \| b(g) \| \leq r\,|g|_S . $$ {#eq:kazh-cocycle-growth}
向量$b(g)$就是$\alpha(g)0$，即$g$把原点移动到的位置。若$x$是$\alpha$的不动点，则$b(g) = x - \pi(g)x$，因此$\|b(g)\| \leq 2\|x\|$。

::: definition def:kazh-fh (性质（FH）)
群$G$具有**性质（FH）**，如果$G$在实希尔伯特空间上的每个仿射等距作用都有不动点。
:::

$\mathbb{Z}$在$\mathbb{R}$上的作用表明，$\mathbb{Z}$不具有性质（FH）。

## 有界集合的中心

::: lemma lem:kazh-centre (有界集合的中心)
设$A \neq \emptyset$是$\mathcal{H}$的有界子集，并设$r(z) = \sup_{x \in A} \|x - z\|$。存在唯一一点$z$，使$r$在此处取得最小值。每个将$\mathcal{H}$映到自身且满足$\varphi(A) = A$的等距变换$\varphi$都固定$z$。
:::

::: proof
设$\varrho$是$r$的下确界。对$y, z \in \mathcal{H}$设其中点为$m = \frac12(y + z)$；对$x \in A$，向量$x - y$和$x - z$的平行四边形法则（@def:hilb-parallelogram-law）表明
$$ \|x - m\|^2 = \tfrac12\|x - y\|^2 + \tfrac12\|x - z\|^2 - \tfrac14\|y - z\|^2 . $$
我们对$x$取上确界，并使用$\varrho \leq r(m)$。这得到
$$ \|y - z\|^2 \leq 2r(y)^2 + 2r(z)^2 - 4\varrho^2 . $$ {#eq:kazh-two-centres}
若$r(y) = r(z) = \varrho$，则$y = z$。所以这样的点至多有一个。现设$r(z_n) \to \varrho$。由@eq:kazh-two-centres，$z_n$构成柯西序列。设$z$是其极限。则对每个$n$，有$r(z) \leq r(z_n) + \|z_n - z\|$，所以$r(z) = \varrho$。最后，若$\varphi(A) = A$，则$r(\varphi(z)) = r(z)$，从而$\varphi(z) = z$。
:::

第九章对所有曲率至多为$0$（@prop:catz-centre）的完备空间证明了这一结论。@fig:kazh-centre展示了平面中轨道$z$的情形。

::: figure fig:kazh-centre {fig=g17-kazh-centre width=0.95}
左图：平面等距变换群作用下由六个点组成的轨道，以及被该群固定的轨道中心。右图：如果以$y$和$z$为圆心、半径相同的两个圆盘包含一个集合，那么以其中点$m$为圆心的更小圆盘也包含它。
:::

::: corollary cor:kazh-bounded (有界轨道)
设$G$是一个群。

1. 群$G$的仿射等距作用有不动点，当且仅当其余循环$b$有界。
2. 设$\pi$是$G$的酉表示，并设$v \neq 0$和$c < 1$。若对所有$g \in G$都有$\|\pi(g)v - v\| \leq c\|v\|$，则$\pi$有固定向量$\neq 0$。
:::

::: proof
1. 不动点使$b$有界。若$b$有界，则$0$的轨道$\{ b(g) : g \in G \}$是被$G$保持的有界集合。所以$G$固定它的中心。

2. 轨道$A = \{ \pi(g)v \}$是有界的，且$G$固定其中心$z$。$A$上的所有点都有长度$\|v\|$，所以$r(0) = \|v\|$。但$r(v) \leq c\|v\| < \|v\|$。因此$0$不是中心，且$z \neq 0$。
:::

## 希尔伯特空间的指数映射

要对仿射作用运用性质（T），我们需要一个酉表示。把$\mathcal{H}$映射到一个大得多的空间，这些等距变换在该空间上成为线性变换，从而得到所需的酉表示。

::: lemma lem:kazh-exponential (希尔伯特空间的指数映射)
设$\mathcal{H}$是实希尔伯特空间。存在复希尔伯特空间$\mathcal{E}$和映射$u \colon \mathcal{H} \to \mathcal{E}$，使得向量$u(x)$的有限线性组合在$\mathcal{E}$中稠密，并且
$$ \langle u(x), u(y) \rangle = e^{-\|x - y\|^2/2} \qquad \text{for all } x, y \in \mathcal{H} . $$ {#eq:kazh-gauss}
对每个满足$U$正交的映射$\varphi(x) = Ux + b$，存在唯一一个$\mathcal{E}$的酉算子$U_\varphi$，使得对所有$x$都有$U_\varphi u(x) = u(\varphi(x))$。对两个这样的映射，有$U_{\varphi\psi} = U_\varphi U_\psi$。
:::

::: proof
*映射$u$。* 由@prop:hilb-zorn和@thm:hilb-parseval，可取$\mathcal{H} = \ell^2(I)$，即实族$x = (x_i)_{i \in I}$满足$\sum x_i^2 < \infty$所构成的空间。对$k \geq 0$，设$x^{\otimes k} \in \ell^2(I^k)$是在位置$(i_1, \dots, i_k)$处取值为$x_{i_1}x_{i_2} \cdots x_{i_k}$的族。当$k = 0$时，它就是数$1$。把绝对收敛的和$\langle x, y \rangle = \sum_i x_iy_i$的$k$次幂乘开，得到
$$ \langle x^{\otimes k}, y^{\otimes k} \rangle = \langle x, y \rangle^k . $$
所以$\operatorname{EXP}(x) = \big( x^{\otimes k}/\sqrt{k!} \big)_{k \geq 0}$是复希尔伯特空间$\bigoplus_{k \geq 0} \ell^2(I^k)$中的向量，且$\langle \operatorname{EXP}(x), \operatorname{EXP}(y) \rangle = \sum_k \langle x, y \rangle^k/k! = e^{\langle x, y \rangle}$。设$u(x) = e^{-\|x\|^2/2}\operatorname{EXP}(x)$。则$\langle u(x), u(y) \rangle$是$e$的$\langle x, y \rangle - \frac12\|x\|^2 - \frac12\|y\|^2 = -\frac12\|x - y\|^2$次幂。设$\mathcal{E}$是所有$u(x)$张成的子空间的闭包。

*算子。* 设$c_1, \dots, c_n$是复数，$x_1, \dots, x_n \in \mathcal{H}$。由于$\varphi$保持距离，
$$ \Big\| \sum_j c_j\,u(\varphi(x_j)) \Big\|^2 = \sum_{j,k} c_j\bar c_k\,e^{-\|x_j - x_k\|^2/2} = \Big\| \sum_j c_j\,u(x_j) \Big\|^2 . $$
所以等于$0$的组合被映到$0$，且$\sum c_ju(x_j) \mapsto \sum c_ju(\varphi(x_j))$是$\mathcal{E}$的稠密子空间上的良定义线性等距变换。$\varphi^{-1}$对应的映射是它的逆，因此可延拓为酉算子$U_\varphi$。向量$u(x)$上的取值决定一个有界算子。所以$U_\varphi$唯一，并且$U_\varphi U_\psi = U_{\varphi\psi}$。
:::

## Delorme 与 Guichardet 定理

::: theorem thm:kazh-delorme-guichardet (德洛姆、吉夏尔代)
有限生成群具有性质（T），当且仅当它具有性质（FH）。
:::

::: proof
*性质（T）给出不动点。* 设$(S, \varepsilon)$是 Kazhdan 对，并设$\alpha(g)x = \pi(g)x + b(g)$是仿射等距作用。对每个$t > 0$，映射$\alpha_t(g)x = \pi(g)x + t\,b(g)$也构成作用，因为$tb$满足@eq:kazh-cocycle。由@lem:kazh-exponential，算子$\pi_t(g) = U_{\alpha_t(g)}$在$\mathcal{E}$上构成$G$的酉表示。它把单位向量$u(0)$移到$u(tb(g))$，所以
$$ \| \pi_t(g)u(0) - u(0) \|^2 = 2 - 2e^{-t^2\|b(g)\|^2/2} . $$
当$t \to 0$时，上式对有限多个$g \in S$中的每一个都趋于$0$。我们固定一个$t > 0$，使每个$s \in S$对$u(0)$的移动不超过$\frac12\varepsilon$。由@lem:kazh-near取$\delta = \frac12$，每个$g \in G$对$u(0)$的移动不超过$1$。这意味着$e^{-t^2\|b(g)\|^2/2} \geq \frac12$，所以
$$ \| b(g) \|^2 \leq \frac{2 \ln 2}{t^2} \qquad \text{for all } g \in G . $$
因此$b$有界，由@cor:kazh-bounded可知$\alpha$有不动点。

*不具有性质（T）的群。* 设$S$是生成$G$的有限对称集，并假设$G$没有 Kazhdan 对。设$n \geq 1$。由于$(S, \frac{1}{n2^n})$不是 Kazhdan 对，存在$\mathcal{H}_n$上一个没有非零固定向量$\neq 0$的表示$\pi_n$，以及一个单位向量$v_n$，使每个$s \in S$对它移动小于$\frac{1}{n2^n}$。设
$$ b_n(g) = n\,(\pi_n(g)v_n - v_n) . $$
则$b_n(gh) = n(\pi_n(g)\pi_n(h)v_n - \pi_n(g)v_n) + n(\pi_n(g)v_n - v_n) = \pi_n(g)b_n(h) + b_n(g)$，所以$b_n$满足@eq:kazh-cocycle。在$S$上它小于$2^{-n}$，且由@eq:kazh-cocycle-growth知对所有$g$都有$\|b_n(g)\| \leq 2^{-n}|g|_S$。所以$\sum_n \|b_n(g)\|^2 < \infty$，且$b(g) = (b_n(g))_n$是空间$\mathcal{H}_n$的正交和$\mathcal{H}$中的向量。把它们与$\pi_n$的和$\pi$合起来，就得到$G$在$\mathcal{H}$（视为实空间）上的仿射等距作用。

假设它有不动点$x = (x_n)_n$。则对所有$n$和$g$，有$b_n(g) = x_n - \pi_n(g)x_n$和$\| \pi_n(g)v_n - v_n \| = \frac1n\|b_n(g)\| \leq \frac{2\|x\|}{n}$。所以对$n > 2\|x\|$，所有$g \in G$把单位向量$v_n$移动的量不超过$c < 1$。由@cor:kazh-bounded，表示$\pi_n$有非零固定向量$\neq 0$，矛盾。所以$G$不具有性质（FH）。
:::

证明的前半部分只用到一个 Kazhdan 对。后半部分需要有限生成集：存在不可数的、具有性质 (FH) 的群，而由@thm:kazh-generated可知，它们不具有性质 (T)（@bekka2008, 第 2.12 节）。

## 树

若一个群在树上的每个无反向作用都固定一个顶点，则称这个群具有性质 FA（@def:bsth-fa）。下面的结果出自 Watatani（@bekka2008, 第 2.3 节）。

::: corollary cor:kazh-fa (性质 (T) 蕴含性质 FA)
具有性质 (FH) 的群具有性质 FA。特别地，具有性质 (T) 的群具有性质 FA。
:::

::: proof
设$G$在树上作无反向作用，其有向边的集合为$E$。对边$e$，用$\bar e$表示它取相反方向的边。设$\mathcal{H}$是满足$f(\bar e) = -f(e)$和$\|f\|^2 = \frac12\sum_e f(e)^2 < \infty$的函数$f \colon E \to \mathbb{R}$构成的实希尔伯特空间。群通过$(\pi(g)f)(e) = f(g^{-1}e)$作用在这个空间上。

对两个顶点$x$和$y$，令$c(x, y) \in \mathcal{H}$在从$x$到$y$的路径上的有向边上取值$1$，在其反向边上取值$-1$，在其余边上取值$0$。于是
$$ \| c(x, y) \|^2 = d(x, y) , \qquad \pi(g)c(x, y) = c(gx, gy) , \qquad c(x, y) + c(y, z) = c(x, z) . $$
最后一个等式只需比较从$x$到$y$的路径和从$y$到$z$的路径。用过两次的边相互抵消，因为这两次的方向相反。

固定一个顶点$x$，令$b(g) = c(x, gx)$。则$b(gh) = c(x, gx) + c(gx, ghx) = b(g) + \pi(g)b(h)$，所以$b$是一个上圈。由性质 (FH)，它是有界的，并且$d(x, gx) = \|b(g)\|^2$有界。因此，$x$的轨道中任意两点之间的路径构成一棵直径有限的子树$X$，它在$G$的作用下不变。

如果$X$的直径至少为$2$，就去掉所有度数为$1$的顶点及其边。剩下的是一棵子树，它在$G$的作用下不变，直径减小了$2$。经过有限步，剩下一个顶点或一条边。作用没有反向，所以$G$固定一个顶点。最后一句话由@thm:kazh-delorme-guichardet得到，因为它的前半部分只需要一个 Kazhdan 对。
:::

::: example ex:kazh-sl2 (群 SL(2, Z))
$SL(2, \mathbb{Z})$是$\mathbb{Z}/4$与$\mathbb{Z}/6$沿$\mathbb{Z}/2$的融合积（@thm:bsth-sl2）。由@thm:bsth-fa可知，它不具有性质 FA，因此也不具有性质 (T)。它的阿贝尔化是有限的，所以@cor:kazh-abelian不能说明这一点。
:::

该推论的逆命题不成立。由第 6.8 节可知，无限群$\langle a, b \mid a^3, b^3, (ab)^3 \rangle$具有性质 FA。它有一个有限指数的子群$\mathbb{Z}^2$，因此它是可度量的（@cor:amen-solvable），不具有性质 (T)。

::: pitfall
有界轨道在希尔伯特空间或树中能给出不动点，但在一般的度量空间中不一定如此。圆上按某个角的整数倍旋转，轨道有界，却没有不动点。
:::

::: check chk:kazh-affine
1. 设$\alpha$是$\mathbb{Z}$在$\mathcal{H}$上的作用，其中$b(1) = w$，线性部分为$\pi = 1$。求$b(k)$。何时存在不动点？
2. 设$a, b \in \mathcal{H}$的距离为$2$。求集合$\{ a, b \}$的中心，以及$r$在$a$处的值，并对这两点检验@eq:kazh-two-centres。
3. 当$\|x - y\|^2 = 2 \ln 2$时，$u(x)$与$u(y)$的距离是多少？当$\|x - y\| \to \infty$时，$\langle u(x), u(y) \rangle$会怎样？
:::
