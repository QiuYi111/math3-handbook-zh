---
title: Kakeya极大函数
---

## 一种形状的管子

一个$\delta > 0$使问题变得定量。对于$e \in S^{n-1}$、$a \in \mathbb{R}^n$和$0 < \delta < 1$令
$$ T_\delta^e(a) = \big\{ a + te + v : |t| \le \tfrac12 , \ v \perp e , \ |v| \le \tfrac\delta2 \big\} . $$ {#eq:hkk-tube}
这是中心为$a$、方向为$e$、长度为$1$、宽度为$\delta$的管状体。在平面上，它是一个面积为$\delta$的矩形。在$\mathbb{R}^n$中，它的测度为$c_n \delta^{n-1}$。$e$和$-e$对应的管状体相同。

::: definition def:hkk-maximal (凯莱亚极大函数) {lean="none: Mathlib has no maximal function over tubes"}
对于$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$，**凯莱亚极大函数**是球面上的一个函数
$$ K_\delta f(e) = \sup_{a \in \mathbb{R}^n} \frac{1}{|T_\delta^e(a)|} \int_{T_\delta^e(a)} |f(x)| \, dx \qquad (e \in S^{n-1}) . $$ {#eq:hkk-maximal}
:::

对于固定的$a$，均值是$e$的连续函数。因此，对每个$\beta$，$\{K_\delta f > \beta\}$是开集，且$K_\delta f$是贝尔函数。若$E$在每个方向上都包含一条单位线段，且$E_\delta$是它的闭$\frac\delta2$-邻域，则$K_\delta 1_{E_\delta} = 1$处处成立。所以，$K_\delta$的一个上界给出了$|E_\delta|$的一个下界。

@exr:hkk-kakeya-l1有两个简单的界限：$K_\delta$在$L^\infty$上以范数$1$有界，并且在$L^1$上仅以常数$C\delta^{-(n-1)}$有界。

::: example ex:hkk-disc (一个小小的圆盘)
设$n = 2$，设$f$是以$0$为中心、半径为$\frac\delta2$的圆盘的指示函数。对每个$e$，管状体$T_\delta^e(0)$包含这个圆盘，因此$K_\delta f(e) = \frac\pi4 \delta$。此时$\lVert f \rVert_p = (\frac\pi4 \delta^2)^{1/p}$，商$\lVert K_\delta f \rVert_{L^p(S^1)} / \lVert f \rVert_p$的阶为$\delta^{1 - 2/p}$。当$p < 2$时，它是$\frac1\delta$的幂。当$p = 2$时，它是常数。
:::

所以$p = 2$是平面中第一个有可能得到比幂更好的上界的指数。在那里，上界是一个对数的幂。

::: theorem thm:hkk-cordoba (科尔多巴) {lean="none: new; Mathlib has no maximal function over tubes"}
存在一个常数 $C$ 使得
$$ \lVert K_\delta f \rVert_{L^2(S^1)} \le C \Big( \log \frac1\delta \Big)^{1/2} \lVert f \rVert_{L^2(\mathbb{R}^2)} \qquad \big( f \in L^2(\mathbb{R}^2) , \ 0 < \delta \le \tfrac12 \big) . $$ {#eq:hkk-cordoba}
:::

证明把这个界反过来用。$f$在管状体上的均值之和，等于$f$对管状体指示函数之和的积分。这个和的$L^2$范数只依赖于面积$|T_j \cap T_k|$，而以大角度相交的两个管状体交集很小（@fig:hkk-tubes）。

::: figure fig:hkk-tubes {fig=n13-hkk-tubes width=0.85}
两根宽度为$\delta = \frac16$、以角度$\theta = 40^\circ$相交的管子。它们的公共部分是一个平行四边形，面积为$\delta^2 / \sin\theta = 0.0432$。右图中有许多管子经过同一个点：那里重叠很大，但只在这一点附近。
:::

::: proof
*方向有限。* 设$e_1, \dots, e_N$是$S^1$中满足$|e_j - e_k| \ge \delta$（$j \ne k$）的一个极大方向集。那么$N \le \frac C\delta$，并且每个$e \in S^1$到某个$e_k$的距离小于$\delta$。对于这样的$e$和每个$a$，$T_\delta^e(a)$中的点$a + te + v$满足$|(te + v) \cdot e_k| \le \frac12 + \frac\delta2 \le 1$。它们到直线$a + \mathbb{R} e_k$的距离至多为$\frac12 \delta + \frac\delta2 = \delta$。所以$T_\delta^e(a)$被四个方向为$e_k$的管状体覆盖，并且$K_\delta f(e) \le 4 K_\delta f(e_k)$。我们对$e$积分：
$$ \int_{S^1} (K_\delta f)^2 \, d\sigma \le C \delta \sum_{k=1}^N K_\delta f(e_k)^2 . $$ {#eq:hkk-discrete}

*对偶。* 由柯西-施瓦茨不等式，$K_\delta f(e_k) \le \delta^{-1/2} \lVert f \rVert_2 < \infty$。对每个$k$，选一个方向为$e_k$的管状体$T_k$，使得$|f|$在$T_k$上的均值$m_k$至少为$\frac12 K_\delta f(e_k)$。那么
$$ \sum_k m_k^2 = \sum_k \frac{m_k}{\delta} \int_{T_k} |f| \, dx \le \frac1\delta \, \lVert f \rVert_2 \, \Big\lVert \sum_k m_k 1_{T_k} \Big\rVert_2 . $$ {#eq:hkk-duality}

*重叠。* 设$\theta_{jk} \in [0, \frac\pi2]$是方向$e_j$和$e_k$的两条直线之间的夹角。集合$T_j \cap T_k$位于两条宽度为$\delta$的条带的公共部分中。所以$|T_j \cap T_k| \le \min(\delta, \delta^2 / \sin\theta_{jk})$，并且$\sin\theta \ge \frac{2\theta}{\pi}$。对固定的$j$和每个整数$m \ge 0$，$\theta_{jk}$中至多有$C$个属于$[m\delta, (m+1)\delta)$。因此
$$ \sum_k |T_j \cap T_k| \le C\delta + C \sum_{1 \le m \le \pi/(2\delta)} \frac{\delta^2}{m\delta} \le C \delta \log \frac1\delta . $$ {#eq:hkk-overlap}
利用$2 m_j m_k \le m_j^2 + m_k^2$，得到
$$ \Big\lVert \sum_k m_k 1_{T_k} \Big\rVert_2^2 = \sum_{j,k} m_j m_k |T_j \cap T_k| \le \sum_j m_j^2 \sum_k |T_j \cap T_k| \le C \delta \log \frac1\delta \sum_j m_j^2 . $$
把它代入@eq:hkk-duality，再除以$(\sum m_k^2)^{1/2}$。结果是$\sum_k m_k^2 \le \frac C\delta \log \frac1\delta \, \lVert f \rVert_2^2$。由@eq:hkk-discrete即得定理。
:::

阶$(\log \frac1\delta)^{1/2}$是最优的。圆盘看不出这一点，但在所有小尺度上都很大的函数可以（@exr:hkk-lower）。它必须增长，因为存在贝西科维奇集：如果面积$|E_\delta|$有常数上界，它就不能趋于$0$。

对于管子，定理说明它们不能挤得太紧。如果有$N \ge \frac{c}{\delta}$根管子，其方向之间的距离至少为$\delta$，那么它们的并集面积至少为$c / \log \frac1\delta$（@exr:hkk-tubes）。树中的细三角形包含这样的管子，其中$\delta$的大小为$2^{-k}$。所以无论怎样滑动这些三角形，树的面积都至少为$\frac ck |T|$，而@exr:hkk-best-ratio中的界$\frac{2}{k+2}$具有最优的阶。

::: check chk:hkk-maximal
1. 为什么是$K_\delta f(e) \le \lVert f \rVert_\infty$？
2. 两个宽度为$\delta$的圆管互相垂直相交时，它们的公共面积是多少？
3. 设 $E \subset \mathbb{R}^2$ 包含每个方向上的一个单位线段。由 @thm:hkk-cordoba 推导出 $|E_\delta| \ge c / \log \frac1\delta$。
4. 证明中使用了$n = 2$的地方在哪里？
:::
