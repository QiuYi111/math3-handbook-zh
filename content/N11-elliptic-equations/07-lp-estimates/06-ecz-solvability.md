---
title: W²ᵖ中的解
---

## 存在性与唯一性

@sec:ecz-variable的估计与第四章的光滑理论，对$L^p(U)$中的每个右端项都给出了解。右端项不必有界；当$p < 2$时，它也不必属于$L^2$。此时可能没有能量可极小化。该解是光滑解的极限。

::: theorem thm:ecz-solvability ($W^{2,p}$中的狄利克雷问题)
设$U$有界，边界属于$C^\infty$类，且$1 < p < \infty$。
1. 对每一个$f \in L^p(U)$，都存在唯一的$u \in W^{2,p}(U) \cap W_0^{1,p}(U)$，使得$-\Delta u = f$在$U$上几乎处处成立。它满足
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \, \lVert f \rVert_{L^p(U)} , $$ {#eq:ecz-solvability}
其中$C$仅依赖于$U$和$p$。
2. 若$w \in H_0^1(U)$对所有$\varphi \in C_c^\infty(U)$满足$\int_U \nabla w \cdot \nabla \varphi \, dx = \int_U f \varphi \, dx$，则$w$就是这个函数$u$。
:::

::: proof
*检验函数。* 设$\varphi \in C_c^\infty(U)$。由@cor:edq-classical可知，存在$\eta \in C^\infty(\bar U)$，使得$-\Delta \eta = \varphi$在$U$中成立，且$\eta = 0$在$\partial U$上成立。我们证明，对定理中的$u$和$w$，
$$ \int_U u \, \varphi \, dx = \int_U f \eta \, dx = \int_U w \, \varphi \, dx . $$ {#eq:ecz-duality}
对$u$使用@cor:esb-green两次。$\partial U$上的积分为$0$，因为$u$和$\eta$的迹为$0$。对$w$，有$\int_U w \varphi \, dx = \int_U \nabla w \cdot \nabla \eta \, dx$。函数$(\eta - \frac1k)_+ - (\eta + \frac1k)_-$具有紧支集。它们在$H^1(U)$中收敛于$\eta$，且一致收敛。磨光后它们属于$C_c^\infty(U)$，所以以$\eta$为检验函数时，$w$的方程成立。

*唯一性与第2部分。* 由@eq:ecz-duality，积分$\int_U u \varphi \, dx$只依赖于$f$。因此两个解相等；若$u$存在，则$w = u$。

*存在性。* 由$f = 0$和@cor:ecz-uniqueness的唯一性可知，对空间中的所有$u$都有@eq:ecz-solvability。取$f_k \in C_c^\infty(U)$，其中$f_k \to f$属于$L^p(U)$，设$u_k \in C^\infty(\bar U)$为$f_k$在@cor:edq-classical下的解。由@eq:ecz-solvability知$u_k - u_l$构成$W^{2,p}(U)$中的柯西列。极限$u$属于$W^{2,p}(U) \cap W_0^{1,p}(U)$，且满足$-\Delta u = f$。
:::

所以 $-\Delta$是$W^{2,p}(U) \cap W_0^{1,p}(U)$到$L^p(U)$的同构。对于边界值$G \in W^{2,p}(U)$，用右端项$f + \Delta G$求解$u - G$。

$p < 2$的唯一性并非空谈。不在$H_0^1(U)$中的解可能绕过能量论证。

## 往上爬

结合第二章的嵌入定理，该定理把$f$的可积性转化为$u$的正则性。当$p < \frac n2$时，解属于$L^q$，其中$\frac1q = \frac1p - \frac2n$。当$p > n$时，由@thm:esm-embedding（@exr:ecz-gradient-continuous），它在$\bar U$上属于$C^{1,\gamma}$类，其中$\gamma = 1 - \frac np$。

::: example ex:ecz-climb (三维空间中的三次方程)
设$U \subset \mathbb{R}^3$如定理中所述，设$u \in H_0^1(U)$是$-\Delta u = u^3$的弱解。由@thm:esm-sobolev，$u \in L^6(U)$，所以右端项属于$L^2$，且$u \in W^{2,2}(U)$。这个空间包含于$C(\bar U)$，因为$2 > \frac n2$。所以$u^3$有界，且$u \in W^{2,p}(U)$对所有$p < \infty$成立。于是$u \in C^{1,\gamma}(\bar U)$对所有$\gamma < 1$成立，$u^3$也属于这一类。由@thm:esc-solvability，存在$v \in C^{2,\gamma}(\bar U)$，它在$U$中满足$-\Delta v = u^3$，且在$\partial U$上满足$v = 0$。由@thm:ecz-solvability中的唯一性，$v = u$。现在可以反复使用@thm:esc-higher，所以$u \in C^\infty(\bar U)$。

对$-\Delta u = |u|^{q-1} u$，只要$q < 5$成立，同样的步骤就能逐步提高正则性。当$q = 5$时，第一步只得到$u^5 \in L^{6/5}$和$u \in W^{2,6/5}(U) \subset L^6(U)$，没有取得任何进展。
:::

::: example ex:ecz-corner (一个角不光滑)
设$U$为平面上的扇形$\{ 0 < r < 1, \ 0 < \theta < \beta \}$，其中$\pi < \beta < 2\pi$。函数$u = r^{\pi/\beta} \sin \frac{\pi\theta}{\beta}$是调和的，在两条直边上为$0$，且$|D^2 u|$的大小为$r^{\pi/\beta - 2}$。因此，恰在$p < \frac{2}{2 - \pi/\beta}$时，$D^2 u \in L^p$在$0$附近成立。这个数小于$2$。当$\beta = \frac{3\pi}{2}$时，它等于$\frac32$。乘以截断函数后，右端项属于$C^\infty$，而解不在$W^{2,3/2}(U)$中。该定理要求边界具有一定光滑性。
:::

::: check chk:ecz-solvability
1. 设$U = B_1 \subset \mathbb{R}^3$，$f = |x|^{-2}$。对哪些$p$有$f \in L^p(U)$？求$u$。
2. 为什么@ex:ecz-corner中的二阶导数可以在远离$0$和直边处用@thm:ecz-interior来估计？
3. 在@ex:ecz-climb中，令$-\Delta u = |u|^{q-1}u$满足$q = 4$。第一次步骤后，$u$位于哪个空间？
:::
