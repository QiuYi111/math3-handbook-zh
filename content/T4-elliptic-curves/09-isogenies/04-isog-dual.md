---
title: 对偶同源
---

第四章的2-同构有一个伙伴$\psi$，带有$\psi\phi = [2]$。每一个同构都有这样的伙伴。

## 通过可分离同态分解

::: lemma lem:isog-factor (分解一个同态)
设$\phi : E \to E'$为可分离同态，$\psi : E \to E''$为具有$\ker \phi \subseteq \ker \psi$的同态。则存在唯一的同态$\lambda : E' \to E''$，满足$\psi = \lambda\phi$。
:::

::: proof
设 $m = \deg \phi$，因此 $\#\ker \phi = m$由 @thm:isog-kernel-degree得出。对于 $T \in \ker \phi$，变换 $\tau_T(P) = P + T$是一个有理映射，其有理逆为 $\tau_{-T}$。所以 $h \mapsto h \circ \tau_T$是 $\overline{K}(E)$的一个自同构。对于 $T \neq O$，它移动了 $x$，因为 $x(P + T) = x(P)$将对所有 $P$强制产生 $2P = -T$。因此这些自同构构成一个阶为 $m$的群 $H$。

因为 $\phi\tau_T = \phi$，群 $H$ 固定 $\phi^*\overline{K}(E')$。根据阿廷定理（@thm:ftgt-artin），$H$ 的不动域 $F$ 满足 $[\overline{K}(E) : F] = m$。这个域包含 $\phi^*\overline{K}(E')$，而由 @lem:isog-field-degree 可知，后者的指数也是 $m$，因此两域相等。由于 $\ker \phi \subseteq \ker \psi$，我们得到 $\psi\tau_T = \psi$，所以 $H$ 也固定 $\psi^*\overline{K}(E'')$，从而 $\psi^*\overline{K}(E'') \subseteq \phi^*\overline{K}(E')$。

所以存在$a, b \in \overline{K}(E')$，具有$\phi^*a = \psi^*x$和$\phi^*b = \psi^*y$，且它们满足方程$E''$，因为$\phi^*$是单射的。因此$\lambda = (a, b)$是一个有理映射，具有$\lambda\phi = \psi$，并且它是一个同态，因为$\psi$是同态。如果也满足$\lambda'\phi = \psi$，则$(\lambda - \lambda')\phi = 0$成立，且$\phi$是满射，所以$\lambda = \lambda'$。
:::

所以两个核相同的可分离同态$\phi_1, \phi_2$满足$\phi_2 = \lambda\phi_1$和$\phi_1 = \lambda'\phi_2$，由唯一性知$\lambda'\lambda$和$\lambda\lambda'$是恒等映射。所以 Vélu 公式中的曲线$E/G$在同构意义下由$G$唯一确定。

## 对偶

::: definition def:isog-dual (对偶同态)
设$\phi : E \to E'$为一个次数为$m$的同态。$\phi$的**对偶同态**是同态$\hat{\phi} : E' \to E$，满足$\hat{\phi}\phi = [m]$。$0$的对偶是$0$。
:::

::: theorem thm:isog-dual (对偶同源)
设$\phi : E \to E'$为一个次数为$m$的同态。

1. $\phi$有且仅有一个对偶$\hat{\phi}$，以及$\phi\hat{\phi} = [m]$在$E'$上。
2. $\deg \hat{\phi} = m$ 和 $\hat{\hat{\phi}} = \phi$。
3. 对于同态$\psi : E' \to E''$，有$\widehat{\psi\phi} = \hat{\phi}\hat{\psi}$。
4. 对于$\phi, \psi \in \operatorname{Hom}(E, E')$，$\widehat{\phi + \psi} = \hat{\phi} + \hat{\psi}$。
5. 对每个整数$n$都有$\widehat{[n]} = [n]$。
:::

::: proof
唯一性。若$\lambda\phi = \lambda'\phi$，则$(\lambda - \lambda')\phi = 0$。由于$\phi$由@thm:isog-kernel-degree知是满射，故$\lambda = \lambda'$。

可分$\phi$的存在性。则$\ker \phi$有$m$个点，因此位于$E[m]$中，且@lem:isog-factor与$\psi = [m]$相交得$\hat{\phi}$。

*我们引用的内容。* 关于不可分离$\phi$的存在性，以及一般情况第4部分，参见[@silverman2009，定理III.6.1和III.6.2]。简要来说，一个不可分离同态通过映射$(x, y) \mapsto (x^p, y^p)$[@silverman2009，引理II.2.12]进行分解，而求和法则4需要除子类群。

其余部分。对于 1，$(\phi\hat{\phi})\phi = \phi[m] = [m]\phi$，且 $\phi$是满射，所以 $\phi\hat{\phi} = [m]$。对于 3，$(\hat{\phi}\hat{\psi})(\psi\phi) = \hat{\phi}[\deg \psi]\phi = [\deg \psi \deg \phi]$，且 $\deg \psi\phi = \deg \psi \deg \phi$由 @lem:isog-field-degree得出。唯一性给出 3。对于 5，$[\pm1]$的度为 1，并平方 $[1]$，且第 4 部分通过归纳法得到其余部分。第 2 部分由下述 @prop:isog-deg-n得出，其证明仅使用 1、3、4 和 5：由 $\hat{\phi}\phi = [m]$得到 $\deg \hat{\phi} \cdot m = m^2$，所以 $\deg \hat{\phi} = m$。然后 $\phi\hat{\phi} = [\deg \hat{\phi}]$说明 $\phi$是 $\hat{\phi}$的对偶。
:::

对于第 4 章的 2-同态，由@prop:mord-two-isogeny得$\psi\phi = [2]$，所以$\psi = \hat{\phi}$。@fig:isog-dual展示了次数为 3 的同态的规律。

::: figure fig:isog-dual {fig=t4-isog-dual width=0.8}
次数为 3 的同态$\phi : E \to E'$及其对偶$\hat{\phi} : E' \to E$。这里$E$是$\mathbb{F}_5$上的$y^2 = x^3 + x + 1$，$E'$是$y^2 = x^3 + x + 4$，且$\ker \phi = \{O, (2, 1), (2, 4)\}$。两个映射的核的阶都是 3。两个环分别是$E$上的$[3] = \hat{\phi}\phi$和$E'$上的$[3] = \phi\hat{\phi}$，各自的核的阶都是 9。
:::

## n 的乘法

::: proposition prop:isog-deg-n (映射 [n])
设$n \neq 0$为一个整数。

1. $\deg[n] = n^2$.
2. 如果$p \nmid n$，那么$\#E[n] = n^2$和$E[n] \cong \mathbb{Z}/n \times \mathbb{Z}/n$。
3. 若$p > 0$，则$E[p]$是平凡群或阶为$p$的循环群。
:::

::: proof
1. 由@thm:isog-dual的第5部分，$[n][n] = \widehat{[n]}[n] = [\deg[n]]$，因此得$[n^2 - \deg[n]] = 0$。由于$[k] \neq 0$对$k \neq 0$成立，故得$\deg[n] = n^2$。

2. 对于$|n| = 1$无需证明，故设$|n| \geq 2$。由@sec:isog-degree知，当$p \nmid n$时，$[n]$是可分的，因此由@thm:isog-kernel-degree得$\#E[n] = n^2$。由@thm:fab-structure知，$E[n] \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$与$d_1 \mid \dots \mid d_t$，且$d_t \mid n$。设$\ell$是$d_1$的一个素因子。被$\ell$杀死的元素构成群$(\mathbb{Z}/\ell)^t$，位于$E[\ell]$内，该群有$\ell^2$个点，因为$p \nmid \ell$。所以$t \leq 2$。然后$n^2 = d_1 \cdots d_t \leq |n|^t$迫使$t = 2$和$d_1 = d_2 = |n|$。

3. 映射$[p]$不可分离，因此$\#E[p] < p^2$。$E[p]$中每一个非零元素的阶为$p$，所以$E[p] \cong (\mathbb{Z}/p)^t$与$p^t < p^2$，且$t \leq 1$。
:::

在$\mathbb{C}$上，第2部分再次是@thm:ctor-torsion，现在用代数方法证明。

## 次数作为二次型

对于$\mathbb{F}_q$上的自同态，第六章发现次数是一个二次型（@lem:ecff-quadratic）。同样的结论对任何同源群成立。

::: proposition prop:isog-deg-quadratic (次数是一个二次型)
设$E$和$E'$是定义在$K$上的椭圆曲线。对于$\phi, \psi \in \operatorname{Hom}(E, E')$，令$B(\phi, \psi) = \deg(\phi + \psi) - \deg \phi - \deg \psi$。则$B$是对称且双线性的，满足$B(\phi, \phi) = 2\deg \phi$，且对所有$\phi \neq 0$有$\deg \phi > 0$。特别地，$B(\phi, \psi)^2 \leq 4\deg \phi \deg \psi$成立。
:::

证明依照@lem:ecff-quadratic，用@thm:isog-dual中的事实代替原有事实；它就是@exr:isog-deg-quadratic。

## 哈塞界与弗罗贝尼乌斯映射的对偶

第六章从@prop:ecff-degree证明了哈塞界（@thm:ecff-hasse）。其各部分现在依次由以下内容得出：(a) 由@lem:isog-field-degree和@prop:isog-deg-n得出，(b) 由@thm:isog-kernel-degree和@lem:isog-differential得出，(c) 由@thm:isog-dual得出，(d) 由@prop:isog-deg-n得出。由于$\varphi$是不可分的，由所引[@silverman2009，定理 III.6.1]可知其对偶存在。然后@lem:ecff-char-poly给出$\hat{\varphi} = a - \varphi$，其中$a$是迹。对于$\mathbb{F}_5$上的$y^2 = x^3 + x + 1$，当满足$a = -3$时，这给出$\hat{\varphi} = -3 - \varphi$。事实上，$\varphi^2 + 3\varphi + 5 = 0$给出$(-3 - \varphi)\varphi = 5$。

这些证明依赖三个引用事实：不可分映射$\varphi$的对偶、对偶的和法则，以及$c_\phi$的定值性和和法则。对偶的和法则给出$\deg[n] = n^2$和$B$的双线性。第9.1至9.3节还引用了有理映射的延拓、@thm:isog-homomorphism和Vélu公式。因此，本章在所引事实的基础上完成了哈塞界$|a| \leq 2\sqrt{q}$，并非从基本原理出发。

::: check chk:isog-dual
1. $[i]$在$y^2 = x^3 - x$上的对偶是什么？
2. 设$\phi$的次数为5。$\hat{\phi}\phi\hat{\phi}$是多少？
3. 在$\mathbb{F}_7$上，$E[7]$是否同构于$\mathbb{Z}/7 \times \mathbb{Z}/7$？
:::
