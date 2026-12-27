---
title: 沿作用粘合
---

设$G = \{1, g\}$是有两个元素的群。它从右作用在集合$X = \{1, 2, 3\}$上，其中$g$交换$1$和$2$，并固定$3$。它从左作用在$Y = \{a, b\}$上，其中$g$交换$a$和$b$。怎样才能把$X$与$Y$相乘，使得$G$能从一个因子移到另一个因子？

## 六对与三个类

集合$X \times Y$有六对。我们进行识别
$$ (x h, y) \sim (x, h y) \qquad \text{for } h \in G . $$ {#eq:cody-gluing}
对于$h = g$、$x = 1$和$y = b$，这表示$(2, b) \sim (1, a)$，因为$1 g = 2$且$g b = a$。同理，有$(2, a) \sim (1, b)$。对于$x = 3$，我们得到$(3, a) \sim (3, b)$，因为$3 g = 3$。剩下三个类（@fig:cody-gluing）。

::: figure fig:cody-gluing {fig=f14-cody-gluing width=0.8}
一个三点集和一个二点集的六对$(x, y)$。一条线连接被$g$的作用所识别为一对的两对。数字表示各类的个数。
:::

商集是 F6 中的集合$X \times_G Y$（@sec:kan-coends）。从它到$Z$的映射，等同于满足$v \colon X \times Y \to Z$和$v(xh, y) = v(x, hy)$的映射。对于环$R$上的右模$M$和左模$N$，张量积$M \otimes_R N$是满足$m r \otimes n = m \otimes r n$的泛阿贝尔群（@def:tnsm-tensor-product，@thm:tnsm-universal）。

## 把函子看作作用

左$G$-集是函子$\mathsf{B}G \to \mathsf{Set}$，右$G$-集是函子$\mathsf{B}G^{\mathrm{op}} \to \mathsf{Set}$。现在把$\mathsf{B}G$换成任意小范畴$\mathcal{C}$。我们把函子$F \colon \mathcal{C} \to \mathsf{Set}$看作作用。对于$f \colon c \to c'$和$x \in F(c)$，我们写$f x = F(f)(x) \in F(c')$。于是有$1 x = x$和$(g f) x = g (f x)$。对于预层$W \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$和$w \in W(c')$，我们写$w f = W(f)(w) \in W(c)$。于是有$w 1 = w$和$w (g f) = (w g) f$。整章中我们沿用这两种记号。

为了把$W$和$F$粘合起来，取所有$(w, x)$中的配对，其中$w \in W(c)$且$x \in F(c)$，并且两者对应同一个对象$c$，然后进行识别。
$$ (w f, x) \sim (w, f x) \qquad \text{for } f \colon c \to c' , \; w \in W(c') , \; x \in F(c) . $$ {#eq:cody-functor-gluing}
第一对位于$c$，第二对位于$c'$。这个集合是一个余端，如@eq:kan-coend-formula所示。哪些规则使这样的商容易计算？如果$\mathcal{C}$有乘积$\otimes$，我们能粘合什么？

::: check chk:cody-opening
1. 设$g$固定$Y = \{a, b\}$的两个点，并让$G$按上面的方式作用在$X = \{1, 2, 3\}$上。$X \times Y$有多少个类？
2. 设$Y = G$带有左乘。证明$X \times G$的每个类都恰好包含一个配对$(x, 1)$。
3. 如果$\mathcal{C}$只有恒等态射，那么@eq:cody-functor-gluing会识别哪些元素？
:::
