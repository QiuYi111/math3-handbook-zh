---
title: 等价
---

范畴的同构要求$G \circ F = 1$和$F \circ G = 1$。等价只要求这些等式在自然同构意义下成立。

## 定义

::: definition def:eqv-equivalence (范畴的等价)
从$\mathcal{C}$到$\mathcal{D}$的一个**范畴等价**是函子$F \colon \mathcal{C} \to \mathcal{D}$，连同函子$G \colon \mathcal{D} \to \mathcal{C}$和自然同构
$$ \eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F , \qquad \varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}} . $$
则$G$是$F$的逆等价。当这样的数据存在时，$\mathcal{C}$和$\mathcal{D}$是**等价范畴**，记作$\mathcal{C} \simeq \mathcal{D}$。
:::

::: lean def:eqv-equivalence
:::

因此，对$\mathcal{C}$的每个对象$X$，有一个同构$\eta_X \colon X \to G(F(X))$；对每个态射$f \colon X \to X'$，方块$G(F(f)) \circ \eta_X = \eta_{X'} \circ f$交换。同样，对$\mathcal{D}$的每个对象$Y$，$\varepsilon_Y \colon F(G(Y)) \to Y$是同构，且关于$Y$自然。范畴的同构是等价，其中$\eta$和$\varepsilon$都是恒等自然变换。

群胚给出第一个例子。对$n \ge 0$，设$\mathcal{B}_n$是对象为恰有$n$个元素的集合、态射为双射的范畴。它是一个群胚（@ex:cat-groupoids）。设$[n] = \{1, \dots, n\}$，并设$\mathsf{B}S_n$是单对象范畴，其对象为$\ast$，对应于对称群。@fig:eqv-equivalence展示了情形$n = 2$。

::: example ex:eqv-bijections (有n个元素的集合与对称群)
范畴$\mathcal{B}_n$与$\mathsf{B}S_n$等价。令$F \colon \mathsf{B}S_n \to \mathcal{B}_n$把$\ast$映到$[n]$，并把置换$\sigma$映到自身。对另一个方向，为每个有$n$个元素的集合$X$选一个双射$\varphi_X \colon X \to [n]$，即给$X$编号，且要求$\varphi_{[n]} = 1_{[n]}$。令$G(X) = \ast$，并对$f \colon X \to Y$令$G(f) = \varphi_Y \circ f \circ \varphi_X^{-1}$。则$G$保持恒等和复合，因为中间的因子$\varphi_Y^{-1} \circ \varphi_Y$抵消。

这里$G \circ F = 1$，因为$\varphi_{[n]}$是恒等，所以$\eta$是恒等。接下来，$F(G(X)) = [n]$。令$\varepsilon_X = \varphi_X^{-1} \colon [n] \to X$。对$f \colon X \to Y$，
$$ \varepsilon_Y \circ F(G(f)) = \varphi_Y^{-1} \circ \varphi_Y \circ f \circ \varphi_X^{-1} = f \circ \varepsilon_X , $$
所以$\varepsilon$自然，且每个分量都是双射。
:::

::: figure fig:eqv-equivalence {fig=f6-eqv-equivalence width=0.85}
$\mathsf{B}S_2$与有两个元素的集合之间的等价，作用在三个集合$\{1, 2\}$、$\{1, 3\}$和$\{2, 3\}$上。左：一个对象$\ast$，以及交换$s$。右：三个集合，以及它们之间的一些双射。虚线箭头是$F$，它把$s$映到$\{1, 2\}$的交换$F(s)$。灰色箭头是分量$\varepsilon_X$。程序构造了三个集合之间的全部$18$个双射，并检验$G$是函子，且$\varepsilon$的每个自然性方块都交换。
:::

当$n \ge 1$时，函子$F$不是范畴的同构，因为$\mathcal{B}_n$有许多对象。同样的证明表明，一个非空群胚若其所有对象都同构，则它在等价意义下由其中一个对象的自同构群决定（@exr:eqv-groupoid-connected）。

## 矩阵与空间

::: theorem thm:eqv-mat-vect (矩阵与空间等价)
把$n$映到$K^n$、把$A$映到$x \mapsto Ax$的函子$M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$是范畴等价。因此$\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$。
:::

::: proof
为每个有限维空间$V$选一组有序基$b^V = (b_1, \dots, b_n)$，并让每个$K^n$取标准基。令$G(V) = \dim V$。对线性映射$T \colon V \to W$，令$G(T)$为$T$在所选基下的矩阵：它的第$j$列是$T(b^V_j)$在基$b^W$下的坐标。复合的矩阵是矩阵的乘积，$1_V$的矩阵是单位矩阵（A1，@thm:composition-matrix；其证明对任意域上的任意基都成立）。因此$G$是函子。

空间$K^n$取标准基，因此$G(M(A)) = A$和$G \circ M = 1$。接着，$M(G(V)) = K^n$，其中$n = \dim V$。令$\varepsilon_V \colon K^n \to V$为映射$x \mapsto x_1 b^V_1 + \dots + x_n b^V_n$，它是一个同构。对矩阵为$A = G(T)$的$T \colon V \to W$，两个映射$\varepsilon_W \circ M(A)$和$T \circ \varepsilon_V$都把标准向量$e_j$映到$T(b^V_j) = \sum_i A_{ij} b^W_i$。所以它们相等，$\varepsilon$自然，且它是自然同构$M \circ G \Rightarrow 1$。
:::

::: lean thm:eqv-mat-vect
:::

证明为每个有限维空间同时选了一组基。这些空间构成一个真类，所以这是对类的选择，ZFC 不提供这种选择。和大多数范畴论书一样，本书允许这样做。办法之一是全局选择公理。办法之二是工作在一个宇宙$U$（@sec:cat-size）中，此时该类变成集合，普通选择公理就适用了。实际上，这种选择就是我们熟悉的做法：计算线性映射时，选好基，再用矩阵计算。

## 预序与偏序集

一个预序关系$P$是最多存在一个从$x$到$y$的态射的范畴（@ex:cat-preorder-category）。当$x \le y$且$y \le x$（@prop:cat-poset-iso）时，两个元素是同构的。记作$x \sim y$。这是一个等价关系，并且顺序传递到商集$P/{\sim}$：令$[x] \le [y]$当且仅当$x \le y$。这定义良好，因为对于$x' \sim x$和$y \sim y'$有$x' \le x \le y \le y'$。这是一个偏序关系，因为$[x] \le [y] \le [x]$蕴含$x \sim y$。@fig:eqv-preorder给出了一个例子。

::: example ex:eqv-preorder (序关系等价于偏序集。)
设$F \colon P \to P/{\sim}$为商映射$x \mapsto [x]$。它具有单调性，因此是一个函子。在每一类$c$中选取一个代表元$r(c)$，并令$G \colon P/{\sim} \to P$等于$c \mapsto r(c)$。它具有单调性，因为$[x] \le [y]$给出$r[x] \sim x \le y \sim r[y]$。于是$F \circ G$是$P/{\sim}$的恒等映射。且$G(F(x)) = r[x] \sim x$，因此存在同构$\eta_x \colon x \to r[x]$。在偏序中，所有方块都可交换，因为每个同态集合至多有一个元素。所以$\eta$是自然的，且$P \simeq P/{\sim}$。
:::

::: figure fig:eqv-preorder {fig=f6-eqv-preorder width=0.8}
预序关系在$\{-2, -1, 0, 1, 2\}$中，当$x \le y$成立时，满足$|x| \le |y|$。左侧：同构元素的类，分别为$\{0\}$、$\{-1, 1\}$和$\{-2, 2\}$，每类内部有双向箭头。右侧：这些类构成的偏序结构，形成一条链$0 < 1 < 2$。该程序验证该关系为预序，计算出各类，并检查各类间的顺序是否明确定义且构成一条链。
:::

## 等价是一种等价关系

::: proposition prop:eqv-inverse (等价关系的逆)
如果$(F, G, \eta, \varepsilon)$是$\mathcal{C}$到$\mathcal{D}$的等价函子，则$(G, F, \varepsilon^{-1}, \eta^{-1})$是$\mathcal{D}$到$\mathcal{C}$的等价函子。每个恒等函子都是等价函子。
:::

::: proof
一个自然同构的逆也是自然的（@thm:fnt-componentwise-iso）。因此，$\varepsilon^{-1} \colon 1_{\mathcal{D}} \Rightarrow F \circ G$和$\eta^{-1} \colon G \circ F \Rightarrow 1_{\mathcal{C}}$是自然同构，正如定义所要求的，只是将$F$和$G$的角色互换。对于恒等函子，取$G = 1$，并取$\eta$和$\varepsilon$为恒等映射。
:::

::: lean prop:eqv-inverse
:::

::: proposition prop:eqv-compose (等价的复合)
设$(F, G, \eta, \varepsilon)$是$\mathcal{C}$到$\mathcal{D}$的等价关系，且$(F', G', \eta', \varepsilon')$是$\mathcal{D}$到$\mathcal{E}$的等价关系。则$F' \circ F$是$\mathcal{C}$到$\mathcal{E}$的等价关系，其逆等价关系为$G \circ G'$。
:::

::: proof
对于$X$在$\mathcal{C}$中，令$\theta_X = G(\eta'_{F(X)}) \circ \eta_X \colon X \to G G' F' F (X)$。它是同构的复合，因为$G$保持同构（@prop:fnt-preserves-iso）。对于$f \colon X \to Y$，$\eta'$在$F(f)$处的自然性以及$\eta$在$f$处的自然性给出
$$ G G' F' F(f) \circ G(\eta'_{F(X)}) \circ \eta_X = G(\eta'_{F(Y)}) \circ G F(f) \circ \eta_X = G(\eta'_{F(Y)}) \circ \eta_Y \circ f . $$
所以$\theta$是一个自然同构$1_{\mathcal{C}} \Rightarrow (G \circ G') \circ (F' \circ F)$。同样地，$\varepsilon'_Z \circ F'(\varepsilon_{G'(Z)})$是一个自然同构$(F' \circ F) \circ (G \circ G') \Rightarrow 1_{\mathcal{E}}$。
:::

::: lean prop:eqv-compose
:::

所以$\simeq$是自反的、对称的且传递的。该命题还说明，等价关系$\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$以及序关系与其类构成的偏序关系，可以与任何其他等价关系结合。

::: check chk:eqv-equivalence
1. 在@ex:eqv-preorder中，设$P$为具有$x \le y$的整数，当$|x| \le |y|$时。$P/{\sim}$是什么？在$5$类中，$G$的两个可能取值是什么？
2. 在@thm:eqv-mat-vect的证明中，设$V$为定义在$\mathbb{R}$上、次数小于$2$的多项式，以$(1, t)$为基，$T$为$V \to V$的导数。$G(T)$是什么？
3. 证明一个范畴若等价于群胚，则它本身是群胚。
:::
