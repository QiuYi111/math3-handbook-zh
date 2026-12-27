---
title: 答案与解法
---

## 自我检测

::: answer chk:pbw-opening
1. $xyx = y(x + 1)x = yx^2 + yx$ 和 $x^2y^2 = y^2(x + 2)^2 = y^2x^2 + 4y^2x + 4y^2$。
2. 多项式代数$k[x]$。所有括号都是$0$；而当$L = kx$时，$T(L)$已经是$k[x]$。
3. $\rho(x) = \rho(y) = 0$和$\rho(z) = 1$。$k$中的乘积可交换，因此该法则要求$\rho([M, M]) = 0$，而$[M, M]$由$x$和$y$张成。
:::

::: answer chk:pbw-universal
1. $F(\iota([x, y])) = F(\iota(x))F(\iota(y)) - F(\iota(y))F(\iota(x)) = 0$，因为$k$是可交换的。
2. 同理，由$S(ef) = S(f)S(e) = (-f)(-e) = fe$$S(fe) = ef$和$S(h^2) = h^2$，所以$S$确定了$ef + fe + \tfrac12h^2$。
3. 由@ex:pbw-counit的标量$\varepsilon(u)$可得。两个映射$u \mapsto \varepsilon(u)\,\mathrm{id}$和作用都是代数同态，且它们在$\iota(L)$上一致。
:::

::: answer chk:pbw-filtrations
1. $xy - yx - y = 0$ 在 $U(L)$ 中。因此该元素是 $2yx^2$。在特征不等于 $2$ 时，其首项是 $2\bar y\bar x^2$，次数为 $3$。在特征为 $2$ 时，该元素是 $0$，没有首项。
2. $n = 8$给出$\binom91 = 9$和$\binom{10}2 = 45$。
3. $\operatorname{gr}_0 A = k$，$\operatorname{gr}_1 A = A/k$由$t$的类张成，并且对$p \ge 2$有$\operatorname{gr}_p A = 0$。因此$\operatorname{gr} A \cong k[t]/(t^2)$，其中$t$在次数$1$上。
:::

::: answer chk:pbw-theorem
1. 空间$U_2(L)$的维数是$\binom42 = 6$，七个元素之间的唯一关系是$xy - yx = y$。因此你可以省略$xy$、$yx$和$y$中的一个，而其他元素则不能省略。
2. 把$x, y$扩充为$L$的基，并让它们排在$x < y$顺序的相应位置。于是$xy$是有序单项式，所以它不是$0$。设$a\,xy + b\,yx = 0$。这表示$(a + b)xy - b[x, y] = 0$。$[x, y]$是长度为$1$的有序单项式的线性组合。所以$a + b = 0$且$b[x, y] = 0$。因此，$xy$和$yx$线性无关当且仅当$[x, y] \neq 0$；否则它们相等。
3. 在$(C_p)$中$i = j$的情形下，以及由$[x, x] = 0$可推出$[x_j, x_i] = -[x_i, x_j]$。
:::

::: answer chk:pbw-sl2
1. $hf = f(h - 2)$给出$h^2f = f(h - 2)^2 = fh^2 - 4fh + 4f$。而$eh = (h - 2)e$给出$eh^2 = (h - 2)^2e = h^2e - 4he + 4e$。
2. 在$V(2)$上，元素$c$作用为$\tfrac12 \cdot 2 \cdot 4 = 4$，因此$c^2 - 4c$作用为$0$。但$c^2 - 4c \neq 0$，因为$c$和$c^2$线性无关。
3. 元素$h$：它与自身可交换，但$[h, e] = 2e \neq 0$。另一个是$fe$。
:::

::: answer chk:pbw-free
1. 维数为$1$的空间$kx$，带括号$0$。它具有泛性质：$x$可以映到$M$的任意元素。
2. $\ell_1 = 3$，$\ell_2 = \tfrac12(9 - 3) = 3$和$\ell_3 = \tfrac13(27 - 3) = 8$。
3. $y(xy - yx) - (xy - yx)y = 2yxy - yyx - xyy$.
:::

::: answer chk:pbw-relations
1. $2$维非交换李代数。$x$和$y$的类张成它，而@ex:pbw-affine的代数满足该关系。
2. 这些关系得出$x = [x, y] = y$。因此$x = [x, x] = 0$和$y = 0$。
3. $k\langle x, y \rangle/(xy - yx) = k[x, y]$，由@prop:pbw-relations-envelope得出。
:::

::: answer chk:pbw-limits
1. $[h, e] = 2e = 0$且$[h, f] = -2f = 0$，$h$与自身对易。所以$h$与生成元对易。
2. $y^p$和$x^p - x$。我们有$(\operatorname{ad} y)^2 = 0$在$L$上，所以$(\operatorname{ad} y)^p = 0$。而$\operatorname{ad} x$的特征值是$0$和$1$，所以$(\operatorname{ad} x)^p = \operatorname{ad} x$。现在使用@lem:pbw-p-power。
3. 由@eq:pbw-weight得$[h, e^m] = 2m\,e^m$。在特征$0$下，这不等于$0$。
:::

## 习题

::: solution exr:pbw-ef2
由@eq:pbw-eff，$f^2e = ef^2 - 2fh + 2f$。在新的顺序中，$fh$是错误的，且$fh = hf + 2f$。所以
$$ f^2e = ef^2 - 2hf - 4f + 2f = ef^2 - 2hf - 2f . $$
直接由规则得：$f^2e = f(ef - h) = (ef - h)f - fh = ef^2 - hf - (hf + 2f)$。结果相同。
:::

::: solution exr:pbw-dims
由@eq:pbw-dimension与$n = 3$可知，其维数为$\binom{p+3}{3} = \tfrac16(p + 1)(p + 2)(p + 3)$。对于$p = 0, \dots, 5$，这是$1, 4, 10, 20, 35, 56$。不含$h$的单项式是$f^ae^c$，且具有$a + c \le 5$。这样的单项式共有$\binom{5+2}{2} = 21$个。
:::

::: solution exr:pbw-abelian
如果所有括号都是$0$，则$J$由元素$x \otimes y - y \otimes x$生成。这是定义$S(L)$（@def:talg-symmetric-algebra）中的理想，所以$U(L) = S(L)$。

反之，设$U(L)$是可交换的。则对所有$x, y \in L$有$\iota([x, y]) = \iota(x)\iota(y) - \iota(y)\iota(x) = 0$。由@cor:pbw-injective知$\iota$是单射，所以$[x, y] = 0$。
:::

::: solution exr:pbw-affine
取顺序 $y < x$。根据PBW定理，每个元素都是 $z = \sum_b y^bg_b(x)$，且具有唯一的多项式 $g_b$。设 $z$ 为中心元素。由 @eq:pbw-affine $xy^b = y^b(x + b)$，所以
$$ 0 = [x, z] = \sum_b b\, y^bg_b(x) . $$
在特征 $0$ 下，这给出 $g_b = 0$ 对 $b \ge 1$ 成立。于是 $z = g(x)$，其中 $g = g_0$。接下来，$g(x)y = yg(x + 1)$。所以 $0 = [z, y] = y\bigl(g(x + 1) - g(x)\bigr)$，且 $g(x + 1) = g(x)$。于是 $g(m) = g(0)$ 对所有整数 $m \ge 0$ 成立。多项式 $g - g(0)$ 有无穷多个零点，所以 $g$ 是常数。因此 $z \in k$。标量都是中心元，所以中心是 $k$。
:::

::: solution exr:pbw-weyl-quotient
*同构*。线性映射 $p \mapsto \partial$、$q \mapsto x$、$z \mapsto 1$保持括号结构，因为 $\partial x - x\partial = 1$ 和 $1$ 是中心元。因此它可推广为一个同态 $F \colon U(H) \to A_1(k)$。它是满射，且 $F(z - 1) = 0$。所以它给出一个同态 $U(H)/(z - 1) \to A_1(k)$。对于阶数 $q < p < z$，单项式 $q^ap^bz^c$ 是 $U(H)$ 的一组基。在商代数 $z = 1$ 中，$q^ap^b$ 的类张成该代数。它们映射到 $x^a\partial^b$，而这些算子由 @ex:pbw-weyl-graded 知是线性无关的。因此该同态是单射的。

*幂零作用。* 设 $V$ 是一个有限维的 $\mathbb{C}$ 模。它是由 $z$ 的广义特征空间 $V_\lambda$ 的直和构成的。算子 $p$ 和 $q$ 与 $z$ 可交换，因此将 $V_\lambda$ 映射到自身。在 $V_\lambda$ 上，$z = pq - qp$ 的迹为 $0$。它也是 $\lambda \dim V_\lambda$。因此 $V_\lambda = 0$ 对于 $\lambda \neq 0$ 成立。因此 $V = V_0$，且 $z$ 在其上是幂零的。
:::

::: solution exr:pbw-modules
1. 由@thm:talg-universal可知，映射$\rho \colon L \to \operatorname{End}(V)$可延拓为同态$\tilde\rho \colon T(L) \to \operatorname{End}(V)$。它把$x \otimes y - y \otimes x - [x, y]$送到$\rho(x)\rho(y) - \rho(y)\rho(x) - \rho([x, y]) = 0$。因此它把$J$送到$0$，于是$T(L)/J = U(L)$作用于$V$，其中每个$\iota(x)$通过$\rho(x)$作用。这些元素生成$U(L)$，所以没有其他作用具有这一性质。反之，一个左$U(L)$-模可通过$xv = \iota(x)v$成为$L$-模，依据是@eq:pbw-iota。对于命题的第2部分，与生成元$\iota(x)$相容的子空间或线性映射，也与$U(L)$中所有的元素相容，反之亦然。
2. 子空间$U(L)v$包含$v = 1v$，且对$L$封闭。一个包含$v$的子模对$U(L)$封闭，因此包含$U(L)v$。映射$u \mapsto uv$是$U(L)$到$U(L)v$的同态。其核$I$是一个左理想，所以$U(L)v \cong U(L)/I$。

对于$V(1)$，我们有$ev_0 = 0$、$hv_0 = v_0$和$f^2v_0 = 0$。因此$I$包含由$e$、$h - 1$和$f^2$生成的左理想$I'$。我们断言$I = I'$。在模$I'$的意义下，当$c \ge 1$时，基元素$f^ah^be^c$为$0$。对于$c = 0$，它同余于$f^a$，因为$h^b - 1$是$h - 1$的左倍数。且$f^a \in I'$对$a \ge 2$成立。因此$U/I'$由$1$和$f$的类张成。其商$U/I \cong V(1)$的维数为$2$。所以$I = I'$，且$I$由$e$、$h - 1$和$f^2$生成。
:::

::: solution exr:pbw-surjection
设$A_p$是由至多$p$个$V$中元素的乘积张成的空间。于是$A_0 = k$，且$A_1 = k + V$。设$\bar v$是$v \in V$在$\operatorname{gr}_1 A$中的类。$v_1 \cdots v_p$在$\operatorname{gr}_p A$中的类是$\bar v_1 \cdots \bar v_p$，所以$\bar v$生成$\operatorname{gr} A$。由假设$vw - wv \in A_1$，故$\bar v\bar w - \bar w\bar v = 0$在$A_2/A_1$中。因此$\operatorname{gr} A$是交换的，且$v \mapsto \bar v$可延拓为从$S(V)$满射到$\operatorname{gr} A$的同态。

对于$A = M_2(k)$和$V = \mathfrak{sl}_2(k)$，假设成立，因为交换子的迹为$0$。在特征不为$2$时，单位矩阵的迹为$2 \neq 0$，所以$k \cap V = 0$。因此$\dim A_1 = 1 + 3 = 4$和$A_1 = A$。所以$\operatorname{gr}_0 A = k$、$\operatorname{gr}_1 A \cong V$，且对$p \ge 2$有$\operatorname{gr}_p A = 0$。因此$\operatorname{gr} A = k \oplus V$，其中$V \cdot V = 0$。它是$k[f, h, e]$模掉所有不含次数为$0$和$1$的项的多项式的商。
:::

::: solution exr:pbw-efk
由$hf = fh - 2f = f(h - 2)$利用它$j$次可得$h^jf = f(h - 2)^j$。因此对每个多项式$g$都有$g(h)f = fg(h - 2)$，且$g(h)f^r = f^rg(h - 2r)$。

在和 $\sum_{i=0}^{k-1} f^i(ef - fe)f^{k-1-i}$ 中，项 $f^ief^{k-i}$ 成对相消，剩下 $ef^k - f^ke$。利用 $[e, f] = h$ 和 $r = k - 1 - i$，
$$ [e, f^k] = \sum_{i=0}^{k-1} f^ihf^{k-1-i} = \sum_{r=0}^{k-1} f^{k-1}(h - 2r) = f^{k-1}\bigl(kh - k(k - 1)\bigr) = kf^{k-1}(h - k + 1) . $$
:::

::: solution exr:pbw-e2f
1. 矩阵的转置将 $e \mapsto f$、$f \mapsto e$ 和 $h \mapsto h$ 映射。它满足 $(xy)^T = y^Tx^T$，因此满足 $[x, y]^T = [y^T, x^T]$。所以 $x \mapsto \iota(x^T)$ 是从 $\mathfrak{sl}_2$ 到 $U(\mathfrak{sl}_2)^{\mathrm{op}}$ 的李代数同态，该代数的乘积为 $u * v = vu$。由 @thm:pbw-universal 可知，它可扩展为同态 $\tau \colon U(\mathfrak{sl}_2) \to U(\mathfrak{sl}_2)^{\mathrm{op}}$。因此 $\tau(uv) = \tau(v)\tau(u)$。映射 $\tau \circ \tau$ 是一个保持 $e$、$f$、$h$ 的同态，因此它是恒等映射，且 $\tau$ 是双射。
2. 我们把$\tau$应用到$ef^k - f^ke = kf^{k-1}(h - k + 1)$上。左边变为$e^kf - fe^k$。所以
$$ e^kf - fe^k = k(h - k + 1)e^{k-1} . $$
对于$k = 2$而言，这就是$2(h - 1)e = 2he - 2e$，如同@eq:pbw-eef。
:::

::: solution exr:pbw-products
1. 对于$x, y \in L$，元素$x \otimes 1$和$1 \otimes y$可交换。因此$x \otimes 1 + 1 \otimes x$与$y \otimes 1 + 1 \otimes y$的交换子是$[x, y] \otimes 1 + 1 \otimes [x, y]$。由@thm:pbw-universal可知，同态$\Delta$存在。在$V \otimes W$上，元素$x \in L$的作用为$x \otimes 1 + 1 \otimes x = \Delta(x)$（@prop:lalg-new-modules）。所以$u \mapsto \Delta(u)$和$U(L)$的作用是两个同态$U(L) \to \operatorname{End}(V \otimes W)$，它们在$L$上一致。因此它们相等。
2. $\Delta(x)$的两项可交换，因此二项式定理给出
$$ \Delta(x^m) = (x \otimes 1 + 1 \otimes x)^m = \sum_{i=0}^{m} \binom mi x^i \otimes x^{m-i} . $$
对于$a = (a_1, \dots, a_n)$置入$x^{(a)} = \frac{x_1^{a_1}}{a_1!} \cdots \frac{x_n^{a_n}}{a_n!}$。在特征$0$下，这些元素是$U(L)$的一组基，根据PBW定理。公式$\Delta(x^m)$除以$m!$，其前面的系数为$1$，对应于$\frac{x^i}{i!} \otimes \frac{x^{m-i}}{(m-i)!}$。按顺序乘上$n$个字母：
$$ \Delta(x^{(a)}) = \sum_{b + c = a} x^{(b)} \otimes x^{(c)} . $$
设 $u = \sum_a u_ax^{(a)}$。产物 $x^{(b)} \otimes x^{(c)}$是 $U(L) \otimes U(L)$的一组基。在 $\Delta'(u)$中，$x^{(b)} \otimes x^{(c)}$的系数是 $u_{b+c}$，当 $b \neq 0$且 $c \neq 0$时。它为 $0$，当且仅当 $b$、$c$中恰好一个为 $0$。对于 $b = c = 0$，它是 $u_0 - u_0 - u_0 = -u_0$。因此，$\Delta'(u) = 0$当且仅当对每一个是两个非零向量之和的 $a$，都有 $u_0 = 0$和 $u_a = 0$。这些是具有 $a$的 $a_1 + \dots + a_n \ge 2$。剩下的问题是 $u = \sum_i u_ix_i \in L$。
:::

::: solution exr:pbw-compute-sl3
`Count`与$d = 8$结合，并利用界$4$得到$1, 9, 45, 165, 495$。这些是$\binom88$、$\binom98$、$\binom{10}8$、$\binom{11}8$和$\binom{12}8$。测试`TestCount`对它们进行比较。

第二部分取字$x_ix_jx_l$。第一种方法先对$x_ix_j$调用`Rewrite`，再乘以$x_l$，然后再次调用`Rewrite`。第二种方法从$x_jx_l$开始，从左边乘以$x_i$。测试`TestAssociative`检验对所有$512$个三元组，两种结果都一致。由@thm:pbw-theorem可知这必然成立，因为这些元素在$U(\mathfrak{sl}_3)$中全都相等。该计算证实了括号表：如果交错表违反雅可比恒等式，那么对某些三元组两种结果会不同。
:::

::: solution exr:pbw-lean
映射`UniversalEnvelopingAlgebra.ι K`是李代数同态。所以`LieHom.map_lie`把它移入括号内，而`Ring.lie_def`把环的括号写成交换子。

```lean
import Mathlib

attribute [local instance 100] LieRing.ofAssociativeRing

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] (x y : L) :
    UniversalEnvelopingAlgebra.ι K ⁅x, y⁆ =
      UniversalEnvelopingAlgebra.ι K x * UniversalEnvelopingAlgebra.ι K y -
        UniversalEnvelopingAlgebra.ι K y * UniversalEnvelopingAlgebra.ι K x := by
  rw [LieHom.map_lie, Ring.lie_def]
```
:::

::: solution exr:pbw-module-on-s
1. 写出$z_f, z_h, z_e$中的变量。我们有$x \cdot 1 = z_x$和$z_f = f \cdot 1$。所以
$$ e \cdot z_f = f \cdot (e \cdot 1) + [e, f] \cdot 1 = f \cdot z_e + h \cdot 1 = z_fz_e + z_h , $$
$$ h \cdot z_f = f \cdot (h \cdot 1) + [h, f] \cdot 1 = z_fz_h - 2z_f . $$
接下来，$z_f^2 = f \cdot z_f$，以及对每一个$M$都有$f \cdot z_M = z_fz_M$，因为$f$是第一个字母。所以
$$ e \cdot z_f^2 = f \cdot (e \cdot z_f) + h \cdot z_f = z_f^2z_e + z_fz_h + z_fz_h - 2z_f = z_f^2z_e + 2z_fz_h - 2z_f . $$
这是字母可交换的@eq:pbw-eff。
2. 设$\rho(x)$是$S(L)$上的算子，定义为$s \mapsto x \cdot s$。由假设，$\rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x)$。令$j = [x, [y, z]] + [y, [z, x]] + [z, [x, y]]$。则$\rho(j)$是算子$\rho(x)$、$\rho(y)$、$\rho(z)$的相应交换子之和。算子的交换子满足雅可比恒等式，所以$\rho(j) = 0$。因此$j = j \cdot 1 = \rho(j)1 = 0$。由假设，括号是交替的，所以$L$是李代数。
:::

::: solution exr:pbw-center-sl2
由@thm:pbw-theorem可知，可将$\operatorname{gr} U(\mathfrak{sl}_2)$读作$S = k[f, h, e]$。

1. 设$z$是次数为$n$的中心元，其首项为$s \in S^n$。对于$x, y_1, \dots, y_n \in \mathfrak{sl}_2$，乘积法则给出
$$ [x, y_1 \cdots y_n] = \sum_{i=1}^{n} y_1 \cdots [x, y_i] \cdots y_n . $$
右边在$\operatorname{gr}_n$中的类是$D_x(y_1 \cdots y_n)$。因此，对每个$u \in U_n(\mathfrak{sl}_2)$，$[x, u]$在$\operatorname{gr}_n$中的类是$D_x$作用于$u$的类的结果。对于$u = z$，这给出$D_x(s) = 0$。取$x = e$和$x = h$。
2. 我们有 $D_h(f^ah^be^c) = 2(c - a)f^ah^be^c$。在特征 $0$ 下，被 $D_h$ 消去的多项式只含幂次满足 $a = c$ 的单项式。因此它是关于 $h$ 和 $fe$ 的多项式。由于 $fe = \tfrac12w - \tfrac14h^2$，它是关于 $P(h, w)$ 的多项式，且 $h$ 与 $w$ 代数无关。接下来，$D_e(e) = 0$，$D_e(h) = -2e$ 和 $D_e(f) = h$。所以 $D_e(w) = 2he + \tfrac12 \cdot 2h \cdot (-2e) = 0$，且
$$ D_e(P(h, w)) = -2e\, \frac{\partial P}{\partial h}(h, w) . $$
如果这是$0$，那么$\partial P/\partial h = 0$。在特征$0$下，这说明$P$只关于$w$。
3. 元素$c$是中心的：$[h, c] = 0$由@eq:pbw-weight得出，因为$c = 2fe + h + \tfrac12h^2$。对于$e$，
$$ [e, c] = 2he - 2e + \tfrac12(-2eh - 2he) = 2he - 2e - (2he - 2e) = 0 . $$
这里我们使用了 $[e, fe] = he$、$[e, h] = -2e$ 和 $eh = he - 2e$。反自同构 $\tau$ 对 @exr:pbw-e2f 的作用固定了 $c$，并将 $e$ 映射到 $f$，因此也映射到 $[f, c] = 0$。$c$ 的首项是 $w$。现在令 $z$ 为中心元，次数为 $n$。我们通过关于 $n$ 的归纳法证明 $z \in k[c]$。对于 $n = 0$，它是标量。对于 $n \ge 1$，其首项是次数为 $n$ 的齐次多项式，且是 $w$ 的多项式，而 $w$ 的次数为 $2$。因此 $n$ 是偶次的，其首项是 $\alpha w^{n/2}$ 且带有 $\alpha \in k$。然后 $z - \alpha c^{n/2}$ 是中心元，其次数为 $0$ 或更小。由归纳法可知它属于 $k[c]$，因此 $z$ 也属于该集合。
:::

::: solution exr:pbw-witt
1. 设$w$为一个长度为$m \ge 1$的字。固定$w$的旋转构成$\mathbb{Z}/m$的一个子群。因此，它由$m$的一个因数$d$以及$w = v^{m/d}$生成，其中$v$是前$d$个字母组成的字。设$w = u^r$有一个长度为$d'$的原始字$u$。旋转$d'$固定$w$，所以$d$整除$d'$。因此$u$是$v$的幂，且$u = v$，因为$u$是原始字。这样的$u$存在：取一个使得$w$为其幂的最短字。所以$w$恰好是某个原始字的幂。

设$q_d$为长度为$d$的原始词的个数。我们已证明$n^m = \sum_{d \mid m} q_d$对所有$m \ge 1$成立。由@eq:pbw-witt可知，数$d\,\ell_d$满足同样的方程。这些方程依次确定这些数。因此$q_m = m\,\ell_m$。

若$w$是原始的，则$d = m$。因此它的$m$次旋转各不相同，且它们也是原始的。因此长度为$m$的原始词在旋转意义下分为$q_m/m = \ell_m$类。
2. $n = 2$ 时，每类取一个词：$x$、$y$，对应 $m = 1$；$xy$，对应 $m = 2$；$xxy$、$xyy$，对应 $m = 3$；$xxxy$、$xxyy$、$xyyy$，对应 $m = 4$。词 $xyxy$ 不是原始词。由此得到 $2, 1, 2, 3$。对于 $n \ge 2$，词 $xy^{m-1}$ 中字母 $x$ 只出现一次，因此它是原始词，所以 $\ell_m > 0$。对于素数 $q$，@eq:pbw-witt 给出 $q\,\ell_q + \ell_1 = n^q$，其中 $\ell_1 = n$。因此 $n^q - n = q\,\ell_q$ 能被 $q$ 整除。
:::

::: solution exr:pbw-no-zero-divisors
1. 设 $uv = 1$。由 @cor:pbw-domain $\deg u + \deg v = \deg 1 = 0$。所以 $\deg u = 0$，且 $u \in U_0(L) = k$ 是一个非零标量。非零标量具有逆元。
2. 对$a = (a_1, \dots, a_n)$，令$x^a = x_1^{a_1} \cdots x_n^{a_n}$，并令$\lvert a \rvert$是各$a_i$之和。若$\lvert a \rvert < \lvert b \rvert$，或和相等且$a_i < b_i$在它们首次不同的位置$i$，则记作$a < b$。这是一个全序，并且$a < b$蕴含$a + c < b + c$。由@prop:pbw-surjection，改变乘积中字母的顺序，乘积只会改变一个次数更低的元素。因此
$$ x^ax^b = x^{a+b} + \text{terms } x^c \text{ with } \lvert c \rvert < \lvert a \rvert + \lvert b \rvert . $$
设 $u, v \neq 0$ 的最大项为 $\alpha x^a$ 和 $\beta x^b$。对于任何其他一对项 $x^{a'}$（属于 $u$）和 $x^{b'}$（属于 $v$），都有 $a' + b' < a + b$。因此，$x^{a'}x^{b'}$ 的所有项都小于 $x^{a+b}$。因此，$x^{a+b}$ 在 $uv$ 中的系数为 $\alpha\beta \neq 0$。它是一个基元素，所以 $uv \neq 0$。
:::

::: solution exr:pbw-poincare
我们用 $x_1x_2 \cdots x_m$ 表示张量 $x_1 \otimes x_2 \otimes \cdots \otimes x_m$。设 $\pi_m \colon T^m(L) \to T^m(L)$ 为对所有 $m!$ 种因子排列取平均。它在特征 $0$ 下存在。它的值是排列不变的，并且它固定对称元素。

1. 幂$x^m$具有对称性。反之，$\Sigma$由元素$\pi_m(x_1 \cdots x_m)$张成。我们断言
$$ m!\, \pi_m(x_1 \cdots x_m) = \sum_{A \subseteq \{1, \dots, m\}} (-1)^{m - \lvert A \rvert} \Bigl(\sum_{i \in A} x_i\Bigr)^m . $$
将右边展开为文字形式$x_{i_1} \cdots x_{i_m}$，并令$B = \{i_1, \dots, i_m\}$。每个$A \supseteq B$对应出现一次该词，因此其系数为$\sum_{A \supseteq B} (-1)^{m - \lvert A \rvert}$。这就是$(1 - 1)^{m - \lvert B \rvert}$。它等于$0$，除非$B$是整个集合，此时等于$1$。因此，恰好保留了所有索引互不相同的$m!$个词。这就是左边。
2. 我们对次数进行归纳。对于次数$0$，所有元素都是标量，且属于$\Sigma$。设$t = x_1 \cdots x_m$。若$t'$由$t$通过交换两个相邻元素$x, y$得到，则$t - t' = u(xy - yx)v \equiv u[x, y]v$模$J$。这是$T^{m-1}(L)$中的一个元素。每一个排列都可以表示为这样的交换的乘积。因此，$t - \pi_m(t)$在模$J$下同余于$T^{m-1}(L)$中的一个元素。由归纳法可知，该元素在模$\Sigma$下同余于$\pi_m(t) \in \Sigma$之一。
3. 设 $t$ 和 $t'$ 在 $\Sigma$ 中模 $J$ 同余，并假设 $s = t - t' \neq 0$。把 $s = s_0 + \dots + s_m$ 写成对称形式，其中 $s_i \in T^i(L)$ 对称且 $s_m \neq 0$。$s$ 在 $U(L)$ 中的像为 $0$，所以 $s_m$ 在 $\operatorname{gr}_m U(L)$ 中的像为 $0$。这个像是 $\varphi(\bar s_m)$，其中 $\bar s_m$ 是 $s_m$ 在 $S^m(L)$ 中的类。由 @thm:pbw-theorem，$\varphi$ 是单射，所以 $\bar s_m = 0$。因此 $s_m$ 是元素 $u(xy - yx)v$ 的组合。平均映射 $\pi_m$ 把其中每个元素都映为 $0$。所以 $s_m = \pi_m(s_m) = 0$，矛盾。

对于$t = ef$我们有$ef - fe \equiv h$，所以
$$ ef = \tfrac12(ef + fe) + \tfrac12(ef - fe) \equiv \tfrac12(ef + fe) + \tfrac12h . $$
:::

::: solution exr:pbw-witt-construction
省略符号$\otimes$，“词”指$L$的基元素的乘积。

1. 这个规则在$u$、$x$、$y$、$v$上是线性的，它说明$\sigma$将$u(xy - yx - [x, y])v$映射到$0$。因此$\sigma(J) = 0$，而$\sigma$给出一个线性映射$U(L) \to A$。它将有序单项式映射到$A$的不同基元素。所以有序单项式是线性无关的。它们由@prop:pbw-surjection张成，而@thm:pbw-theorem的其余证明不变。
2. 在$T^0(L)$和$T^1(L)$中，每个词都是递增的，因此$\sigma$成立，且无附加条件。设$m \ge 2$，并令$\sigma$在小于$m$的度上定义，其规则如下。

*缺陷。* 对长度为 $m$ 的词 $w = u\,ab\,v$，若位置 $i$ 处是 $a$，令 $s_iw = u\,ba\,v$。设 $\delta_i(w) = \sigma(u[a, b]v)$，这是已知的。我们需要证明 $\sigma(w) = \sigma(s_iw) + \delta_i(w)$。对一条从 $w$ 出发的交换路径，路径的缺陷是各步的 $\delta_i$ 之和。我们想如下定义 $\sigma(w)$：取一条从 $w$ 到同字母的递增词 $w_0$ 的路径。令 $\sigma(w)$ 为 $w_0$ 的序列加上路径的缺陷。我们必须证明缺陷与路径无关。

*排列相同的路径。* 两个$s_i$的乘积若得到相同的排列，可通过三种关系相互转化。因此，只需从任意起点$w$比较每种关系的两边即可。

对于$s_i^2 = 1$：$\delta_i(w) + \delta_i(s_iw) = \sigma(u[a, b]v) + \sigma(u[b, a]v) = 0$。

对于$s_is_j = s_js_i$，令$w = u\,ab\,v\,cd\,v'$，其中$a$位于位置$i$，而$c$位于位置$j$。根据度数规则$m - 1$
$$ \delta_i(w) - \delta_i(s_jw) = \sigma(u[a, b]v\,cd\,v') - \sigma(u[a, b]v\,dc\,v') = \sigma(u[a, b]v[c, d]v') . $$
同样地，$\delta_j(w) - \delta_j(s_iw)$具有这个值。所以$\delta_i(w) + \delta_j(s_iw) = \delta_j(w) + \delta_i(s_jw)$，两条路径的缺陷相同。

对于最后一个关系，令 $w = u\,abc\,v$。我们只写中间部分。路径 $abc \to bac \to bca \to cba$ 的缺陷是 $[a, b]c + b[a, c] + [b, c]a$。路径 $abc \to acb \to cab \to cba$ 的缺陷是 $a[b, c] + [a, c]b + c[a, b]$。由次数 $m - 1$ 的规则，两者之差为$\sigma$。
$$ u\bigl([[a, b], c] + [b, [a, c]] + [[b, c], a]\bigr)v . $$
由于 $[b, [a, c]] = [[c, a], b]$，括号中的和由雅可比恒等式等于 $0$。

*排列不同的路径。* 从 $w$ 到 $w_0$ 的两条路径之差是固定 $w_0$ 的位置的一个排列。在 $w_0$ 中，相同字母相邻。因此这个排列是相等相邻字母交换的乘积。在 $w_0$ 处交换这样的相邻字母，缺陷为 $\sigma(u[x, x]v) = 0$。因此从 $w$ 到 $w_0$ 的所有路径缺陷相同，$\sigma(w)$ 定义良好。

*规则。* 对于 $w = w_0$，取空路径。因此递增词映到它自己的序列。一条从 $s_iw$ 到 $w_0$ 的路径，若第一步是从 $w$ 到 $s_iw$，就是一条从 $w$ 出发的路径。因此 $\sigma(w) = \sigma(s_iw) + \delta_i(w)$。这是词的规则，并可由线性性推广到所有 $u, x, y, v$。
:::
