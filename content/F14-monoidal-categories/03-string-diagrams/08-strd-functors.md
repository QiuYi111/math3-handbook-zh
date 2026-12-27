---
title: 函子的图
---

函子$\mathcal{C} \to \mathcal{C}$用$F \otimes G = F \circ G$构成一个严格单幺范畴，所以我们可以把它们画出来。我们也能画不同范畴之间的函子吗，比如伴随中的函子？

## 区域

可以，只要图中每个区域都是一个范畴。线之间的*区域*是一个范畴。一条*线*是一个函子，从它右边的范畴指向它左边的范畴。一个*盒子*是一个自然变换。线的组合词$F_1 \, F_2 \cdots F_n$表示复合$F_1 \circ F_2 \circ \dots \circ F_n$，所以最右边的范畴是源范畴。区域$\mathcal{C}$中的空词表示恒等函子$1_{\mathcal{C}}$。

带有$\theta \colon F \Rightarrow F'$的一层$(U, \theta, V)$是自然变换$U \theta V \colon U F V \Rightarrow U F' V$，其分量为$U(\theta_{V(X)})$。图是它各层的复合。对于移动，设$\psi \colon G \Rightarrow G'$在$\theta$的右边，中间有一个函子$V$。那么$(F' V \psi) \circ (\theta V G) = (\theta V G') \circ (F V \psi)$，因为两者都是$\theta$与$V \psi$的水平复合（@thm:fnt-interchange）。所以交换移动不改变自然变换。

$\mathcal{C}$的一个对象$X$是从只有一个态射的范畴到$\mathcal{C}$的函子。我们把它画成图右端的一条线。一个态射$X \to X'$就是这条线上的一个盒子。

## 伴随

设$L \colon \mathcal{C} \to \mathcal{D}$和$R \colon \mathcal{D} \to \mathcal{C}$是函子。自然变换$\eta \colon 1_{\mathcal{C}} \Rightarrow R L$上方没有线，下方有两条线。我们把它画成一条弯折的线：它从下方以$R$过来，在顶部转弯，再以$L$向下。弧内的区域是$\mathcal{D}$。同样，$\varepsilon \colon L R \Rightarrow 1_{\mathcal{D}}$是一条线，以$L$向下，转弯后再以$R$向上，内部是$\mathcal{C}$。@fig:strd-zigzag画出了这两种情况。

::: figure fig:strd-zigzag {fig=f14-strd-zigzag width=0.95}
两个锯齿等式。阴影区域是范畴$\mathcal{D}$，白色区域是$\mathcal{C}$。左图：线$L$在$\varepsilon$处向上转弯，在$\eta$处再向下，它可以被拉直。右图：$R$同样如此，$\varepsilon$在右边，$\eta$在左边。
:::

::: proposition prop:strd-adjunction (一个伴随是一对弯折的线)
设$\mathcal{C}$和$\mathcal{D}$是局部小范畴，带有函子$L \colon \mathcal{C} \to \mathcal{D}$和$R \colon \mathcal{D} \to \mathcal{C}$。

1. 设$\eta \colon 1_{\mathcal{C}} \Rightarrow R L$和$\varepsilon \colon L R \Rightarrow 1_{\mathcal{D}}$为自然变换，且
$$ (\varepsilon L) \circ (L \eta) = 1_L , \qquad (R \varepsilon) \circ (\eta R) = 1_R . $$ {#eq:strd-zigzag}
那么映射$\varphi(h) = R(h) \circ \eta_X$（其中$h \colon L(X) \to Y$）构成伴随$L \dashv R$。其逆映射是$\varphi^{-1}(k) = \varepsilon_Y \circ L(k)$（其中$k \colon X \to R(Y)$）。
2. 每个伴随$L \dashv R$都恰好来自这样一对自然变换，这一对就是它的单位与余单位。
:::

::: proof
*第1部分。* 图中，$h$是一个盒子，上方有线$L$和$X$，下方有线$Y$。为得到$\varphi(h)$，我们把线$L$用$\eta$弯曲；为得到$\varphi^{-1}(k)$，我们把线$R$用$\varepsilon$反向弯曲。如果对$h$两样都做，那么线$L$有两个转弯。一次移动把$h$移到转弯$\varepsilon$下方。这时线像@fig:strd-zigzag的左图那样，我们把它拉直。用公式表示：
$$ \varepsilon_Y \circ L R(h) \circ L(\eta_X) = h \circ \varepsilon_{L(X)} \circ L(\eta_X) = h . $$
第一步是移动，也就是$\varepsilon$的自然性；第二步是@eq:strd-zigzag的第一个等式。对于$k \colon X \to R(Y)$，盒子$k$移到转弯$\eta$上方，然后由第二个等式完成：
$$ R(\varepsilon_Y) \circ R L(k) \circ \eta_X = R(\varepsilon_Y) \circ \eta_{R(Y)} \circ k = k . $$
所以这两个映射互为逆映射。对于@eq:adj-natural，设$u \colon X' \to X$和$k \colon Y \to Y'$。则
$$ \varphi(k \circ h \circ L(u)) = R(k) \circ R(h) \circ R L(u) \circ \eta_{X'} = R(k) \circ R(h) \circ \eta_X \circ u = R(k) \circ \varphi(h) \circ u , $$
其中盒子$u$经过了$\eta$。所以$\varphi$是一个伴随。

*第2部分。* 设$\varphi$是一个伴随，并置$\eta_X = \varphi(1_{L(X)})$和$\varepsilon_Y = \varphi^{-1}(1_{R(Y)})$。对于$h \colon L(X) \to Y$，对复合$h \circ 1_{L(X)}$使用@eq:adj-natural，得到$\varphi(h) = R(h) \circ \eta_X$。同样，由@eq:adj-natural-inverse得到$\varphi^{-1}(k) = \varepsilon_Y \circ L(k)$。对于$u \colon X' \to X$，态射$\varphi(L(u))$根据第一个公式是$R L(u) \circ \eta_{X'}$，根据@eq:adj-natural是$\eta_X \circ u$。所以$\eta$是自然的；对$\varphi^{-1}$作同样的论证，可知$\varepsilon$也是自然的。现在$1_{R(Y)} = \varphi(\varepsilon_Y) = R(\varepsilon_Y) \circ \eta_{R(Y)}$，并且$1_{L(X)} = \varphi^{-1}(\eta_X) = \varepsilon_{L(X)} \circ L(\eta_X)$。这正是等式@eq:strd-zigzag。这一对是唯一的，因为如第1部分所述，每一对都满足$\varphi(1_{L(X)}) = \eta_X$和$\varphi^{-1}(1_{R(Y)}) = \varepsilon_Y$。
:::

这又是@thm:adj-unit-counit，而三角恒等式只有一条规则：*弯折的线可以拉直。*

::: example ex:strd-nested (两个伴随)
设$L \dashv R$如上，并设$L' \colon \mathcal{D} \to \mathcal{E}$和$R' \colon \mathcal{E} \to \mathcal{D}$是第二个伴随$L' \dashv R'$，其单位为$\eta'$，余单位为$\varepsilon'$。$L' L \dashv R R'$的单位必须是一个下方有线$R \, R' \, L' \, L$的图。我们把$\eta'$的弧画在$\eta$的弧里面。这就是$(R \eta' L) \circ \eta$，从外到内的区域依次是$\mathcal{C}$、$\mathcal{D}$和$\mathcal{E}$。余单位$\varepsilon' \circ (L' \varepsilon R')$是$\varepsilon$的弧位于$\varepsilon'$的弧里面。在$L' L$的锯齿中，两条平行的线依次被拉直（@exr:strd-composite）。
:::

## 伴随的单子

关联$L \dashv R$给出$\mathcal{C}$上的一个单子$T = R L$，其单位为$\eta$，乘法为$\mu = R \varepsilon L$（@thm:mnd-from-adjunction）。在@fig:strd-monad中，乘法$\mu$上方有四条线$R \, L \, R \, L$，$\varepsilon$把中间的两条线连接起来。

::: figure fig:strd-monad {fig=f14-strd-monad width=0.95}
伴随的单子$T = R L$。阴影区域是$\mathcal{D}$。从左到右：单位$\eta$；乘法$\mu = R \varepsilon L$；以及结合律的两边，其中两个转弯处于不同高度。
:::

这些图证明了@def:mnd-monad中的定律。

- *结合律。* $\mu \circ T \mu$和$\mu \circ \mu T$都有六条线上的股，以及$\varepsilon$的两份副本，分别用于第2、3条股和第4、5条股。两边的区别在于这两份副本的次序，这正是一次交换移动。
- *单位律。* 在$\mu \circ \eta T$中，弦$R$有两圈，而@eq:strd-zigzag的第二个方程给出$1_T$。在$\mu \circ T \eta$中，弦$L$也有两圈，而第一个方程给出$1_T$。

::: check chk:strd-functors
1. 图$T = R L$中位于$R$与$L$之间的区域属于哪一类，哪一部分在外部？
2. 画出 $\delta = L \eta R \colon L R \Rightarrow L R L R$。共伴 $L R$ 通过一次交换操作满足哪条定律？
:::
