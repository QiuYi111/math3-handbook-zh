---
title: 对偶空间中的数据
---

## 哪些右边是被允许的

在@def:ewk-weak-solution中，右边是$H_0^1(U)$上的有界线性泛函$\ell$。这是使问题有意义的最大一类：若$u \in H^1(U)$，则由@eq:ewk-bounded，$v \mapsto a(u, v)$是这样的泛函。所以$L$把$H^1(U)$映入$H_0^1(U)$的对偶空间。

::: definition def:ewk-dual ($H_0^1$的对偶空间)
**负索伯列夫空间** $H^{-1}(U)$是$H_0^1(U)$的对偶空间，配备范数
$$ \lVert \ell \rVert_{H^{-1}(U)} = \sup \big\{ \ell(v) : v \in H_0^1(U), \ \lVert v \rVert_{H^1(U)} \le 1 \big\} . $$
:::

它的元素是什么样子的？

::: proposition prop:ewk-dual ($H^{-1}$的元素)
1. 设 $f_0 \in L^2(U)$ 和 $F \in L^2(U; \mathbb{R}^n)$。则
$$ \ell(v) = \int_U (f_0 v + F \cdot \nabla v) \, dx $$ {#eq:ewk-dual}
属于$H^{-1}(U)$，且$\lVert \ell \rVert_{H^{-1}(U)}^2 \le \lVert f_0 \rVert^2 + \lVert F \rVert^2$。记作$\ell = f_0 - \operatorname{div} F$。
2. 每一个$\ell \in H^{-1}(U)$都有这种形式，其中$f_0$和$F$满足范数相等。
3. 若$U$有界，则每个$\ell \in H^{-1}(U)$都具有这种形式，其中可取$f_0 = 0$。
:::

::: proof
第一部分是$L^2(U; \mathbb{R}^{n+1})$中的柯西-施瓦茨不等式。

*第 2 部分。* 由希尔伯特空间 $H_0^1(U)$ 中的 Riesz–Fréchet 定理 (@thm:hilb-riesz-frechet)，存在 $w \in H_0^1(U)$，满足 $\ell(v) = \int_U (w v + \nabla w \cdot \nabla v) \, dx$ 和 $\lVert w \rVert_{H^1(U)} = \lVert \ell \rVert_{H^{-1}(U)}$。取 $f_0 = w$ 和 $F = \nabla w$。

*第 3 部分。* 同样的证明，只是换用另一个内积。@exr:ewk-dual 要求给出这一情形。
:::

名字$f_0 - \operatorname{div} F$符合光滑$F$的规则：对测试函数$v$有$\int_U F \cdot \nabla v \, dx = -\int_U (\operatorname{div} F) \, v \, dx$。配对$(f_0, F)$不唯一。例如，若$U$有界，则$F$可任意加上一个常向量。

::: example ex:ewk-surface-charge (表面的电荷)
设$U_1$为一个利普希茨域，具有$U_1 \Subset U$、$\Gamma = \partial U_1$和$\sigma \in L^2(\Gamma)$。该泛函
$$ \ell(v) = \int_\Gamma \sigma \, v \, dS $$ {#eq:ewk-charge}
属于$H^{-1}(U)$，因为由@thm:esb-trace得$|\ell(v)| \le \lVert \sigma \rVert_{L^2(\Gamma)} \lVert Tv \rVert_{L^2(\Gamma)} \le C \lVert v \rVert_{H^1(U)}$。但除非$\sigma = 0$，否则不存在$f \in L^2(U)$使$\ell$成立：在$\Gamma$外部取检验函数可知，$f = 0$几乎处处成立。若$u$在$\Gamma$两侧都光滑，且满足$-\Delta u = \ell$，则由@eq:ewk-jump得
$$ \nabla u_1 \cdot \nu - \nabla u_2 \cdot \nu = \sigma \qquad \text{on } \Gamma . $$ {#eq:ewk-charge-jump}
表面电荷使电势出现角点。对于单位球体在球内，$B_2 \subset \mathbb{R}^3$，在$\sigma = 1$处满足$u = 0$的解，在$\partial B_2$处为$u = \frac12$，球内为$u = \frac{1}{|x|} - \frac12$，球外为$0$到$-1$（@fig:ewk-dual）。
:::

::: figure fig:ewk-dual {fig=n11-ewk-dual width=0.95}
(a) 带有电荷密度 $\sigma = 1$ 的单位球体，位于半径为 $2$ 的接地球体内，图中箭头表示 $-\nabla u$，其值为 $0$。 (b) 沿半径方向的电势 $u$，其顶点位于 $r = 1$。 (c) 斜率 $u_r$，其发生 $-\sigma$ 的跃变。
:::

当$n \ge 2$时，一点上的电荷超出了容许范围。由@exr:esb-point-capacity可知，存在检验函数$v_j$，满足$v_j(0) = 1$和$\lVert v_j \rVert_{H^1} \to 0$，因此$v \mapsto v(0)$无界。当$n = 1$时，它是有界的（@exr:esb-product）。

## 不要过度识别

由 Riesz–Fréchet 定理，希尔伯特空间可以与其对偶空间等同。这里有两个希尔伯特空间，而我们只能对其中一个这样做。

我们总是把 $L^2(U)$ 与其对偶空间等同：函数 $f$ 对应泛函 $v \mapsto \int_U fv \, dx$。作了这一选择，
$$ H_0^1(U) \subset L^2(U) \subset H^{-1}(U) . $$ {#eq:ewk-triple}
第二个包含关系是单射的，因为检验函数在$L^2(U)$中是稠密的。如果我们还将$w \in H_0^1(U)$与泛函$v \mapsto \int_U (wv + \nabla w \cdot \nabla v) \, dx$等同起来，那么$w$将同时表示两个泛函：它本身和$w - \Delta w$。

::: pitfall pit:ewk-identify (这里的 Riesz 是一个算子)
从$H_0^1(U)$到$H^{-1}(U)$的里斯同构并不只是换个名称。它是微分算子$w \mapsto w - \Delta w$，其逆算子用来解一个边值问题。
:::

::: check chk:ewk-dual
1. 设$U = (-1, 1)$和$\ell(v) = v(0)$。用$\ell(v) = \int_{-1}^1 F v' \, dx$求$F$，并用$u(\pm 1) = 0$解$-u'' = \ell$。
2. 对于哪些数$a$，函数$|x|^{-a}$在$n = 1$时属于$H^{-1}(B_1)$，如果$\ell(v) = \int |x|^{-a} v \, dx$必须对所有$v \in H_0^1(-1, 1)$收敛？
3. 设$u \in H_0^1(U)$，其中$U$有界。证明$\lVert \nabla u \rVert^2 \le \lVert \Delta u \rVert_{H^{-1}(U)} \lVert u \rVert_{H^1(U)}$。
:::
