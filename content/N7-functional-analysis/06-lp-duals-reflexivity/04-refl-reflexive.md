---
title: 自反空间
---

第四章通过$(J x)(f) = f(x)$把每个赋范空间$X$嵌入它的双对偶空间，并证明了$J$保持范数（@prop:hahn-bidual-isometry）。对于满足$1 < p < \infty$的$\ell^p$，映射$J$是满射；对于$c_0$，它不是满射。本节为第一种情形命名，并对经典空间进行分类。

::: definition def:refl-reflexive (自反空间)
设$X$为赋范空间，$J \colon X \to X^{**}$为其典范嵌入。若$J$映到$X^{**}$是满射，则$X$是**自反巴拿赫空间**。我们也说$X$是自反的。
:::

::: lean def:refl-reflexive
:::

自反空间是完备的：$J$是$X$到$X^{**}$的等距同构，而$X^{**}$由@prop:bop-dual-complete可知是完备的。定义要求典范映射$J$是满射。仅仅存在从$X$到$X^{**}$的某个其他等距同构是不够的，本节末尾的James空间就说明了这一点。

## 自反空间

每个有限维的赋范空间都是自反的（@exr:refl-finite-dim）。

希尔伯特空间$H$是自反的。由Riesz-Fréchet定理（@thm:hilb-riesz-frechet），每个$f \in H^*$都等于某个$y_f \in H$所对应的$\langle y_f, \cdot \rangle$，且$\lVert f \rVert = \lVert y_f \rVert$。当标量为实数时，映射$f \mapsto y_f$是线性的，因此$H^*$是以$\langle f, g \rangle = \langle y_f, y_g \rangle$为内积的希尔伯特空间。令$\Phi \in H^{**}$。将该定理应用于$H^*$，得到$g \in H^*$，使得对每个$f$都有$\Phi(f) = \langle y_f, y_g \rangle = f(y_g)$。因此$\Phi = J y_g$。

::: proposition prop:refl-ellp (空间$L^p$是自反的)
设$1 < p < \infty$，并设$\mu$为一个测度。则$L^p(\mu)$是自反的。特别地，$\ell^p$是自反的。
:::

::: proof
设$\Phi \in L^p(\mu)^{**}$。映射$g \mapsto \Phi(\varphi_g)$是$L^q(\mu)$上的有界泛函，因为$\lVert \varphi_g \rVert = \lVert g \rVert_q$。由@thm:refl-lp-dual，互换$p$与$q$的角色，存在$f \in L^p$使得
$$ \Phi(\varphi_g) = \int g f \, d\mu = \varphi_g(f) = (J f)(\varphi_g) \qquad \text{for each } g \in L^q . $$
由@thm:refl-lp-dual可知，$L^p$上的每个泛函都是某个$\varphi_g$。因此$\Phi = J f$。
:::

::: lean prop:refl-ellp
:::

证明利用了两个方向上的对偶性：$(L^p)^* = L^q$和$(L^q)^* = L^p$。第四章对$\ell^p$也做了同样的处理。

## 非自反空间

::: proposition prop:refl-c0-bidual ($c_0$的双对偶)
把$b \in \ell^\infty$映为泛函$\varphi_a \mapsto \sum_k a_k b_k$的映射是$\ell^\infty$到$c_0^{**}$的等距同构。它把每个$x \in c_0$映为$J x$。因此$J(c_0)$是$\ell^\infty$的子空间$c_0$，而$c_0$不是自反的。
:::

::: proof
$c_0$的对偶是通过$a \mapsto \varphi_a$得到的$\ell^1$，$\ell^1$的对偶是$\ell^\infty$（@thm:bop-dual-ell1）。@ex:hahn-bidual-c0将两个映射组合起来，表明$J x$由$b = x$给出。
:::

::: lean prop:refl-c0-bidual
:::

@fig:refl-bidual展示了一个位于$J(c_0)$外的$c_0^{**}$向量，即序列$\mathbf{1} = (1, 1, \ldots)$，它是$s_n = e_1 + \dots + e_n$中向量$c_0$的极限。每个$s_n$的范数为$1$。对于每个$a \in \ell^1$，数$\varphi_a(s_n) = \sum_{k \le n} a_k$收敛到$\sum_k a_k$，即$\mathbf{1}$在$\varphi_a$处的值。但$(s_n)$在$c_0$中没有极限。

::: figure fig:refl-bidual {fig=n7-refl-bidual width=0.95}
左：向量$s_3$、$s_6$和$s_{10}$属于$c_0$，序列$\mathbf{1}$以虚线表示，位于$\ell^\infty = c_0^{**}$中但不在$c_0$中。右：对于$a_k = 1/(k(k + 1))$，取值为$\varphi_a(s_n) = 1 - 1/(n + 1)$，其趋近于$\sum_k a_k = 1$。
:::

对于其他空间，我们使用可分性。

::: lemma lem:refl-separable (可分自反空间)
设$X$是可分自反空间。则$X^*$可分。
:::

::: proof
二共轭空间$X^{**} = J(X)$与$X$等距，因此是可分的。由@prop:hahn-dual-separable应用于范数空间$X^*$，可知空间$X^*$是可分的。
:::

::: lean lem:refl-separable
:::

::: theorem thm:refl-not-reflexive (四个非自反的空间)
空间$c_0$、$\ell^1$、$L^1[0, 1]$和$C[0, 1]$配备通常范数时，都不是自反空间。
:::

::: proof
对于$c_0$，这是@prop:refl-c0-bidual。其余三个空间可分。在$\ell^1$中，术语为有理数的有限序列是稠密的。在$L^1[0, 1]$中，取有理值、端点为有理数的阶梯函数是稠密的，依据@thm:lsp-dense。在$C[0, 1]$中，系数为有理数的多项式是稠密的，依据魏尔斯特拉斯定理（@thm:sw-weierstrass）。根据@lem:refl-separable，只需证明它们的对偶空间不可分。

依据@thm:refl-l1-dual，$\ell^1$的对偶空间是$\ell^\infty$，$L^1[0, 1]$的对偶空间是$L^\infty[0, 1]$。依据@prop:bsp-ellinfty-nonseparable，两者都不可分。

在$C[0, 1]$上，设$\operatorname{ev}_t(u) = u(t)$。对于$s \ne t$，存在一个连续的$u$，满足$\lVert u \rVert_\infty = 1$、$u(s) = 1$和$u(t) = -1$，因此$\lVert \operatorname{ev}_s - \operatorname{ev}_t \rVert = 2$。以$1$为半径的$\operatorname{ev}_t$的开球彼此不相交，且这样的开球有不可数多个。一个稠密集与每一个这样的开球都有交点，所以它不是可数集。
:::

::: lean thm:refl-not-reflexive
:::

空间$\ell^\infty$也不是自反的。第6.6节利用$L^\infty[0, 1]$，根据“一个空间是自反的当且仅当其对偶空间是自反的”这一结论证明了这一点。

## 詹姆斯的空间

詹姆斯构造了一个巴拿赫空间，它与自身的二共轭空间等距，但不是自反的 [@james1951]。在 [@albiackalton2016] 的表述中，它由$x$中的零序列组成，范数为有限的
$$ \lVert x \rVert = \sup \Big( \sum_{i=1}^{n-1} (x_{k_i} - x_{k_{i+1}})^2 \Big)^{1/2} , $$
其中上确界取遍所有$n \ge 2$和$k_1 < k_2 < \dots < k_n$。詹姆斯再加一个平方项$(x_{k_n} - x_{k_1})^2$，闭合了这个链，得到一个等价范数。在两种范数下，$J$都把该空间映到二共轭空间中余维数为$1$的子空间，因此该空间不是自反的。对于詹姆斯的范数，另一个映射（不是$J$）是从该空间到二共轭空间的等距映射。@exr:refl-james1951研究了这个空间。

::: check chk:refl-reflexive
1. 设$c_{00}$为有限序列空间，配备上确界范数。其标准嵌入是否是满射？
2. 在@prop:refl-c0-bidual中，哪个$b \in \ell^\infty$给出了函数$\varphi_a \mapsto a_1 + a_2$？它是$J x$对于某个$x \in c_0$吗？
3. 收敛序列构成的空间$c$是可分的。@lem:refl-separable能否判断$c$是否自反？
:::
