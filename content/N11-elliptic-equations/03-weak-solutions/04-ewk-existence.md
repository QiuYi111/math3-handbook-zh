---
title: 存在性
---

## 能量估计

拉克斯-米尔格拉姆定理需要一个强制形式。取$v = u$中的@eq:ewk-form。主要部分给出$\int_U A \nabla u \cdot \nabla u \, dx \ge a_0 \lVert \nabla u \rVert^2$。含$b$的项可以为负，但相对$\lVert \nabla u \rVert^2$而言很小，最多是$\lVert u \rVert^2$的倍数。所用的工具是不等式
$$ st \le \frac{\varepsilon}{2} s^2 + \frac{1}{2\varepsilon} t^2 \qquad (s, t \ge 0, \ \varepsilon > 0) , $$ {#eq:ewk-young}
它写成另一种形式就是$(\varepsilon s - t)^2 \ge 0$。

::: lemma lem:ewk-energy (能量估计)
设$\beta = \frac{1}{2a_0} \lVert b \rVert_{L^\infty(U)}^2 + \lVert c_- \rVert_{L^\infty(U)}$。对所有$u \in H^1(U)$
$$ a(u, u) + \beta \lVert u \rVert^2 \ge \frac{a_0}{2} \lVert \nabla u \rVert^2 . $$ {#eq:ewk-energy}
:::

::: proof
在@eq:ewk-young中取$\varepsilon = a_0$，$s = |\nabla u|$和$t = |b| |u|$，得到
$$ \Big| \int_U (b \cdot \nabla u) \, u \, dx \Big| \le \frac{a_0}{2} \lVert \nabla u \rVert^2 + \frac{1}{2a_0} \lVert b \rVert_{L^\infty(U)}^2 \lVert u \rVert^2 . $$
还有$\int_U c u^2 \, dx \ge -\lVert c_- \rVert_{L^\infty(U)} \lVert u \rVert^2$。把它加到$\int_U A \nabla u \cdot \nabla u \, dx \ge a_0 \lVert \nabla u \rVert^2$上。
:::

所以形式$a$在$H_0^1(U)$上是强制的，只差$\lVert u \rVert^2$的倍数。我们可以把这个倍数加到算子上。

::: theorem thm:ewk-existence (存在性与唯一性)
设$L$是一致椭圆的，系数有界。

1. 设$U$为任意非空开集，$\mu \ge \beta + \frac{a_0}{2}$，其中$\beta$来自@lem:ewk-energy。对每一个$\ell \in H^{-1}(U)$，都存在唯一的弱解$u \in H_0^1(U)$满足$Lu + \mu u = \ell$，且
$$ \lVert u \rVert_{H^1(U)} \le \frac{2}{a_0} \lVert \ell \rVert_{H^{-1}(U)} . $$ {#eq:ewk-estimate}
2. 设$U$有界，$b = 0$和$c \ge 0$。对每个$\ell \in H^{-1}(U)$，存在唯一的弱解$u \in H_0^1(U)$满足$Lu = \ell$，且
$$ \lVert u \rVert_{H^1(U)} \le \frac{1}{a_0} \Big( 1 + \frac{d^2}{\pi^2} \Big) \lVert \ell \rVert_{H^{-1}(U)} . $$ {#eq:ewk-estimate-zero}
:::

::: proof
*第一部分。* 形式$a(u, v) + \mu \int_U uv \, dx$属于$L + \mu$。它由@eq:ewk-bounded有界，并由@eq:ewk-energy有界。
$$ a(u, u) + \mu \lVert u \rVert^2 \ge \frac{a_0}{2} \lVert \nabla u \rVert^2 + \frac{a_0}{2} \lVert u \rVert^2 = \frac{a_0}{2} \lVert u \rVert_{H^1(U)}^2 . $$
@thm:hilb-lax-milgram 在希尔伯特空间 $H_0^1(U)$ 中给出该结论。

*第二部分。* 现在用@eq:ewk-poincare来估计$a(u, u) \ge a_0 \lVert \nabla u \rVert^2 \ge a_0 \big( 1 + \frac{d^2}{\pi^2} \big)^{-1} \lVert u \rVert_{H^1(U)}^2$。再次利用@thm:hilb-lax-milgram。
:::

看看定理不要求什么。$U$的边界可以是任意形状。系数可以在每一点跳跃。右端项可以是面电荷。作为交换，解只在$H^1$中，而边界条件只说明$u \in H_0^1(U)$，仅此而已。

::: example ex:ewk-small-domain (小区域不需要平移)
设$L = -\Delta + c$，其中$c$有界，并且$U$夹在两个相距$d$的平行平面之间。则
$$ a(u, u) \ge \lVert \nabla u \rVert^2 - \lVert c_- \rVert_{L^\infty(U)} \lVert u \rVert^2 \ge \Big( 1 - \frac{d^2}{\pi^2} \lVert c_- \rVert_{L^\infty(U)} \Big) \lVert \nabla u \rVert^2 . $$
所以只要$\lVert c_- \rVert_{L^\infty(U)} < \frac{\pi^2}{d^2}$，该形式就是强制的。对于$U = (0, 1)$和常数$c$，这意味着$c > -\pi^2$。在$c = -\pi^2$时存在性失效，如@ex:ewk-resonance所示。
:::

若$f \in L^2(U)$和$\ell(v) = \int_U f v \, dx$，则$\lVert \ell \rVert_{H^{-1}(U)} \le \lVert f \rVert$。所以映射$f \mapsto u$从$L^2(U)$到$H_0^1(U)$是有界的。数据的小误差只会导致解的小误差，以能量衡量。

::: pitfall pit:ewk-estimate-first (估计与解)
不等式$\lVert u \rVert_{H^1(U)} \le C \lVert \ell \rVert_{H^{-1}(U)}$对每个解成立，这证明了唯一性，但没有证明存在性。有下界的有界算子是单射，并且它的值域是闭的。值域仍可能是真子空间。强制形式起的作用更大：它对伴随形式$a(v, u)$也给出同样的下界，从而补上了这一缺口。对于有界集上一般的$L$，这一工作由紧性完成，见下一节。
:::

::: check chk:ewk-existence
1. 设$U = (0, 1)$和$Lu = -u'' + 3u'$。求$\beta$。对这个算子，需要@thm:ewk-existence的平移吗？先计算$a(u, u)$。
2. 设$U = \mathbb{R}^n$和$L = -\Delta$。证明不存在常数$C$，使得$\lVert u \rVert_{H^1} \le C \lVert Lu \rVert_{H^{-1}}$对所有$u \in C_c^\infty(\mathbb{R}^n)$成立。所以@thm:ewk-existence的第2部分需要对$U$加一个条件。
3. 设$u_1, u_2$在$H_0^1(U)$中满足$Lu_i = f_i$，其中$b = 0$，$c \ge 0$。用$\lVert f_1 - f_2 \rVert$估计$\lVert \nabla (u_1 - u_2) \rVert$。
:::
