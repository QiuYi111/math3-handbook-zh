---
title: 表示
---

在$D_4$中，旋转$r$和反射$s$满足$r^4 = e$、$s^2 = e$和$(sr)^2 = e$。在凯莱图中，每条这样的规则都是一条闭路。从任一顶点出发，按$r r r r$行走的闭路绕正方形一周，按$s r s r$行走的闭路绕四边形一周，如@fig:pres-dihedral-relations所示。我们将证明，这三条规则给出了关于$D_4$的全部信息：其他每条规则都可由它们推出。

::: figure fig:pres-dihedral-relations {fig=a3-pres-dihedral-relations width=0.55}
群$D_4$的凯莱图，其中$r$用箭头表示，$s$用虚线表示。阴影方块是从$e$出发的闭路$r^4$，经过$e$、$s$、$r^3 s$和$r^3$的阴影四边形是闭路$(sr)^2$。规则$s^2 = e$对应沿一条虚线辐条去再返回的路径。
:::

## 正规闭包

设$G$是由$T$生成的群，并设$\varphi : F(T) \to G$是@prop:pres-every-group的同态。满足$\varphi(w) = e$的词$w$是在$G$中成立的规则。这些词构成核，核是一个正规子群。要用少数元素描述核，我们需要包含这些元素的最小正规子群。

::: definition def:pres-normal-closure (正规闭包)
设$R$是群$F$的子集。$R$在$F$中的**正规闭包**是由所有形如$g r g^{-1}$的共轭元（其中$g \in F$且$r \in R$）生成的子群。我们把它记作$\langle\langle R \rangle\rangle$。
:::

::: proposition prop:pres-normal-closure (最小正规子群)
$\langle\langle R \rangle\rangle$是$F$的正规子群，包含$R$，并且在每个包含$R$的$F$的正规子群之中。
:::

::: proof
$\langle\langle R \rangle\rangle$中的元素是若干共轭元$c_i = g_i r_i^{\pm 1} g_i^{-1}$的乘积$c_1 \cdots c_m$。对$h \in F$，共轭元$h c_1 \cdots c_m h^{-1}$等于$(h c_1 h^{-1}) \cdots (h c_m h^{-1})$，且每个$h c_i h^{-1} = (h g_i) r_i^{\pm 1} (h g_i)^{-1}$仍是共轭元。所以$\langle\langle R \rangle\rangle$是正规子群。它包含每个$r = e r e^{-1}$。包含$R$的正规子群$N$包含每个$g r g^{-1}$，从而也包含它们生成的子群。
:::

## 表示

::: definition def:pres-presentation (表示)
设$S$是集合，$R$是$F(S)$的子集。以$\langle S \mid R \rangle$为**表示**的群是商群
$$ \langle S \mid R \rangle = F(S) / \langle\langle R \rangle\rangle . $$
群$G$以$\langle S \mid R \rangle$为表示，是指$G \cong \langle S \mid R \rangle$。当$S$和$R$都是有限集时，这个表示是有限的。
:::

::: definition def:pres-relator (关系元与关系)
在表示$\langle S \mid R \rangle$中，$R$的元素称为**关系元**。两个词之间的关系$u = v$代表关系元$u v^{-1}$。我们根据哪种写法更简短来选择用关系还是用关系元书写这个表示。
:::

所以$\langle r, s \mid r^4, s^2, (sr)^2 \rangle$和$\langle r, s \mid r^4 = s^2 = e, srs = r^{-1} \rangle$是同一个表示，因为$srsr = e$和$srs = r^{-1}$表达的是同一件事。我们把$s \in S$在$\langle S \mid R \rangle$中的像仍用相同的字母表示。在$\langle S \mid R \rangle$中，每个关系元都等于$e$；一个词等于$e$，当且仅当它是在$F(S)$中由关系元及其逆的共轭元相乘得到的。

*例。* 有$\langle a \mid a^n \rangle = F_1 / \langle a^n \rangle \cong \mathbb{Z}/n$，因为$F_1 \cong \mathbb{Z}$是阿贝尔群，且$a^n$的正规闭包是子群$n\mathbb{Z}$。自由群是$F(S) = \langle S \mid \ \rangle$，没有关系元。

## Von Dyck 定理

下一个定理告诉我们如何把用表示给出的群映射到另一个群：生成元可以映射到任意位置，只要每个关系元都映到$e$。

::: theorem thm:pres-dyck (冯·迪克定理)
设$P = \langle S \mid R \rangle$，$G$是一个群，$f : S \to G$是映射。设$\varphi : F(S) \to G$是满足$\varphi(s) = f(s)$的同态。若对每个$r \in R$都有$\varphi(r) = e$，则存在唯一的同态$\bar\varphi : P \to G$，使得对所有$s \in S$有$\bar\varphi(s) = f(s)$。若$f(S)$生成$G$，那么$\bar\varphi$是满射，并且$|P| \geq |G|$。
:::

::: proof
$\varphi$的核是包含$R$的正规子群，所以由@prop:pres-normal-closure它包含$\langle\langle R \rangle\rangle$。由@prop:hom-universal，$\varphi$经唯一的同态$\bar\varphi : P \to G$分解。$\bar\varphi$的像是$\varphi$的像，也就是由$f(S)$生成的子群。
:::

要证明群$G$以$\langle S \mid R \rangle$为表示，通常做两件事。首先，验证$G$的生成元满足关系元，于是由冯·迪克定理得到一个满射$P \to G$，且$|P| \geq |G|$。然后，利用关系元证明$P$的每个元素都具有$|G|$的形式之一，从而$|P| \leq |G|$。当$G$有限时，这个满射就是双射。

::: proposition prop:pres-dihedral (二面体群的表示)
设$n \geq 3$。
$$ D_n \cong \langle r, s \mid r^n, s^2, (sr)^2 \rangle . $$ {#eq:pres-dihedral}
:::

::: proof
设$P$是以该表示给出的群，并把$r$和$s$在$P$中的像记作$\rho$和$\sigma$。在$D_n$中，旋转$r$和反射$s$满足$r^n = s^2 = e$和$srs = r^{-1}$（@prop:grp-dihedral-relations），所以$(sr)^2 = (srs) r = e$。由@thm:pres-dyck，存在满同态$P \to D_n$，且$|P| \geq 2n$。

在$P$中，有$\sigma^{-1} = \sigma$和$\rho^{-1} = \rho^{n-1}$，且由$(\sigma\rho)^2 = e$得$\sigma \rho \sigma = \rho^{-1}$，所以$\sigma \rho = \rho^{-1} \sigma$。设$X = \{\rho^i \sigma^j : 0 \leq i < n,\ 0 \leq j \leq 1\}$。它包含$e$。它关于右乘$\rho$封闭，因为$\rho^i \rho = \rho^{i+1}$和$\rho^i \sigma \rho = \rho^{i-1} \sigma$，其中指数按模$n$计算。它也关于右乘$\sigma$封闭。由于$\rho^{-1}$和$\sigma^{-1}$是$\rho$和$\sigma$的乘积，由这些生成元组成的每个词都属于$X$，所以$P = X$和$|P| \leq 2n$。
:::

当$n = 4$时，这就是@fig:pres-dihedral-relations的结论。以两个反射为生成元的另一个表示是$D_n \cong \langle a, b \mid a^2, b^2, (ab)^n \rangle$（@exr:pres-two-reflections）。

## 网格及其商

群 $\mathbb{Z}^2$由 $(1, 0)$ 和 $(0, 1)$ 生成，且它们可交换。在其凯莱图中，路径 $a b a^{-1} b^{-1}$ 沿网格走一个方格，如 @fig:pres-z2-cells 所示。

::: figure fig:pres-z2-cells {fig=a3-pres-z2-cells width=0.7}
群$\mathbb{Z}^2$的凯莱图，其中$a = (1, 0)$用水平箭头表示，$b = (0, 1)$用竖直箭头表示。顶点$(i, j)$就是$a^i b^j$。每个方格的边界读作$a b a^{-1} b^{-1}$，如$e$处的阴影方格。
:::

::: proposition prop:pres-z2 (网格的表示)
$\mathbb{Z}^2 \cong \langle a, b \mid a b a^{-1} b^{-1} \rangle$.
:::

::: proof
设$P$是以该表示给出的群。由于$(1, 0)$和$(0, 1)$可交换，由冯·迪克定理得到一个满同态$\bar\varphi : P \to \mathbb{Z}^2$，满足$a \mapsto (1, 0)$和$b \mapsto (0, 1)$。在$P$中，生成元可交换，所以每个元素都可以写成$a^i b^j$，其中$i, j \in \mathbb{Z}$。于是$\bar\varphi(a^i b^j) = (i, j)$，从而$\bar\varphi$是单射。
:::

添加关系元得到商群。群$\langle a, b \mid a^3, b^3, a b a^{-1} b^{-1} \rangle$是$\mathbb{Z}^2$令$(3, 0)$和$(0, 3)$化为单位元后得到的商群，即$\mathbb{Z}/3 \times \mathbb{Z}/3$。它的凯莱图是把网格折叠起来：顶点$(i, j)$变成$(i \bmod 3, j \bmod 3)$，如@fig:pres-cayley-quotient所示。按$a^3$行走的路径绕过折叠线走一圈。

::: figure fig:pres-cayley-quotient {fig=a3-pres-cayley-quotient width=0.95}
(a) 网格$\mathbb{Z}^2$，每个顶点用其模 3 坐标标记。阴影区块中包含每种标记的一个顶点。(b) 群$\mathbb{Z}/3 \times \mathbb{Z}/3$关于生成元$a = (1, 0)$和$b = (0, 1)$的凯莱图。从区块右侧离开的虚线箭头从左侧返回，从顶部离开的虚线箭头从底部返回。
:::

## 四元数群与一个出人意料的结果

四元数群有如下表示
$$ Q_8 \cong \langle i, j \mid i^4, \ i^2 = j^2, \ j i j^{-1} = i^{-1} \rangle , $$
你用上面的方法在@exr:pres-quaternion中证明这一点。其形式为$i^m j^n$，其中$0 \leq m < 4$且$0 \leq n < 2$。

一个表示可以很好地隐藏它所指的群。设
$$ P = \langle a, b \mid a b a^{-1} = b^2, \ b a b^{-1} = a^2 \rangle . $$
关系式中看不出任何平凡之处，但$P = \{e\}$。这些关系式表明$ab = b^2 a$和$ba = a^2 b$。所以
$$ ab = b (ba) = b a^2 b = (ba)(ab) = a^2 b a b . $$
在左边约去$a$，在右边约去$b$：得$e = a b a$，所以$ba = a^{-1}$。再由$a^{-1} = ba = a^2 b$得$b = a^{-3}$，以及$e = a b a = a \cdot a^{-3} \cdot a = a^{-1}$。于是$a = e$，然后$b = a^{-3} = e$。一般来说，判断一个表示给出的群是否平凡是困难的，@sec:pres-word-problem会再回到这个问题。

::: check chk:pres-presentations
1. 为什么$\langle a \mid a^4, a^6 \rangle$是 2 阶循环群？
2. 求一个从 $\langle r, s \mid r^n, s^2, (sr)^2 \rangle$ 到 $\mathbb{Z}/2$ 的满同态；当 $n$ 为偶数时，再求一个到 $\mathbb{Z}/2 \times \mathbb{Z}/2$ 的满同态。
3. 证明$\langle a, b \mid a b a^{-1} b^{-1} \rangle$存在到每一个由两个可交换元素生成的群的同态。
:::
