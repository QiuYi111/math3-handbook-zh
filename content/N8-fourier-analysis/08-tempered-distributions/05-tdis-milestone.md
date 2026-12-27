---
title: 里程碑
---

在第五章中，变换把$L^1(\mathbb{R}^n)$映射到连续函数，其逆变换需要额外假设。在第六章中，它是一个酉算子，但只在$L^2(\mathbb{R}^n)$上成立。在$\mathcal{S}'(\mathbb{R}^n)$上，这两个限制都不存在了。下一个定理是本卷的里程碑。对$T \in \mathcal{S}'(\mathbb{R}^n)$，设$\check T$为泛函$\check T(\varphi) = T(\check \varphi)$。由$\check \varphi(x) = \hat \varphi(-x)$，它被@eq:tdis-hat-bound控制，因此是缓增的。对$L^1(\mathbb{R}^n)$中的函数，由乘法公式可知，它是@def:ftr-inverse的逆变换。

::: theorem thm:tdis-isomorphism ($\mathcal{S}'$上的傅里叶变换)
1. 映射$T \mapsto \hat T$是$\mathcal{S}'(\mathbb{R}^n)$到自身的线性双射，其逆映射为$T \mapsto \check T$。
2. 这两个映射在$\mathcal{S}'(\mathbb{R}^n)$的弱*拓扑下都是连续的。因此，傅里叶变换是$\mathcal{S}'(\mathbb{R}^n)$在这个拓扑下的同胚。
3. 如果$T$是$L^1(\mathbb{R}^n)$中的一个函数，则$\hat T$是函数$\hat T(\xi) = \int T(x) e^{-2\pi i x \cdot \xi} \, dx$。
:::

::: lean thm:tdis-isomorphism
:::

::: theorem thm:tdis-l2-restriction (对$L^2$的限制)
设$T \in \mathcal{S}'(\mathbb{R}^n)$。则$T \in L^2(\mathbb{R}^n)$当且仅当$\hat T \in L^2(\mathbb{R}^n)$。$T \mapsto \hat T$在$L^2(\mathbb{R}^n)$上的限制是@thm:plch-plancherel中的酉算子$\mathcal{F}$，并且对$T, S \in L^2(\mathbb{R}^n)$有$\langle \hat T, \hat S \rangle = \langle T, S \rangle$。
:::

::: lean thm:tdis-l2-restriction
:::

两个定理的证明都分为五步。

::: proof
第1步：变换保持在该空间内。由@thm:ftr-schwartz-invariant，不等式@eq:tdis-hat-bound就是$\varphi \mapsto \hat \varphi$在$\mathcal{S}(\mathbb{R}^n)$上的连续性。因此，对每个$T \in \mathcal{S}'(\mathbb{R}^n)$，$\hat T$和$\check T$都是缓增的。由定义公式可知，这两个映射关于$T$都是线性的。

第2步：新的变换延拓旧的变换。对$f \in L^1(\mathbb{R}^n)$，由乘法公式@thm:ftr-multiplication可得，如@prop:tdis-agreement的第1部分所示。这证明了第3部分。

第3步：逆变换。由$\mathcal{S}(\mathbb{R}^n)$上的傅里叶反演公式@thm:ftr-inversion可知，$\check \varphi$的变换和$\hat \varphi$的逆变换都是$\varphi$。记$U = \hat T$，$W = \check T$。则
$$ \check U(\varphi) = U(\check \varphi) = T(\hat{\check \varphi}) = T(\varphi) , \qquad \hat W(\varphi) = W(\hat \varphi) = T(\check{\hat \varphi}) = T(\varphi) . $$
所以这两个映射互为逆映射，因此都是双射。这证明了第1部分。

第4步：弱星连续性。该拓扑是@eq:tdis-weak-star，定义为范数空间对偶空间中的N7所述拓扑。对于$\varphi_1, \dots, \varphi_r \in \mathcal{S}(\mathbb{R}^n)$和$\varepsilon > 0$，条件$|\hat S(\varphi_i) - \hat T(\varphi_i)| < \varepsilon$等价于条件$|S(\hat \varphi_i) - T(\hat \varphi_i)| < \varepsilon$。因此，$S \mapsto \hat S$将$V(T; \hat \varphi_1, \dots, \hat \varphi_r; \varepsilon)$映射到$V(\hat T; \varphi_1, \dots, \varphi_r; \varepsilon)$，且在每个$T$处连续。用$\check \varphi_i$相同的论证可得逆映射的连续性。这证明了第2部分。

第5步：限制在$L^2$上。由@prop:tdis-agreement的第2部分，对$T \in L^2(\mathbb{R}^n)$有$\hat T = \mathcal{F} T$。由普朗歇尔定理，@thm:plch-plancherel，因此$\mathcal{F}$是$L^2(\mathbb{R}^n)$上的酉算子。所以$\hat T \in L^2$，内积保持不变。反之，设$\hat T \in L^2(\mathbb{R}^n)$。因为$\mathcal{F}$是满射，存在$f \in L^2(\mathbb{R}^n)$使$\hat T = \mathcal{F} f = \hat f$。由第1部分，变换在$\mathcal{S}'(\mathbb{R}^n)$上是单射，所以$T = f$。
:::

@fig:tdis-milestone展示了这四个空间。变换保持其中三个空间不变，并把$L^1(\mathbb{R}^n)$映入$C_0$。

::: figure fig:tdis-milestone {fig=n8-tdis-milestone width=0.9}
四个空间上的变换。灰色连线把一个空间与其上方更大的空间连接起来。这里$C_0$是具有无穷远处极限$0$的连续函数空间。从$L^1$出发的箭头是单射，但不是到$C_0$上的满射。其余三个箭头都是双射。
:::

## 如何理解这个定理

证明很短，因为工作已在$\mathcal{S}(\mathbb{R}^n)$上完成。第4步中的连续性是针对开集的陈述，所以它对网成立，而不只是对序列成立。对序列来说，它表示$T_k \to T$在$\mathcal{S}'(\mathbb{R}^n)$中当且仅当$\hat T_k \to \hat T$。我们在@prop:tdis-principal-value的证明中用了这一点。

逆变换的指数符号相反，所以$\hat{\hat T}$是$T$的反射，即泛函$\varphi \mapsto T(\tilde \varphi)$。变换连续作用四次得到恒等映射，和在$L^2$上一样。若$T$是偶函数且$\hat T = U$，则$\hat U = T$。

若两个缓增广义分布的变换相同，则它们相等。因此，可以把关于$T$的方程解出$\hat T$，再变换回来；第8.6节和第8.8节就是这样做的。在那里，不能去掉$T$是缓增的这一假设。在$\mathbb{R}$上，函数$e^x$满足$T' = T$，而缓增的解满足$(2\pi i \xi - 1) \hat T = 0$，因此$\hat T = 0$，从而$T = 0$。

::: check chk:tdis-milestone
1. 设$T \in \mathcal{S}'(\mathbb{R}^n)$为奇，即$T(\tilde \varphi) = -T(\varphi)$。证明$\hat{\hat T} = -T$。
2. 若把$\mathcal{S}(\mathbb{R}^n)$换成$C_c^\infty(\mathbb{R}^n)$，证明的哪一步会失败？
3. 找出一个$T \in \mathcal{S}'(\mathbb{R})$，使得$T$和$\hat T$都不是函数。
:::
