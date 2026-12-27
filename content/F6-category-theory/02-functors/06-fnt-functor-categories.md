---
title: 函子范畴
---

自然变换可以复合，且每个函子都有恒等变换。因此，从$\mathcal{C}$到$\mathcal{D}$的函子是某个范畴的对象。自然变换还可以沿两个函子的方向作另一种复合，这两种复合方式由交换律一致。

## 垂直组合

设$F, G, H \colon \mathcal{C} \to \mathcal{D}$为函子，设$\alpha \colon F \Rightarrow G$和$\beta \colon G \Rightarrow H$为自然变换。它们的垂直复合$\beta \circ \alpha \colon F \Rightarrow H$的分量为$(\beta \circ \alpha)_X = \beta_X \circ \alpha_X$。它是自然的：对$f \colon X \to Y$，
$$ H(f) \circ \beta_X \circ \alpha_X = \beta_Y \circ G(f) \circ \alpha_X = \beta_Y \circ \alpha_Y \circ F(f) , $$
先由$\beta$的方块，再由$\alpha$的方块。恒等变换$1_F$的分量为$1_{F(X)}$。

::: definition def:fnt-functor-category (函子范畴)
设$\mathcal{C}$是小范畴，且$\mathcal{D}$局部小。**函子范畴**$[\mathcal{C}, \mathcal{D}]$以函子$\mathcal{C} \to \mathcal{D}$为对象，以自然变换为态射，复合为垂直合成，恒等为恒等变换。
:::

::: lean def:fnt-functor-category
:::

范畴的法则逐个分量成立，因为它们在$\mathcal{D}$中成立。关于大小的条件使每个态射集合成为一个集合。自然变换是以$\mathcal{C}$的对象集为指标的一族态射，因此从$F$到$G$的变换构成集合族$\mathcal{D}(F(X), G(X))$的乘积的一个子集。由@thm:fnt-componentwise-iso，$[\mathcal{C}, \mathcal{D}]$的同构正是自然同构。

::: example ex:fnt-functor-categories (函子范畴)
1. $[\mathsf{B}G, \mathsf{Set}]$. 对象是 $G$ 在集合上的作用，由 @prop:fnt-actions 给出。一个在 $X$ 和 $Y$ 上两个作用之间的自然变换 $\alpha$ 有一个分量，即一个映射 $\alpha \colon X \to Y$。其在 $g$ 上的自然性方块表示为 $\alpha(g \cdot x) = g \cdot \alpha(x)$。因此，态射是等变映射，$[\mathsf{B}G, \mathsf{Set}]$ 是 $G$-集的范畴。
2. $[\mathsf{2}, \mathsf{Set}]$。对象是一个映射$f \colon X_0 \to X_1$。从$f$到$g \colon Y_0 \to Y_1$的态射是一对映射$a_0 \colon X_0 \to Y_0$和$a_1 \colon X_1 \to Y_1$，满足$g \circ a_0 = a_1 \circ f$，即一个交换方块。这是$\mathsf{Set}$的箭头范畴。
3. 离散范畴$\mathcal{I}$的$[\mathcal{I}, \mathcal{D}]$。函子是一族对象$(D_i)_{i \in \mathcal{I}}$，而自然变换是任意一族态射$D_i \to E_i$，因为没有方块需要检查。因此$[\mathcal{I}, \mathcal{D}]$是若干个$\mathcal{D}$的积。
4. $[\mathsf{1}, \mathcal{D}]$同构于$\mathcal{D}$：从$\mathsf{1}$出发的函子选取一个对象，自然变换选取一个态射。
:::

该软件包中的函数`SetNats`计算两个函子之间$[\mathcal{C}, \mathsf{FinSet}]$的态射个数。函子$F \colon \mathsf{2} \to \mathsf{FinSet}$把$0 \to 1$映到从$3$元集合到$2$元集合、把两个点合并的映射，对它而言，函数找出从$F$到$F$的$15$个自然变换。@exr:fnt-count-nats要求你手动找出它们。

## 水平组合

现在把两个函子排成一行。设$F, G \colon \mathcal{C} \to \mathcal{D}$与$\alpha \colon F \Rightarrow G$相伴，$H, K \colon \mathcal{D} \to \mathcal{E}$与$\beta \colon H \Rightarrow K$相伴。复合$H \circ F$和$K \circ G$从$\mathcal{C}$到$\mathcal{E}$，从$HF(X)$到$KG(X)$有两条路径：
$$ K(\alpha_X) \circ \beta_{F(X)} = \beta_{G(X)} \circ H(\alpha_X) . $$
两者一致，因为该等式是$\beta$关于态射$\alpha_X \colon F(X) \to G(X)$的自然性方块。

::: definition def:fnt-horizontal (水平组合)
$\alpha \colon F \Rightarrow G$和$\beta \colon H \Rightarrow K$的**水平复合**是自然变换$\beta \ast \alpha \colon H \circ F \Rightarrow K \circ G$，其分量为$(\beta \ast \alpha)_X = K(\alpha_X) \circ \beta_{F(X)}$。
:::

::: lean def:fnt-horizontal
:::

它是自然的：对$f \colon X \to Y$，$\beta \ast \alpha$的方块分成$K$之下的$\alpha$的方块，以及$F(f)$处$\beta$的方块。两种情形各有名称。对于函子$H$和$\alpha \colon F \Rightarrow G$，whiskering$H\alpha = 1_H \ast \alpha$的分量为$H(\alpha_X)$。对于$\beta \colon H \Rightarrow K$和函子$F$，whiskering$\beta F = \beta \ast 1_F$的分量为$\beta_{F(X)}$。由定义有$\beta \ast \alpha = K\alpha \circ \beta F$。

::: example ex:fnt-horizontal (水平复合)
设$\mathcal{D} = \mathcal{E} = \mathsf{B}G$，其中$G$是群。函子$\mathsf{B}G \to \mathsf{B}G$是$G$的自同态，两个这样的函子之间的自然变换$c \colon \chi \Rightarrow \omega$是元素$c$，满足对所有$g$有$\omega(g) c = c \chi(g)$。设$\mathcal{C} = \mathsf{1}$。函子$\mathsf{1} \to \mathsf{B}G$选取唯一对象，两个这样的函子之间的自然变换是任意元素$a \in G$。$a$和$c$的水平复合为$\omega(a) c$，它等于$c \chi(a)$。
:::

## 交换律

一个正方形中的四个自然变换可以按两种顺序组合。@fig:fnt-interchange绘制了它们。

::: figure fig:fnt-interchange {fig=f6-fnt-interchange width=0.85}
三个函子 $F, G, H \colon \mathcal{C} \to \mathcal{D}$ 满足 $\alpha \colon F \Rightarrow G$ 和 $\beta \colon G \Rightarrow H$，以及三个函子 $I, J, K \colon \mathcal{D} \to \mathcal{E}$ 满足 $\gamma \colon I \Rightarrow J$ 和 $\delta \colon J \Rightarrow K$。程序检验群 $S_3$ 上的交换律：对任意 $\alpha$ 和 $\beta$，以及 $S_3$ 的五个自同态之间任意 $\gamma$ 和 $\delta$，@ex:fnt-horizontal 的情况；共 $2412$ 种情况。
:::

::: theorem thm:fnt-interchange (交换律)
在@fig:fnt-interchange的情形下，
$$ (\delta \circ \gamma) \ast (\beta \circ \alpha) = (\delta \ast \beta) \circ (\gamma \ast \alpha) . $$
:::

::: proof
两边都从 $I \circ F$ 到 $K \circ H$。在对象 $X$ 处，左边是
$$ K(\beta_X \circ \alpha_X) \circ \delta_{F(X)} \circ \gamma_{F(X)} = K(\beta_X) \circ K(\alpha_X) \circ \delta_{F(X)} \circ \gamma_{F(X)} . $$
右边是$K(\beta_X) \circ \delta_{G(X)} \circ J(\alpha_X) \circ \gamma_{F(X)}$。$\delta$ 关于 $\alpha_X$ 的自然性方块图是$K(\alpha_X) \circ \delta_{F(X)} = \delta_{G(X)} \circ J(\alpha_X)$，因此两边相等。
:::

::: lean thm:fnt-interchange
:::

这条定律说明：由函子和自然变换构成的图，无论各部分以何种顺序复合，其复合都是唯一的。范畴、函子和自然变换构成一个具有三个层次的结构，即 2-范畴。第 13 章将在 Mathlib 中再次遇到这种结构。

::: check chk:fnt-functor-categories
1. 描述$[\mathsf{B}(\mathbb{Z}/2), \mathsf{Set}]$的对象和态射。
2. 在$[\mathsf{2}, \mathsf{Set}]$中，态射$(a_0, a_1)$在什么情况下是同构？
3. 设 $\alpha \colon F \Rightarrow G$，并设 $H$ 是一个函子。写出 $H\alpha$ 在 $X$ 处的分量，并验证 $H\alpha$ 是自然的。
:::
