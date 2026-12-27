---
title: 伽罗瓦下降
---

## 半线性作用

设$L/K$是域的有限伽罗瓦扩张，伽罗瓦群为$G$。映射$K \to L$忠实平坦，所以@thm:flm-descent适用。在这种情况下，下降数据就是群$G$的作用。

$G$在$L$-向量空间$V$上的一个*半线性作用*，是指$G$在$V$的加法群上的一个作用，满足
$$ s(cv) = s(c)s(v) \qquad (s \in G,\ c \in L,\ v \in V) . $$ {#eq:flm-semilinear}
例如，对$K$-向量空间$W$，$G$通过$s(c \otimes w) = s(c) \otimes w$作用在$L \otimes_K W$上。被所有$s \in G$固定的向量组成的集合$V^G$是$V$的一个$K$-子空间。

对应关系如下。映射$L \otimes_K L \to \prod_{s \in G} L$，$a \otimes b \mapsto (s(a)b)_s$，由@thm:ftgt-dedekind是同构。所以一个$L \otimes_K L$-线性映射$\varphi : V \otimes_K L \to L \otimes_K V$是一族加法映射$\varphi_s : V \to V$，满足$\varphi_s(cv) = s(c)\varphi_s(v)$，而余循环条件变成$\varphi_{st} = \varphi_s\varphi_t$。这就是一个半线性作用。我们给出一个直接证明。

::: theorem thm:flm-galois (向量空间的Galois下降) {lean="none: Mathlib has no Galois descent for vector spaces"}
设$V$是任意维数的$L$-向量空间，$G$在它上面有一个半线性作用。那么
$$ \lambda : L \otimes_K V^G \to V, \qquad c \otimes v \mapsto cv $$ {#eq:flm-galois}
是$L$-向量空间的同构，并且与$G$的作用相容。特别地，$\dim_K V^G = \dim_L V$。
:::

::: proof
*单射性。* 我们证明：$V^G$中在$K$上线性无关的向量，在$L$上也线性无关。反之，假设存在关系式$c_1v_1 + \dots + c_rv_r = 0$，其中$v_i \in V^G$在$K$上线性无关，$c_i \in L$不全为$0$，且$r$尽可能小。那么所有$c_i \neq 0$，并且可以取$c_1 = 1$。对$s \in G$，我们作用以$s$再相减。这就得到$\sum_{i \ge 2} (s(c_i) - c_i)v_i = 0$。这个关系式更短，所以对所有$i$都有$s(c_i) = c_i$，且$s$。因此$c_i \in K$，与在$K$上线性无关矛盾。

*满射性。* 设$G = \{s_1, \dots, s_n\}$，并设$c_1, \dots, c_n$是$L$在$K$上的基。对$v \in V$，向量
$$ w_i = \sum_{j = 1}^{n} s_j(c_iv) = \sum_{j = 1}^{n} s_j(c_i)s_j(v) $$
都在$V^G$中。矩阵$(s_j(c_i))_{i,j}$可逆：如果对所有$i$有$\sum_j a_js_j(c_i) = 0$，就会给出$L$上的$\sum_j a_js_j = 0$，由特征函数的线性无关性可知所有$a_j$都是$0$（@thm:ftgt-dedekind）。所以每个$s_j(v)$都是$w_i$的线性组合，系数在$L$中。某个$s_j$是恒等映射，所以$v$在$\lambda$的像中。

对$v \in V^G$，相容性为@eq:flm-semilinear。
:::

所以$W \mapsto L \otimes_K W$和$V \mapsto V^G$互为逆映射，相差一个同构。这就是**伽罗瓦下降**。

::: example ex:flm-real-structure (复平面上的两个半线性映射)
设$K = \mathbb{R}$，$L = \mathbb{C}$，$V = \mathbb{C}^2$。$G$的一个作用由一个映射$\sigma$给出，满足$\sigma(cv) = \bar{c}\sigma(v)$和$\sigma^2 = \operatorname{id}$。

对于$\sigma(z, w) = (\bar{w}, \bar{z})$，固定向量是$(z, \bar{z})$与$z \in \mathbb{C}$。它们构成一个实平面，以$(1, 1)$、$(i, -i)$为基，这也是$\mathbb{C}^2$的一个复基。这是$\mathbb{C}^2$上的一个实结构，且不是标准结构$\mathbb{R}^2$。

映射$j(z, w) = (-\bar{w}, \bar{z})$也是半线性的，但$j^2 = -\operatorname{id}$。所以它不是$G$的作用，它唯一的不动向量是$0$。但在$\mathbb{C}^2$的*直线*上，$j$的平方是恒等映射。这将给出一条没有实点的曲线。
:::

## 形式

设$X$是$K$上的一个概形，考虑扩张$L/K$。它的一个**形**是一个$K$上的概形$Y$，使得$Y_L$与$X_L$在$L$上同构。两个不同的$K$上的概形可能在$L$上变得相等，而群$G$可以察觉这种差别。它通过第二个因子作用在$Y_L = Y \times_{\operatorname{Spec} K} \operatorname{Spec} L$上。对$s \in G$，令$\rho_s$是由$s^{-1} : L \to L$诱导的$Y_L$的自同构。那么$\rho_{st} = \rho_s\rho_t$。

::: proposition prop:flm-galois-morphisms (态射向下传递) {lean="none: the proof needs Galois descent for vector spaces, which Mathlib does not have"}
设$X$和$Y$是$K$上的概形。基变换$f \mapsto f_L$是$K$上的态射$X \to Y$到$L$上的态射$g : X_L \to Y_L$的双射，这些态射满足：对所有$s \in G$都有$g\rho_s = \rho_sg$。
:::

::: proof
设$q : X_L \to X$是投影。由@eq:fpr-base-change，$L$上的态射$g : X_L \to Y_L$等同于$K$上的态射$g' : X_L \to Y$。关于$g$的条件意味着对所有$s$都有$g'\rho_s = g'$。我们要证明：这样的$g'$恰好对一个$f : X \to Y$等于$f \circ q$。

设$\operatorname{Spec} R \subseteq X$是开集且$R' = R \otimes_K L$。那么$R = (R')^G$，因为$R'$中的元素可以写成$R$在$K$上的基的线性组合。态射$q$是有限满射，所以是闭映射（@prop:mph-finite-closed）。它的纤维是$G$的轨道。事实上，设$\mathfrak{P}, \mathfrak{P}'$是$R'$中位于$R$的同一素理想之上的素理想。对$a \in \mathfrak{P}'$，乘积$\prod_s s(a)$在$\mathfrak{P}' \cap R \subseteq \mathfrak{P}$中，所以$a$属于某个素理想$s(\mathfrak{P})$。由素理想避免引理（@prop:kpit-avoidance），对某个$s$有$\mathfrak{P}' \subseteq s(\mathfrak{P})$，而这些素理想相等（@prop:intx-incomparability）。

所以$g'$在$q$的纤维上是常值的。存在唯一的集合映射$f$，满足$g' = fq$，而且它是连续的，因为$q$是闭满射。如果$h$是开集$W \subseteq Y$上的函数，那么它到$q^{-1}(f^{-1}(W))$的拉回被$G$固定，所以它是$f^{-1}(W)$上的函数。茎上的映射是局部的，因为它们与$q$的局部同态的复合等于$g'$的相应复合。这使得$f$成为概形态射，而且是唯一满足$g' = fq$的。
:::

如果$g$是同构，那么$g^{-1}$也与$\rho_s$交换，所以$f$是同构。因此，$X$的一个形（在同构意义下）由它给出的$G$在$X_L$上的作用决定。

## 没有实数点的圆锥曲线

::: example ex:flm-conic (射影直线的两种形式)
设$Q \subseteq \mathbb{P}^2_{\mathbb{R}}$是二次曲线$x^2 + y^2 + z^2 = 0$。它没有实点，所以不与$\mathbb{P}^1_{\mathbb{R}}$同构。在$\mathbb{C}$上我们有态射
$$ \mathbb{P}^1_{\mathbb{C}} \to Q_{\mathbb{C}}, \qquad (u : v) \mapsto \bigl(u^2 - v^2 : 2uv : i(u^2 + v^2)\bigr) , $$ {#eq:flm-conic}
因为$(u^2 - v^2)^2 + (2uv)^2 = (u^2 + v^2)^2$。这三个形式构成次数$2$的形式的一组基。因此这是到平面的闭浸入，如@ex:lbd-twisted-cubic中那样，它的像是整曲线$Q_{\mathbb{C}}$。因此$Q$是$\mathbb{P}^1_{\mathbb{R}}$的一个形。

复共轭在$Q_{\mathbb{C}}$的坐标$u, v$中是什么？如果将$(-\bar{v}, \bar{u})$代入$(u, v)$中的@eq:flm-conic，则得到
$$ (\bar{v}^2 - \bar{u}^2 : -2\bar{u}\bar{v} : i(\bar{u}^2 + \bar{v}^2)) = (\bar{u}^2 - \bar{v}^2 : 2\bar{u}\bar{v} : -i(\bar{u}^2 + \bar{v}^2)) , $$
共轭点。所以共轭是$(u : v) \mapsto (-\bar{v} : \bar{u})$。这是在直线上@ex:flm-real-structure的映射$j$。在坐标$c = u/v$中它是$c \mapsto -1/\bar{c}$。
:::

在复球面上，$c \mapsto -1/\bar{c}$是对径映射（@fig:flm-conic）。它没有不动点，这再次反映了$Q$没有实点。对$\mathbb{P}^1_{\mathbb{R}}$，共轭是$c \mapsto \bar{c}$，是球面的反射，固定点构成一个圆。两种情形下，曲线的闭点都是共轭的轨道：一个不动点，或一对点，其余域为$\mathbb{C}$。在$\mathbb{C}$上，$\mathbb{P}^1_{\mathbb{R}}$没有第三种形（@exr:flm-real-forms）。

::: figure fig:flm-conic {fig=g13-flm-conic width=0.9}
复共轭在复点球上的作用。左图：对于二次曲线 $x^2 + y^2 + z^2 = 0$，它是反点映射，每个点都被移动。右图：对于 $\mathbb{P}^1_{\mathbb{R}}$，它是反射，圆上的点保持不变。空心点位于球的背面。
:::

::: check chk:flm-galois
1. 证明$\sigma(z) = i\bar{z}$是伽罗瓦群在$\mathbb{C}$上的半线性作用。求不动向量。
2. 设$X$为$\operatorname{Spec} \mathbb{R}$的两个副本。找出一个在$\mathbb{C}$上的$X$的形式，该形式不与$X$同构。这两个点上的作用是什么？
3. 这条圆锥曲线$x^2 + y^2 = z^2$在$\mathbb{R}$上是否与$Q$或$\mathbb{P}^1_{\mathbb{R}}$同构？
4. 在@eq:flm-galois中，让$G$通过$s(c_1, \dots, c_n) = (c_1, \dots, c_n)$作用在$V = L^n$上。为什么对$L \neq K$定理不适用？
:::
