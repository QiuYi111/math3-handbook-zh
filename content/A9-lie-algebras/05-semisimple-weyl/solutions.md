---
title: 答案与解法
---

## 自我检测

::: answer chk:ssla-opening
1. $s = \operatorname{diag}(2, -1, -1)$和$n = 5E_{23}$。它们可交换，因为$s$在$e_2$和$e_3$张成的空间上取值为$-1$。
2. $\det(e - f) = 1 \neq 0$，因此它可对角化，特征值为$\pm i$。它不是幂零的。
3. $x = I + E_{12}$，分解为$I$和$E_{12}$两部分。
:::

::: answer chk:ssla-jordan
1. $\det(h + e) = -1 \neq 0$，因此$h + e$可对角化。两部分为$x_s = h + e$和$x_n = 0$。
2. $x_s = y_s + z_s$，其中各部分取自$L_1$和$L_2$。映射$\operatorname{ad}(y_s + z_s)$在两个理想上都可对角化，$\operatorname{ad}(y_n + z_n)$在每个理想上都是幂零的，$L_1$与$L_2$之间所有方括号均为$0$。由唯一性得证。
3. $(ax)_s = ax_s$，因为$ax_s$和$ax_n$具有$ax$的三个性质。
:::

::: answer chk:ssla-trace-forms
1. 三个元素两两正交，它们平方的迹分别为$2$、$-2$和$2$。因此对偶基为$\tfrac12(e + f)$、$-\tfrac12(e - f)$、$\tfrac12h$。
2. 是的，因为$x$在$V \oplus V$上作用为$0$，当且仅当它在$V$上作用为$0$。迹在两个直和项上相加，所以$\beta_{V \oplus V} = 2\beta_V$。
3. $-\tfrac12e_1$, $-\tfrac12e_2$, $-\tfrac12e_3$.
:::

::: answer chk:ssla-casimir
1. $\tfrac18m(m + 2) = 3$给出$m(m + 2) = 24$，所以$m = 4$。
2. 所有$x_i$都作用为$0$，所以$c_\beta = 0$。
3. $efv_m = 0$，$\tfrac12h^2v_m = \tfrac12m^2v_m$和$fev_m = fv_{m-1} = mv_m$。和为$\tfrac12m(m + 2)v_m$，与在$v_0$上的值相同。
:::

::: answer chk:ssla-weyl
1. $L' = L/K$是半单的，因为$L$是。因此忠实模$V$的迹形式非退化，卡西米尔元存在。又$L = [L, L]$给出$LV \subseteq W$，并表明$X$是平凡的。
2. $V = V(1) \oplus U$，其中$\dim U = 2$。所以$V$是$V(1) \oplus V(1)$或$V(1) \oplus V(0) \oplus V(0)$。
3. 是的。若$V = W \oplus U$，则商映射给出从$U$到$V/W$的同构。
:::

::: answer chk:ssla-consequences
1. 是的。首先，$x \otimes 1$和$1 \otimes x$都幂零且可交换，因此它们的和也幂零。其次，$x = x_n$在$\mathfrak{sl}_n$中，而@thm:ssla-preserve-jordan说明$x$在每个模上的作用都是幂零算子。
2. $\dim V_3 = 1$和$\dim V_1 = 3$，所以$n_3 = 1$和$n_1 = 2$。因此$V \cong V(3) \oplus V(1) \oplus V(1)$。
3. 对一切$x \in L$都有$x(v - v') = 0$。所以$v - v'$张成一个平凡子模，或者它等于$0$。若$V$除$0$外没有平凡子模，则$v$唯一。
:::

::: answer chk:ssla-limits
1. 是的。子模$W$是其与$h$的各特征子空间$V_a$的交的直和。在每个$V_a$中取$W \cap V_a$的补空间。由于$V_a$的每个子空间都不变，这些补空间的和是子模。
2. $e$把$X^2 \mapsto 0$、$XY \mapsto X^2$和$Y^2 \mapsto 2XY = 0$分别映到。$f$把$X^2 \mapsto 2XY = 0$、$XY \mapsto Y^2$和$Y^2 \mapsto 0$分别映到。所以$e = E_{12}$和$f = E_{32}$。
3. $S = \mathfrak{sl}_n(\mathbb{C})$。$\mathfrak{gl}_n(\mathbb{C})$的根是$\mathbb{C}I$，且$\mathfrak{gl}_n = \mathfrak{sl}_n \oplus \mathbb{C}I$。
:::

::: answer chk:ssla-link-a8
1. 投影把$(a, b)$映到$(a, a)$。交换的一侧与投影的复合把$(a, b)$映到$(b, b)$。平均把$(a, b)$映到$\tfrac12(a + b, a + b)$，其核为$\mathbb{C}(e_1 - e_2)$。
2. $x = \tfrac12(e - f)$和$y = -\tfrac{i}{2}(e + f)$。二者都是斜厄米的，迹为$0$，且$x + iy = \tfrac12(e - f) + \tfrac12(e + f) = e$。
3. 域中$\lvert G \rvert = p = 0$，因此不能除以它。
:::

## 练习题

::: solution exr:ssla-parts
块$\begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$的迹为$4$，行列式为$4$，因此其特征多项式为$(t - 2)^2$。令
$$ s = \operatorname{diag}(2, 2, -4), \qquad n = x - s = \begin{bmatrix} 1 & 1 & 0 \\ -1 & -1 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$
于是$n^2 = 0$。又$sn = 2n = ns$，且$s$是对角的。这些就是$x$作为矩阵的两部分。两者的迹都是$0$，因此都属于$\mathfrak{sl}_3$，由第5.2节得$x_s = s$和$x_n = n$。

$\operatorname{ad} x$的特征值就是$\operatorname{ad} s$的特征值。它们是$2, 2, -4$的差：$0$出现四次（两次来自$E_{12}, E_{21}$，两次来自迹为$0$的对角矩阵），$6$出现两次，$-6$出现两次。
:::

::: solution exr:ssla-casimir-c2
我们有$(e + f)^2 = I$、$h^2 = I$和$(e - f)^2 = -I$。所以平方的迹为$2, 2, -2$。两个不同基向量的乘积的迹为$0$：$(e + f)(e - f) = fe - ef = -h$，而$eh$和$fh$的对角元为零。因此对偶基为$\tfrac12(e + f)$、$\tfrac12h$、$-\tfrac12(e - f)$，以及
$$ c = \tfrac12(e + f)^2 + \tfrac12h^2 - \tfrac12(e - f)^2 = \tfrac12I + \tfrac12I + \tfrac12I = \tfrac32I . $$
:::

::: solution exr:ssla-line-e
$0$和$\mathbb{C}^2$都是子模，且互为补模。

对于$\mathbb{C}e$，是子模的直线由$e = E_{12}$的特征向量构成。唯一的特征值是$0$，其特征子空间为$\mathbb{C}e_1$。因此$\mathbb{C}e_1$是唯一的$1$维子模，且它没有补模。

对于$\mathfrak{b}_2$，每个子模都是$\mathbb{C}e$的子模。直线$\mathbb{C}e_1$在上三角矩阵下不变。因此子模仍是这三个，且$\mathbb{C}e_1$同样没有补模。

对于$\mathfrak{sl}_2$，每个子模仍是$\mathbb{C}e$的子模，而直线$\mathbb{C}e_1$不变，因为$fe_1 = e_2$。所以唯一的子模是$0$和$\mathbb{C}^2$，且二者都有补模。
:::

::: solution exr:ssla-cube
在$v_i \otimes v_j \otimes v_k$上，元素$h$的特征值为$\pm 1 \pm 1 \pm 1$。因此特征值为$3$和$-3$，各一次；以及$1$和$-1$，各三次。由@eq:ssla-multiplicity，$n_3 = 1$和$n_1 = 3 - 1 = 2$，而其余所有$n_m$都为$0$。所以
$$ V(1) \otimes V(1) \otimes V(1) \cong V(3) \oplus V(1) \oplus V(1) . $$
卡西米尔元在$V(3)$上为$\tfrac12 \cdot 3 \cdot 5 = \tfrac{15}{2}$，在两个模$V(1)$上为$\tfrac32$。每个特征空间的维数为$4$。
:::

::: solution exr:ssla-derivation-parts
在$x \otimes y$上，方程$Db = bD'$表示$D[x, y] = [Dx, y] + [x, Dy]$。因此它成立当且仅当$D$是导子。

令$S' = D_s \otimes 1 + 1 \otimes D_s$，$N' = D_n \otimes 1 + 1 \otimes D_n$。则$D' = S' + N'$。由$D_s$的特征向量构成的张量张成$L \otimes L$，且它们是$S'$的特征向量，因此$S'$可对角化。算子$D_n \otimes 1$和$1 \otimes D_n$幂零且可交换，所以$N'$幂零。由于$D_s$和$D_n$可交换，$S'$和$N'$也可交换。因此$S'$和$N'$是$D'$的两部分。

设$r = (\dim L)^2$。由中国剩余定理，存在多项式$p$，使得$p(t) - a$能被$(t - a)^r$整除，对$D$或$D'$的每个特征值$a$都成立。在$D$关于$a$的广义特征空间上，$p(D)$等于$a$。因此$p(D) = D_s$，同理$p(D') = S'$。

由$Db = bD'$可得对一切$i$有$D^ib = b(D')^i$，从而$p(D)b = bp(D')$。这就是$D_sb = bS'$。把第一段的结论用于$D_s$，可知算子$D_s$是导子。所以$D_n = D - D_s$也是导子。
:::

::: solution exr:ssla-casimir-commutes
设$\Phi(u \otimes v)$为映射$z \mapsto \beta(v, z)u$。由于$\beta$非退化，$v \mapsto \beta(v, \,\cdot\,)$是同构$L \to L^*$，因此$\Phi$是从$L \otimes L$到$\operatorname{End}(L)$的同构。代数$L$通过$x(u \otimes v) = [x, u] \otimes v + u \otimes [x, v]$作用在$L \otimes L$上，通过$xT = \operatorname{ad} x\, T - T\operatorname{ad} x$作用在$\operatorname{End}(L)$上。

$\Phi$与这些作用是相容的。映射$\Phi(x(u \otimes v))$把$z$映到$\beta(v, z)[x, u] + \beta([x, v], z)u$。由不变性，$\beta([x, v], z) = -\beta([v, x], z) = -\beta(v, [x, z])$。因此$z$的像是$[x, \Phi(u \otimes v)(z)] - \Phi(u \otimes v)([x, z])$，即$(x\Phi(u \otimes v))(z)$。

设$q = \sum_i x_i \otimes y_i$。由@eq:ssla-coordinates得$\Phi(q)(z) = \sum_i \beta(y_i, z)x_i = z$。因此$q$映到$\operatorname{id}$。由$x\operatorname{id} = \operatorname{ad} x - \operatorname{ad} x = 0$，且$\Phi$是单射，得$xq = 0$，即
$$ \sum_i \left([x, x_i] \otimes y_i + x_i \otimes [x, y_i]\right) = 0 . $$
线性映射$L \otimes L \to \operatorname{End}(W)$满足$u \otimes v \mapsto u_Wv_W$，把左边映到$\sum_i ([x, x_i]y_i + x_i[x, y_i]) = [x_W, c_\beta]$。因此这个交换子是$0$。
:::

::: solution exr:ssla-casimir-scalar
1. 基灵形式非退化，因此存在线性映射$T : L \to L$，使得对一切$x, y$有$\beta_V(x, y) = \kappa(Tx, y)$。两个形式都不变，所以
$$ \kappa(T[z, x], y) = \beta_V([z, x], y) = -\beta_V(x, [z, y]) = -\kappa(Tx, [z, y]) = \kappa([z, Tx], y) . $$
所以$T$与每个$\operatorname{ad} z$都可交换。$T$的特征空间是理想且不为$0$，因此它是$L$，而$T$是数$j$。在$V$上作用的核是理想且不为$L$，因此它是$0$，而$V$是忠实的。由@prop:ssla-trace-nondegenerate，$\beta_V \neq 0$，所以$j \neq 0$。
2. $c_V = c_{j\kappa} = j^{-1}c_\kappa$。因此在$V$上有$c_\kappa = jc_V = j\dim L/\dim V$。对于$V(m)$，$\beta_{V(m)} = \tfrac16m(m + 1)(m + 2)\operatorname{tr}(xy)$和$\kappa = 4\operatorname{tr}(xy)$。所以$j = \tfrac1{24}m(m + 1)(m + 2)$。于是$c_\kappa = j \cdot 3/(m + 1) = \tfrac18m(m + 2)$，如同@ex:ssla-casimir-sl2中的情形。
:::

::: solution exr:ssla-sl-n
双线性型$\operatorname{tr}(xy)$在$\mathfrak{gl}_n$上也是非退化的且不变的。在那里，$E_{ij}$的对偶基是$E_{ji}$。因此，$\mathbb{C}^n$上关于$\mathfrak{gl}_n$的卡西米尔元是
$$ \sum_{i,j} E_{ij}E_{ji} = \sum_{i,j} E_{ii} = nI . $$
现在取 $\mathfrak{gl}_n$ 的另一个基：$x_1, \dots, x_d$ 为 $\mathfrak{sl}_n$ 的一组基，以及矩阵 $I$。由于 $\operatorname{tr}(xI) = 0$ 对所有 $x \in \mathfrak{sl}_n$ 成立，且 $\operatorname{tr}(I \cdot I) = n$，其对偶基为 $y_1, \dots, y_d, \tfrac1nI$，其中 $y_i$ 是 $\mathfrak{sl}_n$ 的对偶基。Casimir 元素与基无关。因此 $nI = c + \tfrac1nI$，且 $c = (n - \tfrac1n)I = \frac{n^2 - 1}{n}I$。对于 $n = 3$，这等于 $\tfrac83I$。
:::

::: solution exr:ssla-codim-one
如同正文所述，$LV \subseteq W$。若 $\dim V = 1$，则 $W = 0$ 且 $X = V$。设 $\dim V > 1$，并假设该引理对所有维数更小的模、在所有半单代数上都成立。若 $L$ 在 $V$ 上作用为 $0$，取任意一个补空间。

否则，设 $K \neq L$ 为作用的核。代数 $L/K$ 是半单的，且具有相同的子模，因此可假设 $V$ 是忠实的。设 $c = c_V$ 和 $N = \dim V$。由算子作用下空间的分解，
$$ V = V_0 \oplus V_1, \qquad V_0 = \ker c^N, \quad V_1 = \operatorname{im} c^N . $$
两者都是子模，因为 $c$ 与 $L$ 可交换。$c$ 的迹是 $\dim L \neq 0$，所以 $c$ 不是幂零的，且 $V_1 \neq 0$。由 $cV \subseteq W$ 得 $V_1 \subseteq W$。

所以 $V_0 \not\subseteq W$，否则 $W = V$。于是 $W \cap V_0$ 在 $V_0$ 中的余维是 $1$，且 $\dim V_0 < \dim V$。由归纳法，$V_0 = (W \cap V_0) \oplus X$，其中 $X$ 是维数为 $1$ 的平凡子模。由于 $X \cap W \subseteq X \cap (W \cap V_0) = 0$ 且 $\dim W + \dim X = \dim V$，我们有 $V = W \oplus X$。
:::

::: solution exr:ssla-converse
由 @prop:nsol-no-abelian，只需证明 $L$ 没有阿贝尔理想 $I \neq 0$。假设它有一个这样的理想。伴随模含有子模 $I$，因此 $L = I \oplus J$，其中 $J$ 是伴随模的子模，即理想。于是 $L/J \cong I$ 是阿贝尔的。设 $\lambda : L \to \mathbb{C}$ 是满足 $\lambda(J) = 0$ 和 $\lambda \neq 0$ 的线性映射。由于 $[L, L] \subseteq J$，对所有 $x, y$ 有 $\lambda([x, y]) = 0$。

按 $\lambda(x)E_{12}$ 让 $x \in L$ 作用在 $\mathbb{C}^2$ 上。这些算子彼此可交换，且 $[x, y]$ 的作用是 $0$。所以 $\mathbb{C}^2$ 是一个模。对满足 $\lambda(x) = 1$ 的 $x$，其作用是乘以 $E_{12}$，所以由 @ex:ssla-no-complement，$\mathbb{C}e_1$ 没有补空间。矛盾。
:::

::: solution exr:ssla-compute-sl3
取 `l := algebras.SL(3)` 和模 `c3 := casimir.Natural(l)`。则 `q, _ := casimir.Dual(casimir.Gram(c3))` 是对偶基的矩阵。矩阵 `casimir.Casimir(q, c3)` 是 $\tfrac83$ 乘以 $3$ 阶单位矩阵。矩阵 `casimir.Casimir(q, casimir.Adjoint(l))` 是 $6$ 乘以 $8$ 阶单位矩阵。函数 `casimir.Scalar` 检验这两项。包中的测试 `TestCasimirSL3` 也做同样的检验。若形式的矩阵取 `casimir.Gram(casimir.Adjoint(l))`，第二个标量变为 $1$。
:::

::: solution exr:ssla-lean
```lean
import Mathlib

example (K V : Type*) [Field K] [PerfectField K] [AddCommGroup V] [Module K V]
    [FiniteDimensional K V] (f : Module.End K V) :
    ∃ s n : Module.End K V, s.IsSemisimple ∧ IsNilpotent n ∧ Commute s n ∧ f = s + n := by
  obtain ⟨n, hn, s, hs, hnil, hss, h⟩ := f.exists_isNilpotent_isSemisimple
  refine ⟨s, n, hss, hnil, ?_, h.trans (add_comm n s)⟩
  exact Algebra.commute_of_mem_adjoin_singleton_of_commute hn
    (Algebra.commute_of_mem_adjoin_self hs).symm
```

Mathlib 的定理在由 $f$ 生成的代数中给出 $n$ 和 $s$，其中 $f = n + s$。这里 `hn` 和 `hs` 表明它们属于这个代数。与 $f$ 可交换的元素与 $f$ 的每个多项式都可交换。我们用了两次：先是 $s$ 与 $f$ 可交换，进而 $s$ 与 $n$ 可交换。
:::

::: solution exr:ssla-weyl
设 $W \subseteq V$ 是子模，$\pi : V \to W$ 是线性投影。满足 $\varphi|_W = 0$ 的 $\varphi \in \operatorname{Hom}(V, W)$ 构成的空间 $\mathcal{W}$ 是子模：对 $\varphi \in \mathcal{W}$ 和 $w \in W$，有 $(x\varphi)(w) = x\varphi(w) - \varphi(xw) = 0$。

令 $\delta(x) = x\pi$ 属于 $\operatorname{Hom}(V, W)$。对 $w \in W$，有 $(x\pi)(w) = x\pi(w) - \pi(xw) = xw - xw = 0$。所以 $\delta$ 是线性映射 $L \to \mathcal{W}$。由于 $\operatorname{Hom}(V, W)$ 是模，$\delta([x, y]) = [x, y]\pi = x(y\pi) - y(x\pi) = x\delta(y) - y\delta(x)$。对模 $\mathcal{W}$ 用 @prop:ssla-whitehead，存在 $\varphi \in \mathcal{W}$，使得对所有 $x \in L$ 有 $x\pi = x\varphi$。

设 $\psi = \pi - \varphi$。则对所有 $x$，$x\psi = 0$，所以 $\psi : V \to W$ 是模同态。又 $\psi|_W = \pi|_W - 0 = \operatorname{id}_W$。所以 $V = W \oplus \ker \psi$，且 $\ker \psi$ 是子模。

如同正文所述，由对 $\dim V$ 的归纳可得不可约子模的分解。该论证不是循环论证，因为 @prop:ssla-whitehead 的证明只用了 @lem:ssla-codim-one。
:::

::: solution exr:ssla-preserve-jordan
设 $L' = \varphi(L)$，并设 $\varphi(x) = s + n$ 是 $V$ 上的 Jordan–Chevalley 分解。由 @eq:ssla-ad-parts，$\operatorname{ad} s$ 和 $\operatorname{ad} n$ 是 $\operatorname{ad} \varphi(x)$ 在 $\mathfrak{gl}(V)$ 上的两部分。它们是 $\operatorname{ad} \varphi(x)$ 的多项式，所以把 $L'$ 映入 $L'$。因此，在 $L'$ 上，它们就是 $\operatorname{ad} \varphi(x)$ 限制在 $L'$ 上的两部分。

算子 $\operatorname{ad} \varphi(x_s)$ 和 $\operatorname{ad} \varphi(x_n)$ 也把 $L'$ 映入 $L'$，且和为 $\operatorname{ad} \varphi(x)$。它们可交换。第一个在 $L'$ 上可对角化，因为 $\varphi$ 把 $\operatorname{ad} x_s$ 的一组特征向量基映成特征向量，或是 $0$，而这些向量张成 $L'$。第二个在 $L'$ 上幂零，因为 $\operatorname{ad} x_n$ 幂零。由唯一性，$\operatorname{ad} s$ 与 $\operatorname{ad} \varphi(x_s)$ 在 $L'$ 上一致。所以 $a = s - \varphi(x_s)$ 与 $L'$ 可交换。

设 $W$ 是 $V$ 的不可约子模。算子 $s$ 是 $\varphi(x)$ 的多项式，所以 $aW \subseteq W$。由于 $a$ 与 $L'$ 可交换，$a|_W$ 的每个特征空间都是子模，且 $a|_W$ 是一个数。它的迹是 $\operatorname{tr}(\varphi(x)|_W) - \operatorname{tr}(n|_W) - \operatorname{tr}(\varphi(x_s)|_W)$。第一项和第三项的迹是 $0$，因为 $L = [L, L]$；第二项为零，因为 $n$ 幂零。所以 $a|_W = 0$。由 @thm:ssla-weyl，$V$ 是不可约子模的和，所以 $a = 0$。由此得到 $s = \varphi(x_s)$ 和 $n = \varphi(x) - s = \varphi(x_n)$。
:::

::: solution exr:ssla-whitehead
1. 设 $u = \sum_i x_i\delta(y_i)$，其中对偶基关于 $\beta_V$，并设 $x \in L$。我们使用 $x\delta(y_i) = \delta([x, y_i]) + y_i\delta(x)$：
$$ xu = \sum_i [x, x_i]\delta(y_i) + \sum_i x_i(x\delta(y_i)) = \sum_i [x, x_i]\delta(y_i) + \sum_i x_i\delta([x, y_i]) + \sum_i x_iy_i\delta(x) . $$
利用 $[x, x_i] = \sum_j a_{ij}x_j$ 和 $[x, y_i] = -\sum_j a_{ji}y_j$，前两个和分别为 $\sum_{i,j} a_{ij}x_j\delta(y_i)$ 和 $-\sum_{i,j} a_{ji}x_i\delta(y_j)$。它们相互抵消。第三个和是 $c_V\delta(x) = \lambda\delta(x)$。由 @prop:ssla-casimir-scalar，得 $\lambda = \dim L/\dim V \neq 0$。所以 $\delta(x) = x(\lambda^{-1}u)$。
2. 设 $V$ 不可约。若 $V$ 是平凡的，则对所有 $x, y$，$\delta([x, y]) = 0$。由于 $L = [L, L]$，$\delta = 0$，于是 $v = 0$ 也成立。

   现在设 $V$ 不可约且非平凡，设 $K$ 为作用的核。由 @lem:kill-split，$L = K \oplus K^{\perp}$，其中理想为 $K$ 和 $K^{\perp}$，且 $L' = K^{\perp}$ 是半单的。$V$ 是 $L'$ 的忠实不可约模。由第一部分，存在 $v \in V$，使得对所有 $y \in L'$ 有 $\delta(y) = yv$。映射 $\delta'(x) = \delta(x) - xv$ 满足与 $\delta$ 相同的方程，且在 $L'$ 上是 $0$。对 $x \in K$ 和 $y \in L'$，有 $[x, y] = 0$。所以 $0 = \delta'([x, y]) = x\delta'(y) - y\delta'(x) = -y\delta'(x)$。所以 $L'$，于是 $L$ 在 $\delta'(x)$ 上作用为 $0$。$L$ 作用为 $0$ 的向量构成一个不是 $V$ 的子模，所以它是 $0$。因此对所有 $x \in L$，有 $\delta'(x) = 0$ 和 $\delta(x) = xv$。

   对一般的 $V$，我们对 $\dim V$ 施归纳。情形 $V = 0$ 以及 $V$ 不可约的情形已完成。否则，设 $U$ 是满足 $0 \neq U \neq V$ 的子模。从 $L$ 到 $V/U$ 的映射 $x \mapsto \delta(x) + U$ 满足 @eq:ssla-cocycle。由归纳，存在 $v_1 \in V$，使得对所有 $x$ 有 $\delta(x) - xv_1 \in U$。从 $L$ 到 $U$ 的映射 $x \mapsto \delta(x) - xv_1$ 也满足 @eq:ssla-cocycle。由归纳，它为 $x \mapsto xv_2$，其中 $v_2 \in U$。所以 $\delta(x) = x(v_1 + v_2)$。
:::

::: solution exr:ssla-so4
*不可约。* 设 $S = V(m) \otimes V(n)$，并设 $W \neq 0$ 是子模。元素 $(h, 0)$ 和 $(0, h)$ 在基 $v_i \otimes v_j$ 下是对角的，特征值对为 $(m - 2i, n - 2j)$。这些特征值对互不相同。所以 $W$ 由其中一些向量 $v_i \otimes v_j$ 张成（见 @thm:inv-simultaneous-diagonal）。设 $v_i \otimes v_j \in W$。元素 $(e, 0)$ 把它映到 $(m - i + 1)v_{i-1} \otimes v_j$，其系数对 $i \ge 1$ 不为 $0$。元素 $(0, e)$ 对 $j$ 起同样作用。所以 $v_0 \otimes v_0 \in W$。接着 $(f, 0)$ 和 $(0, f)$ 给出所有 $v_i \otimes v_j$。所以 $W = S$。

*不同构。* $(h, 0)$ 在 $S$ 上的最大特征值是 $m$，而 $(0, h)$ 的最大特征值是 $n$。所以该模决定了 $m$ 和 $n$。

*每一种。* 设 $V$ 是不可约 $L$-模。我们用 $a$ 和 $b$ 表示 $(a, 0)$ 和 $(0, b)$ 的作用。作为 $A$-模，$V$ 有一个不可约子模，同构于某个 $S = V(m)$（@thm:sltw-classification）。设 $H$ 为 $A$-模同态 $\varphi : S \to V$ 构成的空间。它不为 $0$。对 $b \in B$ 和 $\varphi \in H$，令 $(b\varphi)(s) = b\varphi(s)$。这仍在 $H$ 中，因为 $a$ 和 $b$ 在 $V$ 上可交换。所以 $H$ 是 $B$-模。映射
$$ \varepsilon : S \otimes H \to V, \qquad \varepsilon(s \otimes \varphi) = \varphi(s) $$
是一个$L$-模同态：$\varepsilon(as \otimes \varphi + s \otimes b\varphi) = \varphi(as) + b\varphi(s) = (a + b)\varphi(s)$。设$H' \subseteq H$是不可约的$B$-子模，因此$H' \cong V(n)$对某个$n$成立。由第一部分可知，$S \otimes H' \cong V(m) \otimes V(n)$是不可约的。在$\varepsilon$上，它不是$0$，因为当$\varphi \neq 0$时，存在$s$使得$\varphi(s) \neq 0$成立。所以$\varepsilon$在$S \otimes H'$上的核是$0$，像是一个不是$0$的$V$的子模。因此它是$V$，且$V \cong V(m) \otimes V(n)$。
:::

::: solution exr:ssla-casimir-waerden
我们用 $\gamma_m = \tfrac12m(m + 2)$ 表示 $c$ 在 $V(m)$（@prop:sltw-c-scalar）上的取值。由 @prop:ssla-casimir-commutes 知，$c$ 在每个模上都与 $\mathfrak{sl}_2$ 可交换。

1. 数$\gamma_m$和$\gamma_n$不同。由于$c$在$V/W$上是$\gamma_n$，所以$(c - \gamma_n)V \subseteq W$，从而$(c - \gamma_m)(c - \gamma_n) = 0$在$V$上成立。于是$V = V' \oplus V''$，其中$V' = \ker(c - \gamma_m)$，$V'' = \ker(c - \gamma_n)$，且两者都是子模。我们有$W \subseteq V'$。算子$c$在$V$上的特征值为$\gamma_m$，恰好出现$\dim W$次，因为在$V/W$上它是$\gamma_n$。所以$V' = W$，且$V''$是补子模。
2. 首先给出公式。由$hf = f(h - 2)$得$hf^j = f^j(h - 2j)$。对于$k \ge 1$和$ev = 0$，
$$ ef^kv = \sum_{i=0}^{k-1} f^i[e, f]f^{k-1-i}v = \sum_{i=0}^{k-1} f^{k-1}(h - 2(k - 1 - i))v = kf^{k-1}(h - (k - 1))v . $$
对于$k = m + 1$，这就是所证的结论。

   在$W$和$V/W$上，算子$h$的特征值是$m, m - 2, \dots, -m$，每个仅出现一次。因此在$V$上，这些特征值每个都是特征值，其广义特征空间维数为$2$，且没有其他特征值。设$E$为$m$的广义特征空间。由于$(h - a - 2)e = e(h - a)$，$e$将$a$的广义特征空间映射到$a + 2$的广义特征空间中。同样地，$f$也将它映射到$a - 2$的广义特征空间中。所以$eE = 0$和$f^{m+1}E = 0$。对于$v \in E$，该公式给出$f^m(h - m)v = 0$。向量$(h - m)v$位于$W \cap E$中，因为$h$在直线$(E + W)/W$上是$m$的。这个空间是$v_0 \in W \cong V(m)$的直线，且$f^mv_0 = m!\,v_m \neq 0$。所以$(h - m)v = 0$，且$h$在$E$上是对角化的。

   取 $v \in E$与$v \notin W$。然后得到$ev = 0$、$hv = mv$和$f^{m+1}v = 0$。令$U$为$v, fv, \dots, f^mv$的张成空间。它在$f$和$h$下不变。由公式$ef^kv = k(m - k + 1)f^{k-1}v$，它也在$e$下不变。因此$U$是一个子模。它在$V/W$中的像不是$0$，所以它是不可约模$V/W$的全部。由于$\dim U \le m + 1 = \dim V/W$，映射$U \to V/W$是同构。因此$U \cap W = 0$和$V = W \oplus U$。
3. 我们对$\dim V$进行归纳，证明$V$是若干不可约子模的和。对于$V = 0$或$V$情形，此结论成立。否则，设$W$为一个不可约子模。由归纳法可知，$V/W$是若干不可约子模$V_i/W$的和，其中$W \subseteq V_i \subseteq V$。由@thm:sltw-classification知，$W$与$V_i/W$分别同构于模$V(m)$和$V(n)$。由第1、2部分可知，$V_i = W \oplus U_i$中$U_i \cong V_i/W$为不可约模。因此，$V = W + \sum_i U_i$是若干不可约子模的和。由@thm:ssm-equivalent知，$V$的每一个子模都有补模。
:::

::: solution exr:ssla-weyl-su2
1. 设$(\ ,\ )$为定义在$V$上的任意埃尔米特内积，并定义
$$ \langle v, w \rangle = \int (\Phi(g^{-1})v, \Phi(g^{-1})w)\,dg . $$
积分内的函数是连续的。其形式在其中一个变量上是线性的，在另一个变量上是共轭线性的，正如$(\ ,\ )$所示。对于$v \neq 0$，函数$(\Phi(g^{-1})v, \Phi(g^{-1})v)$在紧致群$G$上是正的且连续的。因此它至少为某个$\epsilon > 0$，并且$\langle v, v \rangle \ge \epsilon$。因此这是一个内积。设$F(g)$为$v$和$w$积分内的函数。对于$u \in G$，有$\Phi(g^{-1})\Phi(u) = \Phi((u^{-1}g)^{-1})$。所以$\langle \Phi(u)v, \Phi(u)w \rangle = \int F(u^{-1}g)\,dg = \int F(g)\,dg = \langle v, w \rangle$。
2. 设 $x \in \mathfrak{su}_2$。则对实数 $t$有 $\exp(tx) \in G$，且 $\langle \exp(tx_V)v, \exp(tx_V)w \rangle = \langle v, w \rangle$。在 $t = 0$ 处的导数为
$$ \langle xv, w \rangle + \langle v, xw \rangle = 0 . $$
所以 $x_V$ 是斜埃尔米特的。设 $W$ 是 $V$ 的一个子模，$W^{\perp}$ 是其关于 $\langle\ ,\ \rangle$ 的正交补空间。对于 $v \in W^{\perp}$、$w \in W$ 和 $x \in \mathfrak{su}_2$、$\langle xv, w \rangle = -\langle v, xw \rangle = 0$，由于 $xw \in W$。因此 $xW^{\perp} \subseteq W^{\perp}$。空间 $W^{\perp}$ 是一个复子空间，因此它也对 $ix$ 不变。由 @eq:ssla-su2 知，它对 $\mathfrak{sl}_2(\mathbb{C})$ 也不变。因此 $W^{\perp}$ 是 $W$ 的一个补空间。
3. 矩阵$ih = \operatorname{diag}(i, -i)$属于$\mathfrak{su}_2$。因此$ih_V$是斜埃尔米特矩阵，而$h_V$是埃尔米特矩阵。埃尔米特算子可对角化，且其特征值为实数。此外，$\exp(2\pi ih) = \operatorname{diag}(e^{2\pi i}, e^{-2\pi i}) = I$在$G$中，因此$\exp(2\pi ih_V) = \Phi(I) = \operatorname{id}$。若$a$是$h_V$的特征值，则$e^{2\pi ia} = 1$。所以$a$是整数。
:::
